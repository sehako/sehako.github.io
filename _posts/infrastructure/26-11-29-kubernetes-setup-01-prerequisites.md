---
title: Kubernetes 구축 - 설치를 위한 사전 준비 (시스템 설정과 containerd, runc 설치)
categories:
  - 배포와 인프라
toc: true
toc_sticky: true
published: true
date: 2026-11-29

permalink: "/infrastructure/kubernetes-setup-01-prerequisites/"
---

이번 시리즈에서는 Oracle Cloud 인스턴스 단일 노드에 Kubernetes를 설치하여 애플리케이션을 배포해 보려고 합니다. 첫 번째 글에서는 시스템 환경 확인과 설정, containerd와 runc 설치까지의 사전 준비를 다룹니다.

# 설치 환경

설치 대상이 되는 시스템의 사양은 다음과 같습니다.

- **OS**: Oracle Linux Server 9.7
- **CPU**: Ampere Altra ARM 4 Core (4 OCPU)
- **RAM**: 24GB
- **아키텍처:** ARM64 (AArch64)
- **Container Runtime**: containerd
- **Kubernetes**: 1.36.4
- **CNI(Container Network Interface)**: Cilium

시스템 점검부터 설치까지 순서대로 알아보겠습니다.

# 시스템 환경 확인

Kubernetes를 설치하기 위해서 우선은 운영체제 시스템에 대한 점검이 필요합니다.

사실 현대 Linux 배포판을 사용하는 경우에는 이런 설정을 굳이 확인할 필요는 없습니다. 그래도 Kubernetes가 운영체제와 어떤 방식으로 상호작용하는지 알아보기 위해서 정리합니다.

## cgroup 버전

cgroup은 Linux 커널에서 프로세스의 CPU, 메모리, 디스크 I/O 등의 자원 사용량을 제한하고 추적하는 기능입니다. Kubernetes의 자원 관리 기능 또한 cgroup에 의존합니다.

{% include code-header.html %}
```text
Kubernetes Pod Spec
        ↓
     kubelet
        ↓
Container Runtime (containerd)
        ↓
Linux Kernel (cgroup)
```

cgroup은 v1과 v2가 존재하며, 다음과 같은 차이점이 존재합니다.

| 구분            | cgroup v1            | cgroup v2    |
| ------------- | -------------------- | ------------ |
| 계층 구조         | 자원 controller별 개별 계층 구성 가능 | 단일 통합 계층     |
| 자원 관리         | controller별 독립적인 관리        | 일관된 계층 기반 관리 |
| 메모리 추적        | 상대적으로 제한적            | 더 정교한 메모리 추적 |
| Kubernetes 지원 | v1.35부터 Deprecated   | 권장 방식        |

설치할 1.36.4 버전은 cgroup v2에 의존합니다. 다음 명령어로 내 시스템이 v2를 지원하는지 확인했습니다.

{% include code-header.html %}
```shell
stat -fc %T /sys/fs/cgroup/
```

{% include code-header.html %}
```text
cgroup2fs
```

cgroup v1 환경이라면 `tmpfs`로 출력됩니다. 이럴 때 커널이 v2를 지원한다면 각 배포판의 변경 방법에 따라서 변경이 가능하지만, 변경이 불가능하다면 Kubernetes 설치 버전을 낮추거나 OS를 업데이트해야 합니다.

## cgroup controller

cgroup은 내부적으로 각 자원 영역을 담당하는 controller를 통해서 자원을 관리하는 구조입니다. 다음 명령어로 시스템이 어떤 cgroup controller를 지원하는지 확인할 수 있습니다.

{% include code-header.html %}
```shell
cat /sys/fs/cgroup/cgroup.controllers
```

{% include code-header.html %}
```text
cpuset cpu io memory hugetlb pids rdma misc
```

Kubernetes는 cgroup v2 환경에서 다음과 같은 cgroup controller를 요구합니다.

|기능|필수 여부|
|---|---|
|`cpu`|필수|
|`memory`|필수|
|`cpuset`|필수|
|`pids`|필수|
|`devices`|필수|
|`freezer`|필수|
|`hugetlb`|선택|
|`io`|선택|

>cgroup v2에서 `devices`는 eBPF를 통해 구현되고, `freezer`는 cgroup의 자체 기능이므로 위 명령어로 출력되지 않습니다.

