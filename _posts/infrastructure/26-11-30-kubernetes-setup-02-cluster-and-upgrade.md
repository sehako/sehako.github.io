---
title: Kubernetes 구축 - 클러스터 구성과 업데이트 관리 (kubeadm, Helm, Cilium)
categories:
  - 배포와 인프라
toc: true
toc_sticky: true
published: true
date: 2026-11-30

permalink: "/infrastructure/kubernetes-setup-02-cluster-and-upgrade/"
---

[이전 글](/infrastructure/kubernetes-setup-01-prerequisites/)에서는 Kubernetes 구축을 위해 시스템 환경을 확인하고 Container Runtime인 containerd와 runc를 설치했습니다. 이번 글에서는 Kubernetes와 Helm, Cilium을 설치하고, 이들 구성 요소의 업데이트 방법을 정리합니다.

# Kubernetes 구성 요소 설치

Kubernetes 구성 요소인 kubeadm, kubelet, kubectl은 바이너리를 직접 다운로드하거나 운영체제의 패키지 매니저를 통해 설치할 수 있습니다.

바이너리를 직접 다운로드하는 방식은 관련 의존성 설치와 systemd 서비스 설정 등을 직접 수행해야 하며, 버전 업데이트 시에도 변경된 의존성이나 기본 설정 파일을 직접 확인하고 반영해야 합니다.

반면 패키지 매니저를 사용하면 바이너리뿐만 아니라 해당 버전에 맞는 의존성과 기본 설정 파일을 함께 관리할 수 있습니다. 또한 Kubernetes 공식 패키지 저장소는 마이너 버전별로 분리되어 있어 버전 관리에도 용이합니다.

따라서 초기 설치의 편의성뿐만 아니라 향후 Kubernetes 버전 업데이트 및 유지보수에 필요한 관리 비용을 줄이기 위해 패키지 매니저 방식을 선택했습니다.

## RPM 저장소 등록

Oracle Linux 9 버전은 Red Hat 기반 배포판입니다. 이는 RPM(Red Hat Package Manager) 기반 패키지 관리 시스템을 사용하며, 여기에 패키지 저장소를 등록하기 위해 `/etc/yum.repos.d/kubernetes.repo` 파일을 만들어 다음 내용을 작성해야 합니다.

{% include code-header.html %}
```bash
sudo vi /etc/yum.repos.d/kubernetes.repo
```

{% include code-header.html %}
```text
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.36/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.36/rpm/repodata/repomd.xml.key
exclude=kubelet kubeadm kubectl cri-tools kubernetes-cni
```

여기서 `exclude`로 Kubernetes 관련 패키지들을 제외한 것들을 볼 수 있는데, 이는 Kubernetes 구성 요소 업데이트에 있어서 다음 사항들을 고려해야 하기 때문입니다.

- 구성 요소 간 버전 호환성
- Control Plane과 Worker 노드의 업데이트 순서
- 노드에서 실행 중인 워크로드의 안전한 처리

따라서 일반적인 시스템 업데이트 과정에서 Kubernetes 패키지가 의도치 않게 업데이트되지 않도록 하는 것입니다.

## 설치

패키지 저장소를 등록하면 이제 kubelet, kubeadm, kubectl을 설치하겠습니다. 각 구성 요소는 다음 작업을 수행합니다.

- kubeadm: Kubernetes 클러스터의 초기 구성(부트스트랩) 및 업데이트를 수행하는 도구
- kubelet: 클러스터의 각 노드에서 실행되며, Pod에 정의된 컨테이너가 정상적으로 실행되도록 관리하는 에이전트
- kubectl: Kubernetes API Server와 통신하여 클러스터의 리소스를 조회하고 관리하는 명령줄 도구(CLI)

다음 명령어로 구성 요소를 설치합니다.

{% include code-header.html %}
```bash
sudo dnf install -y kubelet kubeadm kubectl --disableexcludes=kubernetes
```

설치 시 `--disableexcludes=kubernetes`를 활용하여 Kubernetes 저장소에 정의된 패키지 제외 설정을 무시하도록 합니다.

설치가 성공적으로 이루어졌다면 다음 명령어로 구성 요소들의 버전을 확인할 수 있습니다.

{% include code-header.html %}
```bash
kubeadm version -o short
kubelet --version
kubectl version --client
```

{% include code-header.html %}
```text
v1.36.4
Kubernetes v1.36.4
Client Version: v1.36.4
Kustomize Version: v5.8.1
```

## kubelet 활성화

다음 명령어로 kubelet을 활성화합니다.

{% include code-header.html %}
```bash
sudo systemctl enable --now kubelet
```

## Control Plane 초기화

`kubeadm init`으로 Kubernetes 클러스터의 Control Plane을 초기화합니다. 이 명령어는 다음과 같은 작업을 수행합니다.

- **사전 점검:** 호스트 설정, 필수 포트, Container Runtime 등 Kubernetes 실행에 필요한 환경을 검증합니다.
- **인증서 생성:** 클러스터 내부 통신 및 각 구성 요소의 인증에 필요한 CA와 TLS 인증서를 생성합니다.
- **kubeconfig 생성:** 각 구성 요소 및 관리자가 API Server에 접근하기 위한 설정 파일을 생성합니다.
- **Static Pod Manifest 생성:** kube-apiserver, kube-controller-manager, kube-scheduler, etcd의 실행 명세를 `/etc/kubernetes/manifests/`에 생성합니다.
- **Control Plane 실행:** kubelet의 설정을 구성하고, kubelet이 Static Pod Manifest를 기반으로 Control Plane 구성 요소를 실행하도록 합니다.
- **클러스터 초기 설정:** 클러스터 설정 저장, Control Plane 노드 지정, RBAC 및 Bootstrap Token 설정 등을 수행합니다.
- **기본 Add-on 설치:** CoreDNS와 kube-proxy를 설치합니다.

현재 구축 환경에서는 다음 명령어를 사용합니다.

{% include code-header.html %}
```bash
sudo kubeadm init \
  --kubernetes-version=v1.36.4 \
  --apiserver-advertise-address=10.0.0.43 \
  --pod-network-cidr=10.244.0.0/16 \
  --cri-socket=unix:///run/containerd/containerd.sock \
  --skip-phases=addon/kube-proxy
```

각 옵션에 대해서 하나씩 알아보겠습니다.

- kubernetes-version

구축할 Kubernetes Control Plane의 버전을 지정합니다.

설치 과정의 재현성을 확보하고 의도하지 않은 버전이 설치되는 것을 방지하기 위해 명시합니다. 해당 옵션은 이미 설치된 kubeadm, kubelet, kubectl의 바이너리 버전을 변경하지 않습니다.

- apiserver-advertise-address

API Server가 자신의 접근 주소로 알릴 IP 주소를 지정합니다.

현재 환경에서는 OCI 인스턴스에 할당된 Private IP를 사용합니다. 다음 명령어로 호스트에 할당된 IP 주소를 확인할 수 있습니다.

{% include code-header.html %}
```bash
ip route show
```

해당 옵션을 생략하면 kubeadm은 기본 게이트웨이와 연결된 네트워크 인터페이스를 기반으로 IP 주소를 자동 탐색합니다.

- pod-network-cidr

클러스터 전체에서 Pod에 할당할 IP 주소 대역을 지정합니다.

해당 옵션을 지정하면 kubeadm은 kube-controller-manager가 클러스터 전체의 Pod CIDR을 기반으로 각 노드에 개별 Pod CIDR을 할당하도록 구성합니다.

{% include code-header.html %}
```
Cluster Pod CIDR (10.244.0.0/16)
              |
    kube-controller-manager
              |
      노드별 CIDR 할당
              |
    +---------+---------+
    |                   |
Node 1               Node 2
10.244.0.0/24        10.244.1.0/24
```

이후 CNI는 노드에 할당된 Pod CIDR을 기반으로 각 Pod에 IP 주소를 할당할 수 있습니다.

현재 환경에서는 Cilium의 Kubernetes IPAM 모드를 사용할 예정이므로 해당 옵션을 지정합니다.

Pod CIDR은 호스트 네트워크 및 Service CIDR과 중복되지 않도록 구성해야 합니다.

- cri-socket

Kubernetes가 사용할 Container Runtime의 CRI Socket 경로를 지정합니다.

현재 환경에서는 containerd를 사용하므로 `/run/containerd/containerd.sock`을 지정합니다.

해당 옵션을 생략하면 kubeadm이 CRI Socket을 자동 탐색하지만, 사용할 Container Runtime을 명확하게 지정하기 위해 명시합니다.

- skip-phases

특정한 단계를 건너뛰도록 합니다. 추후 Cilium이 kube-proxy 역할을 대신할 예정이므로 kube-proxy를 설치하는 단계는 건너뛰도록 명시합니다.

## kubeconfig 설정

kubectl은 독립적인 CLI 프로그램이기 때문에 다음 정보를 알지 못합니다.

- 접속 대상이 되는 Kubernetes 클러스터
- API Server의 IP 주소와 포트
- API Server의 신뢰 유무
- 인증을 위한 사용자 정보

이러한 정보를 제공하는 파일이 kubeadm이 생성한 kubeconfig입니다.

kubectl은 기본적으로 `$HOME/.kube`에서 kubeconfig 파일을 탐색하기 때문에 kubeadm이 생성한 `/etc/kubernetes/admin.conf`를 해당 경로에 복사합니다.

{% include code-header.html %}
```bash
mkdir -p $HOME/.kube

sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config

sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

마지막 명령어는 현재 리눅스 사용자에게 파일 소유권을 부여하는 명령어입니다. 이를 통해서 일반 리눅스 사용자도 `sudo` 없이 kubectl을 사용할 수 있게 됩니다.

>해당 파일에 포함된 인증서는 `kubeadm:cluster-admins` 그룹에 속하기 때문에 이 파일을 외부에 유출하지 않도록 해야 합니다.

# Helm

Helm은 Kubernetes에서 실행되는 애플리케이션의 설치, 업데이트, 삭제 및 버전 관리를 지원하는 패키지 매니저입니다.

일반적으로 Kubernetes에 애플리케이션을 배포하려면 Deployment, Service, ConfigMap, HTTPRoute 등 여러 매니페스트를 작성하고 관리해야 합니다.

Helm은 이러한 매니페스트를 Chart라는 단일 단위로 패키징하여 버전 관리, 공유, 설치 및 롤백을 하나의 릴리스로 관리할 수 있도록 합니다.

## 설치

설치는 Helm 공식 사이트에서 제공하는 스크립트를 다운로드받아 실행함으로써 간단하게 설치할 수 있습니다.

{% include code-header.html %}
```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4