>**eBPF**
>
>커널 소스 코드 수정 없이 커널의 특정 실행 지점에 사용자 정의 로직을 동적으로 추가하는 기능입니다.

## 서비스 관리자

시스템 운영체제가 어떤 서비스 관리자를 사용하는지도 확인합니다.

{% include code-header.html %}
```shell
ps -p 1 -o comm=
```

{% include code-header.html %}
```text
systemd
```

kubelet과 Container Runtime은 Linux의 cgroup을 생성 및 관리하기 위해서 cgroup driver를 사용하며, 둘 모두 동일한 cgroup driver를 사용해야 합니다. kubelet의 기본 cgroup driver는 cgroupfs이고, 이는 cgroup의 파일 시스템에 직접 접근 및 제어합니다.

이때 운영체제의 서비스 관리자가 systemd인 경우에는 cgroupfs가 권장되지 않습니다. 그 이유는 systemd는 cgroup과 강하게 결합되어 있어 각 systemd 유닛으로 cgroup을 할당하기 때문입니다.

이런 환경에서 kubelet과 Container Runtime이 cgroupfs를 사용하면 시스템에 두 개의 cgroup 관리자가 존재하게 되고, 이는 시스템 자원에 관한 두 개의 관리 관점이 생기게 되어 자원이 부족한 상황에서 노드의 불안정성이 커질 수 있습니다.

따라서 운영체제의 서비스 관리자가 systemd인 경우에는 kubelet과 Container Runtime의 cgroup driver도 systemd 방식을 사용하도록 해야 합니다.

`KubeletConfiguration`의 `cgroupDriver` 설정에 `systemd`를 해주면 됩니다.

{% include code-header.html %}
```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
...
cgroupDriver: systemd
```

## 방화벽

Kubernetes 구성 요소 간 통신에 필요한 포트를 호스트 방화벽이 차단하고 있지 않은지 확인합니다.

{% include code-header.html %}
```bash
sudo firewall-cmd --list-all
```

Kubernetes는 대표적으로 다음 포트를 사용합니다.

**Control Plane**

|프로토콜|방향|포트|용도|사용 주체|
|---|---|---|---|---|
|TCP|Inbound|`6443`|Kubernetes API Server|모든 구성 요소|
|TCP|Inbound|`2379-2380`|etcd API 및 멤버 간 통신|kube-apiserver, etcd|
|TCP|Inbound|`10250`|kubelet API|자신, Control Plane|
|TCP|Inbound|`10259`|kube-scheduler|자신|
|TCP|Inbound|`10257`|kube-controller-manager|자신|

**Worker 노드**

|프로토콜|방향|포트|용도|사용 주체|
|---|---|---|---|---|
|TCP|Inbound|`10250`|kubelet API|자신, Control Plane|
|TCP|Inbound|`10256`|kube-proxy|자신, Load Balancer|
|TCP|Inbound|`30000-32767`|NodePort Service|모든 접근 주체|
|UDP|Inbound|`30000-32767`|NodePort Service|모든 접근 주체|

멀티 노드 클러스터 구축 시, 이러한 포트들을 필요에 따라서 개방해야 하며, CNI 플러그인에 따라 추가 포트 개방이 필요할 수 있습니다.

하지만 단일 노드 환경에서는 위 포트들을 개방하지 않아도 상관이 없습니다.

# 시스템 설정

Kubernetes를 설치할 수 있는 환경이라는 것을 확인하면, 해당 시스템에 몇 가지 설정을 해야 합니다.

## Swap 비활성화

Kubernetes는 기본적으로 Swap이 활성화된 노드에서 kubelet이 실행되지 않도록 설정되어 있습니다. 다음 명령어로 Swap을 비활성화하도록 하겠습니다.

{% include code-header.html %}
```shell
sudo swapoff -a
```

또한 재부팅 상황에서도 Swap이 비활성화될 수 있도록 다음 명령어로 설정 파일 백업 및 비활성 처리를 합니다.

{% include code-header.html %}
```shell
sudo cp /etc/fstab /etc/fstab.bak

sudo vi /etc/fstab
```

해당 파일의 `swapfile` 설정에 주석 처리를 합니다.

{% include code-header.html %}
```text
# ...
# /.swapfile    none    swap    sw      0       0
```

Kubernetes에서 Swap을 비활성화하는 이유는 초기 설계에서 시스템에 Swap이 개입하게 되면 다음 어려움이 존재하기 때문이었습니다.