chmod 700 get_helm.sh

./get_helm.sh
```

성공적으로 설치가 되었다면 다음 명령어를 통해 Helm의 버전을 확인할 수 있습니다.

{% include code-header.html %}
```bash
helm version
```

{% include code-header.html %}
```text
version.BuildInfo{Version:"v4.2.4", GitCommit:"3900f434fd3ef2b84065dc04508df48f288dba00", GitTreeState:"clean", GoVersion:"go1.26.5", KubeClientVersion:"v1.36"}
```

# Cilium CNI

Kubernetes에서는 Pod 간 네트워크 통신을 구성하기 위해 Flannel, Calico, Cilium 등의 CNI 플러그인을 사용합니다.

Cilium은 Linux 커널의 eBPF 기술을 기반으로 네트워크 패킷을 처리하며, 다음과 같은 특징을 제공합니다.

- **효율적인 패킷 처리:** eBPF를 활용하여 기존 iptables 기반의 패킷 처리 과정에서 발생하는 오버헤드를 줄일 수 있습니다.
- **kube-proxy 대체:** Kubernetes Service의 트래픽 분산 기능을 eBPF 기반으로 구현할 수 있습니다.
- **L7 네트워크 정책:** IP와 포트뿐만 아니라 HTTP Method, Path 등 애플리케이션 계층의 접근 제어를 지원합니다.
- **네트워크 관측:** Hubble을 통해 Pod 간 통신 흐름, 서비스 간 의존 관계, 네트워크 정책에 의해 차단된 트래픽 등을 확인할 수 있습니다.

정리하면 Cilium은 eBPF를 중심으로 네트워킹, 보안, 관측 기능을 하나의 솔루션으로 통합하여 제공하기 때문에 추후 확장성이 좋다고 판단하여 Cilium을 채택했습니다.

## VXLAN 커널 모듈 준비

Cilium은 Native Routing과 VXLAN 커널 모듈을 사용하는 Tunnel Routing을 지원합니다.

Native Routing은 캡슐화 비용이 없다는 장점이 있지만, Underlay Network에서 각 노드의 Pod CIDR을 직접 라우팅할 수 있어야 합니다.

반면 Tunnel Routing은 기존 물리 네트워크 구성과 독립적으로 Pod 네트워크를 구축할 수 있어 여기서는 VXLAN을 활용한 Tunnel Routing 방식을 사용하겠습니다.

재부팅 이후에도 자동으로 VXLAN 모듈을 불러오도록 설정합니다.

{% include code-header.html %}
```bash
sudo vi /etc/modules-load.d/cilium.conf
```

설정 파일에 다음과 같이 작성합니다.

{% include code-header.html %}
```text
vxlan
```

현재 부팅 세션에서도 VXLAN을 불러오도록 합니다.

{% include code-header.html %}
```bash
sudo modprobe vxlan
```

다음 명령어로 불러와졌는지 확인할 수 있습니다.

{% include code-header.html %}
```bash
lsmod | grep vxlan
```

## Kubernetes 네트워크 상태 확인

Cilium 설치 전에 현재 Kubernetes가 Pod CIDR을 어떻게 관리하고 있는지 확인합니다.

{% include code-header.html %}
```bash
kubectl get node \
  -o custom-columns=NAME:.metadata.name,POD_CIDR:.spec.podCIDR,POD_CIDRS:.spec.podCIDRs
```

{% include code-header.html %}
```
NAME          POD_CIDR        POD_CIDRS
vnic-sehako   10.244.0.0/24   [10.244.0.0/24]
```

kube-controller-manager 설정도 확인합니다.

{% include code-header.html %}
```bash
sudo grep -E -- \
  '--allocate-node-cidrs|--cluster-cidr' \
  /etc/kubernetes/manifests/kube-controller-manager.yaml
```

{% include code-header.html %}
```
--allocate-node-cidrs=true
--cluster-cidr=10.244.0.0/16
```

따라서 Pod CIDR은 다음 구조로 관리된다는 것을 확인할 수 있습니다.

{% include code-header.html %}
```
Cluster Pod CIDR
10.244.0.0/16
        ↓
kube-controller-manager
        ↓
Node Pod CIDR
10.244.0.0/24
```

Kubernetes가 이미 노드별 Pod CIDR을 관리하고 있으므로 Cilium의 별도 Cluster Pool을 사용하지 않고 Kubernetes IPAM을 사용합니다.

{% include code-header.html %}
```
ipam.mode=kubernetes
```

이 경우 Cilium은 `Node.spec.podCIDR`에 할당된 범위에서 Pod IP를 관리하게 됩니다.

## Helm 저장소 등록 및 설치

Cilium 공식 Helm 저장소를 등록합니다.

{% include code-header.html %}
```bash
helm repo add cilium https://helm.cilium.io/
```

저장소 정보를 갱신합니다.

{% include code-header.html %}
```bash
helm repo update
```

이후 등록된 Cilium Helm Chart를 활용하여 Cilium을 설치합니다.

{% include code-header.html %}
```bash
helm install cilium cilium/cilium \
  --version 1.20.1 \
  --namespace kube-system \
  --set ipam.mode=kubernetes \
  --set routingMode=tunnel \
  --set tunnelProtocol=vxlan \
  --set kubeProxyReplacement=true \
  --set k8sServiceHost=10.0.0.43 \
  --set k8sServicePort=6443 \
  --set operator.replicas=1 \
  --set hubble.enabled=true
```

각 설정이 의미하는 것은 다음과 같습니다.

- **ipam.mode**: Kubernetes가 관리하는 Node.spec.podCIDR 사용
- **routingMode, tunnelProtocol**: OCI Underlay 라우팅에 Pod CIDR을 직접 의존시키지 않음
- **kubeProxyReplacement**: kube-proxy 역할 대체 여부
- **operator.replicas**: 단일 노드 환경이므로 Operator HA 구성 제외
- **hubble.enabled**: 이후 네트워크 흐름 관측에 활용하기 위해 Hubble Core 유지
- **k8sServiceHost, k8sServicePort**: Kubernetes API Server 및 포트 지정, Cilium이 kube-proxy를 대체하므로 이 설정이 필요

설치가 성공적으로 완료되면 다음 명령어로 확인할 수 있습니다.

{% include code-header.html %}
```bash
helm list -n kube-system
```

{% include code-header.html %}
```text
NAME    NAMESPACE       REVISION        UPDATED                                 STATUS          CHART           APP VERSION
cilium  kube-system     5               2026-11-05 08:36:00.891772677 +0000 UTC deployed        cilium-1.20.1   1.20.1
```

## Oracle Linux firewalld 설정

Cilium 설치 이후 Pod IP는 정상적으로 할당되었으나, CoreDNS가 Kubernetes API Server에 접근하지 못해 준비 상태로 전환되지 않는 문제가 발생했습니다.

호스트의 라우팅 테이블에는 정상적으로 경로가 등록되어 있었으나, Oracle Linux의 firewalld가 Pod에서 호스트로 들어오는 트래픽을 차단하고 있었습니다.

이를 해결하기 위해 Pod CIDR을 firewalld의 `trusted` Zone에 등록합니다.

{% include code-header.html %}
```bash
sudo firewall-cmd \
  --permanent \
  --zone=trusted \
  --add-source=10.244.0.0/16

sudo firewall-cmd --reload
```

설정 적용 여부를 확인합니다.

{% include code-header.html %}
```
sudo firewall-cmd --zone=trusted --list-all
```

{% include code-header.html %}
```text
trusted (active)
...
  sources: 10.244.0.0/16