- 스케줄링 시 자원 산정의 어려움

Kubernetes의 스케줄러는 Pod에 선언된 메모리와 노드의 할당 가능한 메모리를 기준으로 Pod를 배치합니다.

이때 스케줄러는 Swap을 스케줄링 가능한 메모리 자원으로 산정하지 않으므로 Swap을 활용하는 워크로드가 많아지면 실제 메모리 사용 양상과 스케줄러의 자원 관리 양상에 차이가 발생하여 자원 경합을 예측하기 어려워집니다.

- 애플리케이션 성능의 예측 가능성 저하

Swap으로 보조저장장치에 적재된 데이터에 다시 접근할 때 데이터를 메모리로 다시 가져오는 과정에서 디스크 I/O가 발생하기 때문에 응답 지연이 증가할 수 있습니다.

- 노드의 안정성 저하 (Noisy Neighbor)

하나의 노드에서 여러 워크로드가 실행되기 때문에 특정 워크로드의 자원 사용이 다른 워크로드에 영향을 줄 수 있습니다.

이때 Swap이 활성화되면 어떤 Pod의 자체적인 메모리 사용량에 변화가 없어도 성능 저하를 겪을 수 있습니다. 이를 시끄러운 이웃 문제라고 합니다.

이러한 문제는 kubelet, Container Runtime, systemd 등 노드 운영에 필수적인 프로세스의 I/O에도 영향을 줄 수 있습니다.

>**Kubernetes의 메모리 관리 (Node-pressure Eviction)**
>
>Kubernetes는 메모리 부족 상황 시 일부 Pod를 종료하여 노드의 자원을 확보하며, 이후 Pod에 대한 설정과 여유 자원 유무에 따라서 자원이 충분한 노드에 다시 스케줄링을 수행합니다.

### Worker 노드의 Swap 활용

지금 시스템은 하나의 노드가 Control Plane과 Worker 노드 두 개의 역할을 같이 수행하므로 Swap을 무조건 비활성화해야 합니다. Control Plane에서 Swap을 활성화할 경우 핵심 구성 요소의 성능 저하가 클러스터 전체에 영향을 미칠 수 있기 때문입니다.

하지만 Worker 노드의 경우에는 Swap을 활성화할 수 있으며, 이는 일시적인 메모리 사용량 급증으로 인한 Pod의 종료 방지 및 유연한 메모리 관리를 통해 노드의 안정성을 확보하려는 경우 고려할만한 선택지라고 합니다.

Worker 노드에서 Swap을 활성화하기 위해서는 `KubeletConfiguration`의 `failSwapOn`과 `memorySwap`을 설정하면 됩니다.

{% include code-header.html %}
```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
failSwapOn: false
memorySwap:
  swapBehavior: LimitedSwap
```

## 커널 모듈 설정

Kubernetes와 Container Runtime은 컨테이너의 파일 시스템 및 네트워크를 구성하기 위해 Linux 커널에서 제공하는 기능을 활용합니다.

필요한 커널 모듈은 사용하는 Container Runtime과 CNI 플러그인의 구현 방식에 따라 달라집니다.

### overlay

`/etc/modules-load.d/k8s.conf`에 시스템 부팅 시 컨테이너의 파일 시스템과 관련된 커널 모듈을 불러오도록 등록합니다.

{% include code-header.html %}
```shell
sudo vi /etc/modules-load.d/k8s.conf
```

파일에 `overlay` 모듈을 작성하고 저장합니다.

{% include code-header.html %}
```text
overlay
```

그리고 재부팅 없이 현재 시스템에 바로 해당 모듈을 불러오기 위해 다음 명령어를 실행합니다.

{% include code-header.html %}
```shell
sudo modprobe overlay
```

`overlay` 모듈은 Linux 커널에서 OverlayFS(Overlay Filesystem)를 사용할 수 있도록 하는 커널 모듈로, Container Runtime에서 효율적인 컨테이너 파일 시스템을 구성하기 위해 사용합니다.

컨테이너 이미지는 여러 파일 시스템 레이어로 구성되는데, 컨테이너를 생성할 때마다 이미지 전체를 복제하면 디스크 사용량과 컨테이너 생성 비용이 증가합니다.

OverlayFS는 여러 읽기 전용 이미지 레이어와 쓰기 가능 레이어를 하나의 파일 시스템처럼 사용할 수 있도록 하여 이러한 문제를 해결합니다.

또한 기존 이미지 레이어를 여러 컨테이너가 공유하고, 각 컨테이너에는 독립적인 쓰기 가능 레이어를 제공합니다. 컨테이너에서 읽기 전용 이미지 레이어에 존재하는 파일을 수정하는 경우 해당 파일을 쓰기 가능 레이어로 복사한 후 수정하는 Copy-on-Write(CoW) 방식을 사용합니다.

이를 통해 이미지 전체를 복제하지 않고도 각 컨테이너에 독립적인 파일 시스템을 제공할 수 있습니다.

참고로 OverlayFS 기능이 커널에 내장되어 있거나 Container Runtime 실행 과정에서 모듈이 자동으로 로드되는 환경에서는 별도의 모듈 등록 및 로드 과정을 생략할 수 있습니다.

### br_netfilter

`br_netfilter`는 가상 L2 스위치인 Linux Bridge를 통과하는 IP 패킷에도 iptables 등의 IP 계층 패킷 처리 규칙을 적용할 수 있도록 하는 커널 모듈입니다.

Linux Bridge는 L2 계층에서 동작하기 때문에 브리지를 통해 전달되는 패킷은 IP 계층의 Netfilter 처리 경로를 거치지 않을 수 있습니다.

`br_netfilter` 모듈과 관련 커널 파라미터를 활성화하면 브리지를 통과하는 패킷에도 IP 계층의 Netfilter 처리 규칙을 적용할 수 있습니다.

{% include code-header.html %}
```text
비활성화:
Pod A → Linux Bridge → Pod B

활성화:
Pod A → Linux Bridge → Pod B
              ↕
       IP Netfilter Hook
       (iptables 규칙 적용)
```

Kubernetes의 kube-proxy는 iptables 모드에서 동작할 경우 iptables 규칙을 활용하여 다음과 같은 작업을 수행합니다.

- Service의 ClusterIP로 들어오는 패킷 처리
- Service와 연결된 백엔드 Pod 선택
- DNAT을 통한 패킷의 목적지 IP 및 포트 변경

따라서 Linux Bridge 기반의 네트워크를 구성하는 경우 브리지를 통과하는 패킷에도 이러한 규칙을 적용하기 위해 `br_netfilter`가 필요할 수 있습니다.

대표적으로 Flannel은 `br_netfilter` 모듈을 필수로 요구합니다. 해당 모듈을 사용하는 경우 모듈을 로드하고 `/etc/sysctl.d/k8s.conf`에 다음과 같은 커널 파라미터를 설정합니다.

{% include code-header.html %}
```ini
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
```

즉, `br_netfilter`는 CNI 플러그인의 네트워크 구현 방식에 따라 필요 여부가 달라지며 이번 구축에서 사용하는 Cilium은 Linux Bridge에 의존하지 않는 eBPF 기반의 네트워크 처리 방식을 사용하므로, `br_netfilter` 모듈과 관련 커널 파라미터 설정은 생략합니다.

## 네트워크 sysctl 설정

Kubernetes에서 Pod의 네트워크 트래픽을 정상적으로 전달할 수 있도록 Linux 커널의 네트워크 동작 방식을 설정합니다.

`sysctl`은 실행 중인 Linux 커널의 파라미터를 조회하거나 변경할 수 있는 명령어입니다.

서버 재부팅 이후에도 설정이 유지되도록 `/etc/sysctl.d/k8s.conf` 파일을 생성합니다.

{% include code-header.html %}
```bash
sudo vi /etc/sysctl.d/k8s.conf
```

파일에 다음 내용을 작성하고 저장합니다.

{% include code-header.html %}
```ini
net.ipv4.ip_forward = 1
```

일반적으로 Linux 호스트는 자신을 목적지로 하는 IP 패킷을 처리하며, IP Forwarding이 비활성화되어 있으면 자신을 거쳐 다른 네트워크 인터페이스로 전달되어야 하는 IP 패킷을 전달하지 않습니다.

Kubernetes 노드는 Pod 간 통신, 다른 노드에 존재하는 Pod와의 통신, Pod와 외부 네트워크 간 통신 등에서 IP 패킷을 다른 네트워크 인터페이스로 전달해야 합니다.