...
```

설정 적용 이후 CoreDNS가 Kubernetes API Server와 정상적으로 통신하면서 Ready 상태로 전환되었습니다.

해당 설정은 Cilium의 필수 설치 과정이 아니라, 호스트 방화벽에 의한 네트워크 차단을 해결하기 위한 환경별 설정입니다. `kubeProxyReplacement=true`는 Kubernetes Service 네트워크를 대체하는 옵션이므로 호스트 방화벽에 의한 트래픽 차단 문제를 해결한다고 보장할 수 없습니다.

또한 `trusted` Zone은 해당 Pod CIDR에서 유입되는 트래픽을 광범위하게 허용하므로, 운영 환경에서는 필요한 트래픽만 허용하도록 보다 세밀한 방화벽 정책을 구성하는 것이 바람직합니다.

# 단일 노드 스케줄링 허용

Kubernetes에서 `Taint`는 특정 노드에 Pod가 스케줄링되는 것을 제한하기 위한 설정입니다.

노드에 Taint가 설정되어 있으면 해당 Taint를 허용하는 `Toleration`을 가진 Pod만 그 노드에 스케줄링될 수 있습니다.

`kubeadm`으로 생성한 Control Plane 노드에는 기본적으로 다음과 같은 Taint가 설정됩니다.

{% include code-header.html %}
```
node-role.kubernetes.io/control-plane:NoSchedule
```

`NoSchedule`은 해당 Taint를 허용하는 Toleration이 없는 일반 Pod를 이 노드에 새로 스케줄링하지 않도록 하는 효과를 가집니다.

멀티 노드 환경에서는 Control Plane과 Worker 노드를 분리하기 때문에 이 설정을 유지하는 것이 일반적입니다.

하지만 현재 환경은 하나의 노드가 Control Plane과 Worker 역할을 모두 수행해야 하므로 해당 Taint를 제거하여 일반 워크로드도 Control Plane 노드에 스케줄링될 수 있도록 합니다.

## Taint 확인 및 제거

현재 노드에 설정된 Taint를 확인합니다.

{% include code-header.html %}
```bash
kubectl describe node $(kubectl get nodes -o jsonpath='{.items[0].metadata.name}') | grep Taints
```

기본적으로 다음과 같은 Taint가 존재할 수 있습니다.

{% include code-header.html %}
```
node-role.kubernetes.io/control-plane:NoSchedule
```

노드 이름을 변수에 저장합니다.

{% include code-header.html %}
```bash
NODE=$(kubectl get nodes -o jsonpath='{.items[0].metadata.name}')
```

Control Plane 노드의 `NoSchedule` Taint를 제거합니다.

{% include code-header.html %}
```bash
kubectl taint nodes "$NODE" node-role.kubernetes.io/control-plane:NoSchedule-
```

명령 마지막의 `-`는 해당 Taint를 제거한다는 의미입니다.

Taint가 제거되면 Control Plane 역할은 그대로 유지되지만, 일반 Pod도 해당 노드에 스케줄링될 수 있습니다. 즉, 다음과 같이 동작합니다.

{% include code-header.html %}
```text
노드
├── Control Plane 역할 수행
└── 일반 워크로드 실행 가능
```

# 업데이트 관리

설치 내용을 정리하다 보니 runc, containerd, Kubernetes 등 여러 구성 요소에 대해서 다음 업데이트가 존재했습니다.

- **runc**: 1.5.1 -> 1.5.3
- **containerd**: 2.3.3 -> 2.3.7
- **Kubernetes**: 1.36.4 -> 1.36.7
- **Cilium**: 1.20.1 -> 1.20.5

따라서 이러한 최신 업데이트에 맞춰서 Container Runtime, Kubernetes, Cilium을 업데이트하는 과정을 정리합니다.

## runc

runc는 컨테이너의 생성, 실행, 종료 등의 작업에 호출되기 때문에 별도의 서비스 재시작 없이 바이너리 교체만 진행하면 됩니다.

우선 공식 바이너리를 다운로드합니다.

{% include code-header.html %}
```bash
curl -fLO https://github.com/opencontainers/runc/releases/download/v1.5.3/runc.arm64
curl -fLO https://github.com/opencontainers/runc/releases/download/v1.5.3/runc.sha256sum
```

다운로드 이후 체크섬을 검증합니다.

{% include code-header.html %}
```bash
grep 'runc.arm64$' runc.sha256sum | sha256sum -c -
```

{% include code-header.html %}
```text
runc.arm64: OK
```

이후 기존 바이너리를 교체합니다.

{% include code-header.html %}
```bash
sudo install -m 755 runc.arm64 /usr/local/sbin/runc.new
sudo mv -f /usr/local/sbin/runc.new /usr/local/sbin/runc
```

임시 파일에 설치한 뒤 `mv`로 이름을 바꾸면, 실행 중인 바이너리를 직접 덮어쓰지 않고 한 번에 교체할 수 있습니다.

버전 확인을 통해 업데이트가 성공적으로 진행되었는지 확인합니다.

{% include code-header.html %}
```bash
runc --version
```

{% include code-header.html %}
```text
runc version 1.5.3
commit: v1.5.3-0-g46365c629
spec: 1.3.0
go: go1.26.11
libseccomp: 2.6.1
libpathrs: 0.2.6
```

## containerd

containerd는 백그라운드에서 지속적으로 실행되기 때문에 바이너리 교체 후 서비스를 재시작해야 합니다. runc와 마찬가지로 업데이트하고자 하는 공식 바이너리를 먼저 다운로드합니다.

{% include code-header.html %}
```bash
curl -fLO https://github.com/containerd/containerd/releases/download/v2.3.7/containerd-2.3.7-linux-arm64.tar.gz
curl -fLO https://github.com/containerd/containerd/releases/download/v2.3.7/containerd-2.3.7-linux-arm64.tar.gz.sha256sum
```

체크섬 검증을 통해 파일을 확인합니다.

{% include code-header.html %}
```bash
sha256sum -c containerd-2.3.7-linux-arm64.tar.gz.sha256sum
```

{% include code-header.html %}
```text
containerd-2.3.7-linux-arm64.tar.gz: OK
```

### 기존 설정 백업

업데이트 실패 시 기존 바이너리와 설정을 복구하기 위해 백업을 진행합니다. 여기서는 `~/backup/containerd-2.3.3/`에 백업을 진행합니다.

{% include code-header.html %}
```bash
mkdir -p ~/backup/containerd-2.3.3/bin
mkdir -p ~/backup/containerd-2.3.3/etc

sudo cp -a /usr/local/bin/containerd* \
  /usr/local/bin/ctr \
  ~/backup/containerd-2.3.3/bin/

sudo cp -a /etc/containerd \
  ~/backup/containerd-2.3.3/etc/