{% include code-header.html %}
```text
Pod A → 가상 네트워크 인터페이스
                  ↓
            Linux Kernel
            (IP Forwarding)
                  ↓
        외부 네트워크 인터페이스
                  ↓
               Internet
```

이를 위해 `net.ipv4.ip_forward`를 활성화하여 Linux 호스트가 IPv4 패킷을 라우터처럼 전달할 수 있도록 설정합니다.

아래 명령어를 실행하여 재부팅 없이 현재 시스템에 설정을 적용합니다.

{% include code-header.html %}
```bash
sudo sysctl --system
```

정상적으로 적용되었는지 다음 명령어로 확인합니다.

{% include code-header.html %}
```bash
sysctl net.ipv4.ip_forward
```

# containerd

Container Runtime은 containerd를 사용할 것입니다.

초기 Kubernetes는 Docker Engine과 직접 연동하여 컨테이너를 관리하였습니다.

{% include code-header.html %}
```
kubelet -> Docker Engine
```

이러한 구조에서는 새로운 Container Runtime을 지원할 때마다 kubelet 내부에 별도의 연동 코드를 구현해야 했습니다. 이를 해결하기 위해 Kubernetes는 특정 런타임에 종속되지 않는 표준 인터페이스인 CRI(Container Runtime Interface)를 정의하였습니다.

그러나 Docker Engine은 CRI를 구현하지 않았으므로, 기존 호환성을 유지하기 위해 Dockershim이라는 어댑터를 도입하였습니다.

{% include code-header.html %}
```
kubelet -- CRI -> Dockershim -> Docker Engine -> containerd -> runc
```

이후 Docker Engine의 내부 구성 요소였던 containerd가 독립적인 프로젝트로 발전하여 CRI를 직접 지원하면서 연동 구조를 단순화할 수 있게 되었습니다.

{% include code-header.html %}
```
kubelet -- CRI -> containerd -> runc
```

containerd, CRI-O 등 CRI를 지원하는 런타임이 등장하면서 Dockershim의 필요성은 줄어들었습니다. 이에 Kubernetes는 유지보수 비용과 구조적 복잡성을 줄이기 위해 v1.20에서 Dockershim을 Deprecated 처리하였으며, v1.24에서 완전히 제거하였습니다.

현재는 CRI를 구현한 다양한 Container Runtime을 사용할 수 있습니다. 그중 containerd는 Docker 생태계에서 오랜 기간 검증되었으며, 폭넓은 사용 사례와 운영 자료를 확보하고 있습니다.

또한 CRI-O 등 다른 런타임을 선택해야 할 특별한 요구사항이 없으므로, 도입 및 운영 과정의 불확실성을 줄이기 위해 containerd를 선택하였습니다.

## 설치

containerd GitHub에서 제공하는 공식 바이너리를 다운로드하여 설치할 것입니다. 현재 환경은 ARM64 이므로 `linux-arm64` 바이너리를 사용합니다.

### 다운로드 및 체크섬 검증

{% include code-header.html %}
```bash
curl -fLO https://github.com/containerd/containerd/releases/download/v2.3.3/containerd-2.3.3-linux-arm64.tar.gz
curl -fLO https://github.com/containerd/containerd/releases/download/v2.3.3/containerd-2.3.3-linux-arm64.tar.gz.sha256sum
```

다운로드한 파일의 체크섬을 확인하여 파일의 데이터 누락이나 변조를 검증하도록 하겠습니다.

{% include code-header.html %}
```bash
sha256sum -c containerd-2.3.3-linux-arm64.tar.gz.sha256sum
```

{% include code-header.html %}
```text
containerd-2.3.3-linux-arm64.tar.gz: OK
```

### 압축 해제 및 버전 확인

`/usr/local`에 압축 해제하여 바이너리를 설치합니다.

{% include code-header.html %}
```bash
sudo tar Cxzvf /usr/local containerd-2.3.3-linux-arm64.tar.gz
```

설치 후 containerd, 그리고 함께 제공되는 ctr CLI의 버전을 확인합니다.

{% include code-header.html %}
```bash
/usr/local/bin/containerd --version
/usr/local/bin/ctr --version
```

{% include code-header.html %}
```text
containerd github.com/containerd/containerd/v2 v2.3.3 ...
ctr github.com/containerd/containerd/v2 v2.3.3
```

## 설정

### systemd 서비스 등록