```

### 노드 유지보수 준비

멀티 노드 클러스터라면 `drain`을 통해 기존 Pod를 안전하게 퇴거시키는 것이 좋습니다.

{% include code-header.html %}
```bash
kubectl drain <NODE_NAME> --ignore-daemonsets
```

이 시스템은 단일 노드로 구성되어 있으므로 `cordon`을 통해 기존 Pod를 제거하지 않고 신규 Pod의 일반적인 스케줄링만 제한합니다.

{% include code-header.html %}
```bash
kubectl cordon <NODE_NAME>
```

{% include code-header.html %}
```text
node/<NODE_NAME> cordoned
```

참고로 노드의 이름은 다음 명령어로 확인할 수 있습니다.

{% include code-header.html %}
```bash
kubectl get nodes
```

두 명령어의 차이는 다음과 같습니다.

|구분|Cordon|Drain|
|---|---|---|
|신규 Pod 일반 스케줄링 제한|O|O|
|기존 Pod 퇴거|X|O|
|다른 노드로 워크로드 이전 유도|X|O|
|단일 노드에서 기존 서비스 유지에 유리|O|X|

### 업데이트 진행

우선 containerd 서비스를 중지시킵니다.

{% include code-header.html %}
```bash
sudo systemctl stop containerd
```

이후 바이너리 교체를 진행합니다.

{% include code-header.html %}
```bash
sudo tar Cxzvf /usr/local containerd-2.3.7-linux-arm64.tar.gz
```

이후 정상적으로 변경되었는지 버전 확인을 통해 확인합니다.

{% include code-header.html %}
```bash
containerd --version
```

{% include code-header.html %}
```text
containerd github.com/containerd/containerd/v2 v2.3.7...
```

containerd 서비스를 재시작하고 `uncordon`을 통해 노드의 스케줄링 제한을 해제합니다.

{% include code-header.html %}
```bash
sudo systemctl start containerd
```

{% include code-header.html %}
```bash
kubectl uncordon <NODE_NAME>
```

{% include code-header.html %}
```text
node/<NODE_NAME> uncordoned
```

## Kubernetes

업데이트 진행 전 버전 확인, Control Plane, 애플리케이션이 정상적으로 동작하는지 확인합니다.

{% include code-header.html %}
```bash
kubectl version
kubectl get nodes -o wide
kubectl get pods -A

kubectl get --raw='/readyz?verbose'
```

{% include code-header.html %}
```text
...
readyz check passed
```

### 기존 설정 및 데이터 백업

#### Kubernetes 설정

{% include code-header.html %}
```bash
BACKUP_DIR="$HOME/backup/kubernetes-$(date +%Y%m%d-%H%M%S)"

mkdir -p "$BACKUP_DIR"
chmod 700 "$BACKUP_DIR"