앞서 시스템의 서비스 관리자가 systemd인 경우에는 kubelet과 Container Runtime 환경 모두 systemd 환경에서 동작하도록 설정해야 한다고 했습니다.

이를 위해 공식 containerd systemd 유닛 파일을 시스템에 설치합니다.

{% include code-header.html %}
```bash
sudo mkdir -p /usr/local/lib/systemd/system

sudo curl -L \
https://raw.githubusercontent.com/containerd/containerd/v2.3.3/containerd.service \
-o /usr/local/lib/systemd/system/containerd.service
```

등록된 유닛 파일을 `cat`으로 확인합니다.

{% include code-header.html %}
```bash
cat /usr/local/lib/systemd/system/containerd.service
```

{% include code-header.html %}
```text
[Service]
ExecStartPre=-/sbin/modprobe overlay
ExecStart=/usr/local/bin/containerd

Delegate=yes
KillMode=process
```

`ExecStartPre`는 containerd 실행 전 overlay 커널 모듈을 로드하라는 의미입니다. 로드 이후에는 `ExecStart`로 containerd 바이너리를 실행합니다.

`Delegate=yes`는 containerd가 생성하는 하위 cgroup을 systemd가 직접 제어하지 않고 containerd에 관리 권한을 위임하도록 합니다.

{% include code-header.html %}
```
systemd
   │
   └── containerd
          │
          └── Container cgroup
```

유닛 파일을 추가했으므로 systemd가 설정을 다시 읽도록 합니다.

{% include code-header.html %}
```bash
sudo systemctl daemon-reload
```

### 설정 파일 생성 및 작성

`/etc/containerd/config.toml`에 containerd 설정 파일을 작성합니다.

{% include code-header.html %}
```bash
sudo vi /etc/containerd/config.toml
```

다음 내용을 작성해야 합니다.

{% include code-header.html %}
```toml
# containerd 설정 파일의 스키마 버전 지정
version = 4

[plugins.'io.containerd.cri.v1.images']
  # 컨테이너 이미지 레이어와 파일 시스템을 관리할 Snapshotter 지정
  snapshotter = 'overlayfs'

[plugins.'io.containerd.cri.v1.runtime'.containerd]
  # 컨테이너 실행 요청 시 기본적으로 사용할 런타임 설정 지정
  default_runtime_name = 'runc'

  [plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.runc]
    # 컨테이너 실행 및 프로세스 관리를 담당할 Runtime Shim 지정
    runtime_type = 'io.containerd.runc.v2'

    [plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.runc.options]
      # Shim이 호출할 실제 OCI Runtime 실행 파일의 경로 지정
      BinaryName = '/usr/local/sbin/runc'

      # kubelet과 cgroup 관리 방식을 일치시키기 위해 systemd cgroup 드라이버 사용
      SystemdCgroup = true
```

아직 시스템에 runc가 설치되지 않았으므로 이를 설치하고 최종적으로 containerd를 실행시킬 것입니다.

# runc

runc는 OCI 명세를 따르는 오픈소스 프로젝트로, containerd와 마찬가지로 Container Runtime이지만 두 계층의 책임 영역이 다릅니다.

containerd가 이미지 다운로드, 저장, 생성 및 실행 요청, 생명주기 관리를 담당한다면, runc는 Linux 커널의 cgroup, namespace 등의 기능을 통해 실제로 격리된 컨테이너 프로세스를 생성하고 실행하는 것을 담당합니다.

containerd는 위에 설정한 것처럼 Linux에서 컨테이너를 생성할 때 OCI Runtime으로 runc를 사용합니다.

>**OCI (Open Container Initiative)**
>
>컨테이너 이미지와 Container Runtime에 대한 개방형 표준을 정의하는 프로젝트입니다.
>
>이미지의 구조, 메타데이터, 레이어 형식, 실행 환경, 생명주기, 배포 및 다운로드에 대한 API 규격 등의 컨테이너 관련 다양한 표준을 관리합니다.

## 설치

### 다운로드 및 체크섬 검증

containerd와 마찬가지로 공식 runc GitHub에서 제공하는 ARM64용 바이너리를 다운로드하여 설치합니다.

{% include code-header.html %}
```bash
curl -fLO https://github.com/opencontainers/runc/releases/download/v1.5.1/runc.arm64
curl -fLO https://github.com/opencontainers/runc/releases/download/v1.5.1/runc.sha256sum
```

다운로드 후 체크섬을 검증합니다.

{% include code-header.html %}
```bash
grep 'runc.arm64$' runc.sha256sum | sha256sum -c -
```

{% include code-header.html %}
```text
runc.arm64: OK
```

### 설치 및 버전 확인

`/usr/local/sbin/`에 runc를 설치합니다.

{% include code-header.html %}
```bash
sudo install -m 755 runc.arm64 /usr/local/sbin/runc
```

정상적으로 설치가 완료되면 다음 명령어로 버전을 확인할 수 있습니다.

{% include code-header.html %}
```bash
/usr/local/sbin/runc --version
```

{% include code-header.html %}
```text
runc version 1.5.1
...
```

# containerd 실행

위 작업이 모두 완료되면 containerd를 다음 명령어로 실행합니다.

{% include code-header.html %}
```bash
sudo systemctl enable --now containerd
```

서비스 상태는 다음 명령어로 확인합니다.

{% include code-header.html %}
```bash
sudo systemctl status containerd
```

{% include code-header.html %}
```text
Active: active (running)
```

`enable` 옵션은 시스템 재부팅 이후에도 containerd를 자동으로 실행되도록 하며, `--now`는 현재 즉시 서비스를 시작합니다.

## 설정 적용 확인

containerd에 구성했던 설정이 제대로 적용되었는지 확인합니다.

### containerd 데몬 통신 확인

{% include code-header.html %}
```bash
sudo /usr/local/bin/ctr version
```

Client와 Server 정보가 모두 출력된다면 containerd 데몬과 정상적으로 통신하고 있는 것입니다.

### CRI 플러그인 상태 확인

{% include code-header.html %}
```bash
sudo /usr/local/bin/ctr plugins ls \
  | grep 'io.containerd.cri.v1'
```

Kubernetes가 containerd를 Container Runtime으로 사용하려면 CRI 플러그인이 활성화되어 있어야 합니다.

containerd 2.x에서는 다음 두 플러그인이 `ok` 상태여야 합니다.

{% include code-header.html %}
```text
io.containerd.cri.v1    images     ...    ok
io.containerd.cri.v1    runtime    ...    ok
```

- `images`: 컨테이너 이미지 다운로드 및 관리
- `runtime`: Pod Sandbox 및 컨테이너 생명주기 관리

### systemd cgroup 설정 확인

{% include code-header.html %}
```bash
sudo /usr/local/bin/containerd config dump \
  | grep -n 'SystemdCgroup'
```

다음과 같이 설정되어 있는지 확인합니다.

{% include code-header.html %}
```text
SystemdCgroup = true
```

---

이렇게 Kubernetes 설치를 위한 사전 작업이 모두 완료되었습니다. 다음 글에서는 kubelet, kubeadm, kubectl을 설치해 클러스터를 초기화한 뒤, Helm을 설치하고 CNI 플러그인인 Cilium을 구성하는 과정과 각 구성 요소의 업데이트 방법을 다루겠습니다.

# 참고자료

[**About cgroup v2**](https://kubernetes.io/docs/concepts/architecture/cgroups)

[**validators/types_unix.go**](https://github.com/kubernetes/system-validators/blob/main/validators/types_unix.go)

[**eBPF Documentation**](https://ebpf.io/what-is-ebpf)

[**Container Runtimes**](https://kubernetes.io/docs/setup/production-environment/container-runtimes)

[**Ports and Protocols**](https://kubernetes.io/docs/reference/networking/ports-and-protocols)

[**Fresh Swap Features for Linux Users in Kubernetes 1.32**](https://kubernetes.io/blog/2025/03/25/swap-linux-improvements)

[**Swap memory management**](https://v1-36.docs.kubernetes.io/docs/concepts/cluster-administration/swap-memory-management)

[**Overlay Filesystem**](https://docs.kernel.org/filesystems/overlayfs.html)

[**flannel-io/flannel**](https://github.com/flannel-io/flannel)

[**Container Runtime Interface (CRI)**](https://kubernetes.io/docs/concepts/containers/cri)

[**Dockershim: The Historical Context**](https://kubernetes.io/blog/2022/05/03/dockershim-historical-context)

[**Getting started with containerd**](https://github.com/containerd/containerd/blob/main/docs/getting-started.md)