sudo cp -a /etc/kubernetes "$BACKUP_DIR/"
sudo cp -a /var/lib/kubelet/config.yaml "$BACKUP_DIR/"
sudo cp -a /etc/yum.repos.d/kubernetes.repo "$BACKUP_DIR/"
sudo cp -a /var/lib/kubelet/instance-config.yaml "$BACKUP_DIR/"
```

각 경로는 다음을 의미합니다.

| 경로                                    | 백업 대상                     |
| --------------------------------------- | ----------------------------- |
| `/etc/kubernetes/manifests`             | Control Plane Static Pod 설정 |
| `/etc/kubernetes/pki`                   | 인증서 및 개인 키             |
| `/etc/kubernetes/*.conf`                | kubeconfig                    |
| `/var/lib/kubelet/config.yaml`          | kubelet 설정                  |
| `/var/lib/kubelet/instance-config.yaml` | 노드별 kubelet 설정           |
| `/etc/yum.repos.d/kubernetes.repo`      | Kubernetes 패키지 저장소 설정 |

#### etcd

또한 클러스터의 상태(Deployment, Service, Secret, ConfigMap 등)는 etcd에 저장됩니다. 따라서 업데이트 전에 etcd도 백업을 해야 합니다.

{% include code-header.html %}
```bash
NODE_NAME=$(kubectl get nodes -o jsonpath='{.items[0].metadata.name}')

kubectl exec -n kube-system "etcd-${NODE_NAME}" -- \
  etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  snapshot save /var/lib/etcd/pre-upgrade-snapshot.db

sudo mv /var/lib/etcd/pre-upgrade-snapshot.db \
  "$BACKUP_DIR/etcd-snapshot.db"

sudo chmod 600 "$BACKUP_DIR/etcd-snapshot.db"
```

{% include code-header.html %}
```text
...
Snapshot saved at /var/lib/etcd/pre-upgrade-snapshot.db
Server version 3.6.0
```

#### 애플리케이션 데이터

이미 배포된 데이터베이스나 PV 데이터가 있다면 이는 관리자가 별도로 백업해야 합니다.

참고로 `kubeadm upgrade` 실행 시에도 백업 디렉터리가 자동으로 생성되지만, 별도의 사전 백업을 대체하는 수단으로는 사용하지 않아야 합니다.

### 패키지 저장소 변경

현재는 1.36.4에서 1.36.7로 패치 업데이트하는 작업이므로 패키지 저장소를 변경할 필요는 없습니다.

하지만 1.36은 2027년 6월 28일에 EOL이 예정되어 있으므로 이 시기 전까지 1.37로 마이너 업데이트를 수행해야 합니다. 이를 대비해 패키지 저장소를 변경 및 업데이트하는 방법을 정리합니다.

패키지 저장소 정의 파일에 접근합니다.

{% include code-header.html %}
```bash
sudo vi /etc/yum.repos.d/kubernetes.repo
```

그리고 기존 버전 명시를 다음과 같이 수정합니다.

{% include code-header.html %}
```text
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.37/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.37/rpm/repodata/repomd.xml.key
exclude=kubelet kubeadm kubectl cri-tools kubernetes-cni
```

패키지 저장소 변경 유무와 관계없이 이후 작업 과정은 동일합니다.

### kubeadm 업데이트

다음 명령어로 현재 패키지 저장소에서 업데이트 가능한 버전을 확인할 수 있습니다.

{% include code-header.html %}
```bash
sudo dnf list --showduplicates kubeadm \
  --disableexcludes=kubernetes
```

그리고 다음 명령어로 kubeadm을 업데이트합니다.

{% include code-header.html %}
```bash
K8S_VERSION=1.36.7
sudo dnf install -y \
  kubeadm-"${K8S_VERSION}-*" \
  --disableexcludes=kubernetes
```

버전을 확인하여 업데이트 성공 여부를 확인합니다.

{% include code-header.html %}
```bash
kubeadm version
```

{% include code-header.html %}
```text
...GitVersion:"v1.36.7"...
```

kubeadm을 먼저 업데이트하는 이유는 kubeadm이 새로운 버전의 Kubernetes Control Plane을 구성하고 업데이트하는 역할을 담당하기 때문입니다.

### Control Plane 업데이트

다음 명령어로 클러스터 업데이트 계획을 확인할 수 있습니다.

{% include code-header.html %}
```bash
sudo kubeadm upgrade plan
```

{% include code-header.html %}
```text
...
COMPONENT                 NODE          CURRENT   TARGET
kube-apiserver            vnic-sehako   v1.36.4   v1.36.7
kube-controller-manager   vnic-sehako   v1.36.4   v1.36.7
kube-scheduler            vnic-sehako   v1.36.4   v1.36.7
kube-proxy                              1.36.4    v1.36.7
CoreDNS                                 v1.14.2   v1.14.2
etcd                      vnic-sehako   3.6.8-0   3.6.8-0
...
```

다음 명령어로 업데이트를 진행합니다.

{% include code-header.html %}
```bash
sudo kubeadm upgrade apply "v${K8S_VERSION}"
```

이 명령어는 기존 클러스터의 상태를 유지하면서 Control Plane의 구성 요소를 업데이트합니다.

업데이트 계획에는 kube-proxy도 표시되므로, 설치를 건너뛴 kube-proxy가 다시 설치되지 않았는지 확인합니다.

{% include code-header.html %}
```bash
kubectl get ds -n kube-system
```

### kubelet, kubectl 업데이트

노드 스케줄링 비활성화를 먼저 진행하고 kubelet과 kubectl을 업데이트합니다.

{% include code-header.html %}
```bash
kubectl cordon <NODE_NAME>
```

{% include code-header.html %}
```bash
sudo dnf install -y \
  kubelet-"${K8S_VERSION}-*" \
  kubectl-"${K8S_VERSION}-*" \
  --disableexcludes=kubernetes
```

업데이트가 완료되면 다음 명령어로 서비스를 재시작합니다.

{% include code-header.html %}
```bash
sudo systemctl daemon-reload
sudo systemctl restart kubelet
```

다음 명령어로 재시작 완료 여부를 확인합니다.

{% include code-header.html %}
```bash
sudo systemctl status kubelet --no-pager

kubectl wait --for=condition=Ready \
  node/<NODE_NAME> --timeout=120s
```

이후 노드 스케줄링을 다시 활성화합니다.

{% include code-header.html %}
```bash
kubectl uncordon <NODE_NAME>
```

Kubernetes 업데이트가 성공적으로 완료되었는지 다음 명령어로 전체적으로 확인합니다.

{% include code-header.html %}
```bash
kubectl version
kubeadm version
kubelet --version

kubectl get nodes -o wide
kubectl get pods -A

kubectl get --raw='/readyz?verbose'
```

## Cilium

Kubernetes 업데이트는 CNI 플러그인을 함께 업데이트하지 않습니다. 현재는 1.36.7 버전과 1.20.1 버전이 잘 호환되지만 CNI 플러그인도 유지보수 대상이므로 한 번 정리해 봤습니다.

### 기존 설정 백업

Cilium은 Helm Chart의 설정을 기반으로 ConfigMap과 Kubernetes 리소스를 생성하므로 기존 Helm Values를 백업해야 합니다.

{% include code-header.html %}
```bash
BACKUP_DIR="$HOME/backup/cilium-$(date +%Y%m%d-%H%M%S)"

mkdir -p "$BACKUP_DIR"
chmod 700 "$BACKUP_DIR"
```

{% include code-header.html %}
```bash
helm get values cilium -n kube-system -o yaml \
  > "$BACKUP_DIR/values.yaml"

helm get values cilium -n kube-system --all -o yaml \
  > "$BACKUP_DIR/computed-values.yaml"

helm get manifest cilium -n kube-system \
  > "$BACKUP_DIR/manifest.yaml"

helm history cilium -n kube-system \
  > "$BACKUP_DIR/history.txt"

kubectl get cm cilium-config -n kube-system -o yaml \
  > "$BACKUP_DIR/cilium-config.yaml"
```

각 파일은 다음을 의미합니다.

| 백업 파일                  | 백업 대상                      |
| ---------------------- | -------------------------- |
| `values.yaml`          | 사용자가 지정한 Helm 설정           |
| `computed-values.yaml` | 기본값을 포함한 전체 Helm 설정        |
| `manifest.yaml`        | Helm이 생성한 Kubernetes 매니페스트 |
| `history.txt`          | Helm 릴리스 변경 이력             |
| `cilium-config.yaml`   | 현재 클러스터에 적용된 Cilium 설정     |

### 업데이트

#### 버전 확인

먼저 등록한 Cilium Helm 저장소를 갱신합니다.

{% include code-header.html %}
```bash
helm repo update cilium
```

그리고 다음 명령어로 Cilium의 버전을 확인할 수 있습니다.

{% include code-header.html %}
```bash
helm search repo cilium/cilium --versions
```

{% include code-header.html %}
```text
NAME            CHART VERSION   APP VERSION     DESCRIPTION
cilium/cilium   1.20.5          1.20.5          eBPF-based Networking, Security, and Observability
...
```

1.20.5 버전이 정상적으로 출력되는 것을 확인할 수 있습니다.

#### 사전 점검

업데이트 전에 Pre-flight Check를 수행해야 합니다. 이를 통해 업데이트할 Cilium 이미지를 미리 다운로드하고 기존 Cilium Network Policy 등의 호환성을 검증하여 장애 가능성을 줄일 수 있습니다.

{% include code-header.html %}
```bash
CILIUM_VERSION=1.20.5

helm install cilium-preflight cilium/cilium \
  --version "$CILIUM_VERSION" \
  --namespace kube-system \
  --set preflight.enabled=true \
  --set agent=false \
  --set operator.enabled=false \
  --set k8sServiceHost=10.0.0.43 \
  --set k8sServicePort=6443
```

다음 명령어로 Pre-flight Check로 생성한 Cilium이 정상적으로 동작하는지 확인할 수 있습니다.

{% include code-header.html %}
```bash
kubectl get deployment -n kube-system \
  cilium-pre-flight-check
```

{% include code-header.html %}
```text
NAME                      READY   UP-TO-DATE   AVAILABLE   AGE
cilium-pre-flight-check   1/1     1            1           68s
```

정상적인 동작이 확인되었으면 Pre-flight Check Helm을 제거합니다.

{% include code-header.html %}
```bash
helm delete cilium-preflight --namespace=kube-system
```

#### Helm Upgrade 진행

기존에 백업한 Helm Values를 기반으로 Cilium을 업데이트합니다.

{% include code-header.html %}
```bash
helm upgrade cilium cilium/cilium \
  --version "$CILIUM_VERSION" \
  --namespace kube-system \
  -f "$BACKUP_DIR/values.yaml" \
  --set upgradeCompatibility=1.20
```

`--set upgradeCompatibility`은 업데이트 과정에서 데이터 경로의 변경에 따른 영향을 최소화하기 위한 옵션으로, 최초 설치 버전 계열을 지정하는 것이 권장됩니다.

최초 설치 버전이 1.20.x 이므로 1.20으로 지정하면 됩니다.

업데이트가 완료되면 Helm 릴리스 버전과 실제 실행 버전을 확인합니다.

{% include code-header.html %}
```bash
helm list -n kube-system
helm history cilium -n kube-system
kubectl -n kube-system exec ds/cilium -- \
  cilium-dbg version
```

주의할 점은 Cilium 업데이트가 무중단을 보장하지 않아, 업데이트 중 연결이 끊길 수 있다는 것입니다.

---

지금까지 Kubernetes와 Helm, Cilium을 설치해 단일 노드 클러스터를 구성하고, 각 구성 요소를 업데이트하는 방법을 정리했습니다. 다음 글에서는 이 클러스터에 Argo CD를 설치하고, Git 저장소에 선언한 상태를 기준으로 애플리케이션을 배포하는 GitOps 환경을 구성하는 과정을 다루겠습니다.

# 참고 자료

[**Installing kubeadm**](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm)

[**Upgrading kubeadm clusters**](https://v1-36.docs.kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade)

[**kubeadm init**](https://kubernetes.io/docs/reference/setup-tools/kubeadm/kubeadm-init)

[**Creating a cluster with kubeadm**](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm)

[**Introduction to Helm**](https://helm.sh/docs/intro/introduction)

[**Installing Helm**](https://helm.sh/docs/intro/install)

[**Installing Addons**](https://kubernetes.io/docs/concepts/cluster-administration/addons)

[**Use Cilium for NetworkPolicy**](https://kubernetes.io/docs/tasks/administer-cluster/network-policy-provider/cilium-network-policy)

[**Installation using Helm**](https://docs.cilium.io/en/stable/installation/k8s-install-helm)

[**Taints and Tolerations**](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration)

[**Safely Drain a Node**](https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/?source=post_page)

[**kubeadm upgrade**](https://kubernetes.io/docs/reference/setup-tools/kubeadm/kubeadm-upgrade)

[**Cilium Upgrade Guide**](https://docs.cilium.io/en/stable/operations/upgrade)
