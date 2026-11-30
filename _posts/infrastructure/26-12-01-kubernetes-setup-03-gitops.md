---
title: Kubernetes 구축 - GitOps 환경 구성 (Argo CD, Helm)
categories:
  - 배포와 인프라
toc: true
toc_sticky: true
published: true
date: 2026-12-01

permalink: "/infrastructure/kubernetes-setup-03-gitops/"
---

[이전 글](/infrastructure/kubernetes-setup-02-cluster-and-upgrade/)에서는 Kubernetes와 Helm, Cilium을 설치해 단일 노드 클러스터를 구성했습니다. 이번 글에서는 해당 클러스터에 Argo CD를 설치하고, Argo CD와 Helm Chart를 활용하여 Nginx 테스트 애플리케이션을 배포하는 GitOps 환경을 구성해 보겠습니다.

# GitOps

GitOps는 Git 저장소에 선언한 상태를 기준으로 인프라와 애플리케이션을 관리하는 방식입니다.

Git에 정의된 상태를 Desired State, 클러스터에서 실제로 동작 중인 상태를 Live State라고 하며, Argo CD는 이 둘을 비교하여 Live State를 Desired State에 맞추는 작업을 담당합니다.

{% include code-header.html %}
```text
Git 저장소 변경
        ↓
Argo CD 변경 감지
        ↓
Helm Chart 렌더링
        ↓
Kubernetes 리소스 생성 / 변경
```

이 구조에서 Helm과 Argo CD의 역할은 다음과 같이 나뉩니다.

- **Helm:** Chart와 Values를 기반으로 원하는 Kubernetes 매니페스트를 생성합니다.
- **Argo CD:** Git의 Desired State와 클러스터의 Live State를 비교하고 리소스의 수명 주기를 관리합니다.

따라서 `helm install`, `helm upgrade`를 지속적인 운영 방식으로 사용하지 않고, Git 저장소를 변경하는 방식으로 애플리케이션을 배포합니다.

# ArgoCD

ArgoCD는 GitOps 환경이 존재하지 않는 시점에 먼저 설치해야 합니다.

## 설치

우선 Argo CD를 설치할 네임스페이스를 생성합니다.

{% include code-header.html %}
```bash
kubectl create namespace argocd
```

이후 공식 설치 매니페스트를 적용합니다.

{% include code-header.html %}
```bash
kubectl apply \
  -n argocd \
  --server-side \
  --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.2/manifests/install.yaml
```

일부 Argo CD CRD(Custom Resource Definition)는 Client-Side Apply의 크기 제한을 초과하므로 `--server-side` 옵션이 필요합니다.

`--force-conflicts`는 Server-Side Apply 과정에서 필드 소유권 충돌이 발생하는 경우 해당 필드의 소유권을 가져와 적용하는 옵션입니다.

다음 명령어로 Argo CD의 Pod가 정상적으로 실행되는지 확인합니다.

{% include code-header.html %}
```bash
kubectl get pods -n argocd
```

## 구성 요소

설치가 완료되면 다음 리소스들이 생성됩니다.

{% include code-header.html %}
```text
argocd 네임스페이스
├── argocd-server
│   └── API / Web UI
├── argocd-repo-server
│   └── Git / Helm 등의 Source 처리
├── argocd-application-controller
│   └── Desired State ↔ Live State 비교 및 Sync
├── argocd-applicationset-controller
├── argocd-notifications-controller
├── Redis
└── 관련 ServiceAccount / RBAC / ConfigMap / Secret

Cluster Scope
├── Application CRD
├── ApplicationSet CRD
├── AppProject CRD
└── ClusterRole / ClusterRoleBinding
```

각 구성 요소는 다음 작업을 수행합니다.

- **argocd-server:** Web UI, CLI, 외부 API 요청을 처리하는 API Server 역할을 합니다. 애플리케이션 상태 조회, Sync 요청, 인증 및 권한 검사를 담당합니다.
- **argocd-application-controller:** Argo CD의 핵심 컨트롤러로, Application CR을 기준으로 Desired State와 Live State를 비교하고 Sync를 수행합니다.
- **argocd-repo-server:** Git 저장소, Helm, Kustomize 등의 Source를 처리하여 Kubernetes 매니페스트를 생성합니다. 직접 리소스를 배포하지는 않으며, 생성한 Desired State를 application-controller에 제공합니다.
- **Redis:** Git 저장소 및 Kubernetes 관련 정보를 캐싱하여 반복적인 요청을 줄입니다.
- **argocd-applicationset-controller:** ApplicationSet CR을 기반으로 여러 Application CR을 자동으로 생성하고 관리합니다.
- **argocd-notifications-controller:** Sync 성공 및 실패 등의 이벤트를 외부 시스템으로 전달합니다.

배포 과정에서 주요 구성 요소는 다음과 같이 협력합니다.

```mermaid
flowchart LR
    User["사용자<br/>Web UI / CLI"] --> Server["argocd-server"]
    Server -->|"Application 조회, Sync 요청"| API["Kubernetes API Server"]
    Controller["application-controller"] <-->|"Application CR 감시"| API
    Controller -->|"매니페스트 요청"| Repo["repo-server"]
    Repo -->|"저장소 조회"| Git["Git 저장소"]
    Controller -->|"Live State 비교, Sync"| API
```

### CRD와 CR

Argo CD를 설치하면 `Application`, `ApplicationSet`, `AppProject` 등의 CRD가 Cluster Scope로 등록됩니다.

CRD는 새로운 Kubernetes 리소스 타입을 정의하는 것이고, 이를 기반으로 생성하는 실제 CR(Custom Resource)은 CRD와는 다른 리소스입니다. Argo CD의 Application CR은 네임스페이스에 속합니다.

{% include code-header.html %}
```text
Application CRD
→ 클러스터 전체에 Application이라는 리소스 타입을 등록

Application/test-app
→ argocd 네임스페이스에 생성되는 실제 Custom Resource
```

### RBAC

Argo CD의 권한은 Kubernetes RBAC와 Argo CD RBAC를 구분해야 합니다.

| 구분 | 제어 대상 |
| --- | --- |
| Kubernetes RBAC | application-controller 등의 구성 요소가 Kubernetes 리소스에 접근하는 권한 |
| Argo CD RBAC | Argo CD 사용자의 애플리케이션 조회, Sync 등의 권한 |

Argo CD 사용자 RBAC는 `argocd-rbac-cm` ConfigMap이나 AppProject의 Role 등으로 설정할 수 있습니다.

## Web UI 접근

외부 포트를 개방하는 대신, 서버에서 포트 포워딩을 설정하고 로컬 PC에서 SSH 터널링으로 접속합니다.

서버에서 다음 명령어로 포트 포워딩을 설정합니다. 이를 통해 서버의 `127.0.0.1:8080` 요청이 `argocd-server` Service의 `443` 포트로 전달됩니다.

{% include code-header.html %}
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

로컬 PC에서는 해당 서버에 SSH 터널링을 수행합니다.

{% include code-header.html %}
```bash
ssh -i ~/.ssh/oci.key \
  -L 8080:127.0.0.1:8080 \
  opc@<OCI_PUBLIC_IP>
```

전체 경로는 다음과 같습니다.

{% include code-header.html %}
```text
로컬 PC localhost:8080
        ↓ SSH Tunnel
서버 localhost:8080
        ↓ kubectl port-forward
argocd-server Service :443
        ↓
argocd-server Pod
```

초기 `admin` 계정의 비밀번호는 서버에서 다음 명령어로 확인할 수 있습니다.

{% include code-header.html %}
```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 -d; echo
```

## Argo CD CLI 설치 (선택)

서버에서 애플리케이션 상태 확인이나 테스트를 편하게 하려면 Argo CD CLI를 설치합니다.

{% include code-header.html %}
```bash
curl -sSL -o argocd-linux-arm64 \
  https://github.com/argoproj/argo-cd/releases/download/v3.5.2/argocd-linux-arm64

sudo install -m 555 argocd-linux-arm64 /usr/local/bin/argocd
```

# GitOps 저장소 구성

설치한 Argo CD를 검증하기 위해 GitOps 저장소를 만들어 Nginx를 배포합니다. 저장소의 구조는 다음과 같습니다.

{% include code-header.html %}
```text
.
├── applications
│   └── test-app
│       ├── Chart.yaml
│       ├── templates
│       │   ├── deployment.yaml
│       │   └── service.yaml
│       └── values.yaml
├── argocd
│   └── applications
│       └── test-app.yaml
├── bootstrap
│   └── root-app.yaml
├── infrastructure
└── README.md
```

| 경로 | 역할 |
| --- | --- |
| `applications` | 애플리케이션의 Helm Chart |
| `argocd/applications` | Argo CD에 등록할 Application CR |
| `bootstrap` | 루트 애플리케이션의 참고 및 재구축용 정의 |
| `infrastructure` | 인프라 구성 요소의 배포 정의 |

## App of Apps 패턴

이 구조는 하나의 Argo CD 애플리케이션이 다른 Application 리소스를 배포하고 관리하는 App of Apps 패턴입니다.

루트 애플리케이션이 여러 하위 Application 리소스를 관리하므로, 최초에 루트 애플리케이션만 등록하면 애플리케이션을 하나씩 수동으로 등록할 필요가 없습니다.

이후 루트 애플리케이션이 바라보는 Git 경로에 Application 리소스를 추가하면, Argo CD가 변경을 감지하여 새로운 애플리케이션을 생성합니다.

{% include code-header.html %}
```text
root-app
└── argocd/applications
        └── test-app (Application CR)
                └── applications/test-app (Helm Chart)
                        └── Deployment, Service
```

## GitHub 토큰 발급

private 저장소를 사용하는 경우에는 인증 정보를 Argo CD에 등록해야 합니다.

Web UI의 Settings → Repositories에서 GitHub Personal Access Token을 이용하여 다음 정보를 입력합니다.

{% include code-header.html %}
```text
Repository URL: https://github.com/sehako/k8s-gitops.git
Username: <GITHUB_USERNAME>
Password: <GITHUB_TOKEN>
```

토큰이 만료되면 Argo CD가 저장소의 정보를 조회할 수 없어 오류가 발생하므로 만료 기간을 관리해야 합니다.

# Helm Chart 작성

## Chart.yaml

`applications/test-app/Chart.yaml`

{% include code-header.html %}
```yaml
apiVersion: v2
name: test-app
description: Test application for Argo CD GitOps validation
type: application
version: 0.1.0
appVersion: "1.28.3"
```

Chart의 이름, 버전, 애플리케이션 버전, 타입 등의 메타데이터를 정의하는 필수 파일입니다. Chart의 타입은 두 가지가 존재합니다.

- **application:** 실제 Kubernetes 리소스를 생성하는 Chart로, 기본값입니다.
- **library:** 여러 애플리케이션 Chart에서 공통으로 사용하는 템플릿 함수나 정의를 재사용하기 위한 Chart입니다.

## values.yaml

`applications/test-app/values.yaml`

{% include code-header.html %}
```yaml
replicaCount: 1

image:
  repository: nginx
  tag: "1.28.3-alpine"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

resources:
  requests:
    cpu: 50m
    memory: 64Mi
  limits:
    cpu: 200m
    memory: 128Mi
```

Chart의 기본 설정값을 담는 파일입니다. `templates/`의 각 파일에서는 `.Values` 객체를 통해 이 파일에 정의한 값에 접근할 수 있습니다.

## deployment.yaml

`applications/test-app/templates/deployment.yaml`

{% include code-header.html %}
```yaml
{% raw %}apiVersion: apps/v1
kind: Deployment

metadata:
  name: {{ .Release.Name }}
  labels:
    app.kubernetes.io/name: {{ .Chart.Name }}
    app.kubernetes.io/instance: {{ .Release.Name }}

spec:
  replicas: {{ .Values.replicaCount }}

  selector:
    matchLabels:
      app.kubernetes.io/name: {{ .Chart.Name }}
      app.kubernetes.io/instance: {{ .Release.Name }}

  template:
    metadata:
      labels:
        app.kubernetes.io/name: {{ .Chart.Name }}
        app.kubernetes.io/instance: {{ .Release.Name }}

    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}

          ports:
            - name: http
              containerPort: 80
              protocol: TCP

          resources:
            {{- toYaml .Values.resources | nindent 12 }}{% endraw %}
```

`templates/` 하위의 파일은 {% raw %}`{{ }}`{% endraw %}를 통해 외부의 값을 불러올 수 있습니다.

- `.Values`: `values.yaml`에 정의한 값
- `.Chart`: `Chart.yaml`에 정의한 값
- `.Release`: Chart가 렌더링되는 릴리스에 대한 정보

>**Argo CD를 사용하는 경우의 `.Release`**
>
>Argo CD는 `helm template`으로 Chart를 렌더링하며, 기본적으로 Argo CD 애플리케이션의 이름을 Helm 릴리스 이름으로 사용합니다.

## service.yaml

`applications/test-app/templates/service.yaml`

{% include code-header.html %}
```yaml
{% raw %}apiVersion: v1
kind: Service

metadata:
  name: {{ .Release.Name }}
  labels:
    app.kubernetes.io/name: {{ .Chart.Name }}
    app.kubernetes.io/instance: {{ .Release.Name }}

spec:
  type: {{ .Values.service.type }}

  selector:
    app.kubernetes.io/name: {{ .Chart.Name }}
    app.kubernetes.io/instance: {{ .Release.Name }}

  ports:
    - name: http
      protocol: TCP
      port: {{ .Values.service.port }}
      targetPort: http{% endraw %}
```

테스트 애플리케이션에서 사용할 Service를 정의합니다. `targetPort`의 `http`는 Deployment에서 `containerPort`에 지정한 이름입니다.

## Chart 검사

Git에 반영하기 전에 Chart의 구조와 렌더링 결과를 확인합니다.

{% include code-header.html %}
```bash
helm lint applications/test-app
```

{% include code-header.html %}
```bash
helm template test-app applications/test-app \
  --namespace test-app
```

# Argo CD 애플리케이션 정의

작성한 Helm Chart를 Argo CD에 등록하려면 Application CR을 정의해야 합니다.

Application CR은 Argo CD가 추가한 `Application` 커스텀 리소스의 실제 인스턴스로, 애플리케이션을 어떻게 배포하고 관리할지 명시합니다. Argo CD의 컨트롤러는 이를 읽고 동작합니다.

## test-app

`argocd/applications/test-app.yaml`

{% include code-header.html %}
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application

metadata:
  name: test-app
  namespace: argocd

spec:
  project: default

  source:
    repoURL: https://github.com/sehako/k8s-gitops.git
    targetRevision: main
    path: applications/test-app

  destination:
    server: https://kubernetes.default.svc
    namespace: test-app

  syncPolicy:
    syncOptions:
      - CreateNamespace=true
```

각 설정은 다음을 의미합니다.

- **kind**

Argo CD를 설치하면서 등록된 커스텀 리소스는 `apiVersion`과 `kind`를 통해 사용합니다.

| kind | 역할 |
| --- | --- |
| `Application` | 하나의 Argo CD 배포 단위 정의 |
| `AppProject` | 애플리케이션의 권한 및 범위 정의 |
| `ApplicationSet` | 여러 애플리케이션을 자동 생성 |

- **metadata**

Application CR의 이름과 네임스페이스를 정의합니다. 여기서 `namespace`는 애플리케이션이 배포될 네임스페이스가 아니라 Application CR 자체가 생성될 네임스페이스입니다.

기본 설정에서 Argo CD는 자신이 설치된 네임스페이스의 Application 리소스를 관리하므로 `argocd`를 사용합니다. 별도의 설정을 통해 다른 네임스페이스의 Application도 관리할 수 있습니다.

- **spec.project**

애플리케이션이 속하는 Argo CD 프로젝트를 지정합니다. 프로젝트를 이용하면 저장소, 클러스터, 네임스페이스, 허용할 리소스 등을 제어할 수 있습니다.

- **spec.source**

배포 원본을 지정합니다. 여기서는 `main` 브랜치의 `applications/test-app` 디렉터리를 사용합니다.

해당 경로에 `Chart.yaml`이 존재하므로 Argo CD는 이를 Helm Chart로 감지하고, 매니페스트를 렌더링하여 배포 및 관리합니다.

- **spec.destination**

생성한 리소스를 배포할 클러스터와 네임스페이스를 지정합니다. `https://kubernetes.default.svc`는 Argo CD가 배포된 클러스터 자신을 의미합니다.

- **spec.syncPolicy**

Git과 클러스터의 상태를 동기화하는 정책을 정의합니다. `CreateNamespace=true`는 대상 네임스페이스가 존재하지 않으면 자동으로 생성하도록 합니다.

`automated`를 지정하지 않았으므로 `test-app`은 수동으로 Sync해야 합니다.

## root-app

`bootstrap/root-app.yaml`

{% include code-header.html %}
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application

metadata:
  name: root-app
  namespace: argocd

spec:
  project: default

  source:
    repoURL: https://github.com/sehako/k8s-gitops.git
    targetRevision: main
    path: argocd/applications

  destination:
    server: https://kubernetes.default.svc
    namespace: argocd

  syncPolicy:
    automated:
      enabled: true
      prune: true
      selfHeal: true
```

`argocd/applications` 디렉터리의 YAML을 읽어 하위 Application CR을 생성하고 관리하는 루트 애플리케이션입니다.

루트 애플리케이션은 자기 자신을 관리 대상에 포함하지 않습니다. 여기서는 Web UI로 등록하므로 `bootstrap/root-app.yaml`은 설정을 기록하고 재구축할 때 사용하기 위한 파일입니다. 이 파일을 수정해도 클러스터에는 자동으로 반영되지 않습니다.

여기서 설정한 자동 동기화는 루트 애플리케이션이 관리하는 Application CR에 적용됩니다. 하위 애플리케이션이 관리하는 리소스의 동기화는 각 애플리케이션의 `syncPolicy`를 따릅니다.

`destination.namespace`는 모든 리소스의 네임스페이스를 강제로 변경하는 설정이 아닙니다. 매니페스트에 `metadata.namespace`가 명시되어 있으면 해당 값을 사용하며, 명시되지 않은 리소스에만 `destination.namespace`가 적용됩니다.

루트 애플리케이션이 관리하는 Application CR은 `argocd`에 생성되므로 배포 대상도 `argocd`로 지정합니다.

## 루트 애플리케이션 등록

작성한 파일을 Git 저장소에 반영한 후, Web UI의 Applications 탭에서 NEW APP을 선택하여 루트 애플리케이션을 등록합니다. 입력하는 값은 `bootstrap/root-app.yaml`의 설정과 같습니다.

{% include code-header.html %}
```text
Application Name : root-app
Project          : default

Repository       : https://github.com/sehako/k8s-gitops.git
Revision         : main
Path             : argocd/applications

Destination      : https://kubernetes.default.svc
Namespace        : argocd

Sync Policy      : Automatic
ENABLE AUTO-SYNC : 선택
PRUNE RESOURCES  : 선택
SELF HEAL        : 선택
```

클러스터나 Argo CD를 다시 설치한 경우에는 private 저장소를 등록한 후, 다음 명령어로 루트 애플리케이션을 등록할 수 있습니다.

{% include code-header.html %}
```bash
kubectl apply -f bootstrap/root-app.yaml
```

## 배포 확인

루트 애플리케이션이 `test-app`의 Application CR을 생성하면, Web UI에서 `test-app`을 Sync합니다.

이후 다음 명령어로 애플리케이션의 상태와 생성된 리소스를 확인합니다.

{% include code-header.html %}
```bash
kubectl get applications -n argocd
kubectl get deployment,service,pods -n test-app
```

# Sync Policy

Sync는 Git에 정의된 Desired State를 클러스터의 Live State에 반영하는 과정으로, GitOps 기반 CD의 핵심입니다.

## Manual Sync

기본 방식입니다. Git 저장소를 변경하면 애플리케이션이 `OutOfSync` 상태가 되며, 사용자가 직접 Sync해야 변경 사항이 반영됩니다.

## Automated Sync

애플리케이션이 `OutOfSync` 상태가 되면 Argo CD가 자동으로 Sync합니다.

{% include code-header.html %}
```yaml
syncPolicy:
  automated:
    enabled: true
    prune: true
    selfHeal: true
```

| 설정 | 동작 |
| --- | --- |
| `enabled` | 자동 Sync 활성화 |
| `prune` | Git에서 제거된 리소스를 클러스터에서도 삭제 |
| `selfHeal` | Git의 변경이 없어도 Live State가 달라지면 Desired State로 복구 |

`prune`과 `selfHeal`은 Auto Sync에 종속된 설정입니다. `selfHeal`이 활성화되어 있으면 `kubectl`로 Live State를 변경해도 Git의 상태로 되돌아갑니다.

## Allow Empty

애플리케이션이 관리하는 리소스가 Git에서 전부 사라진 경우에도 모두 Prune할 수 있도록 허용합니다.

{% include code-header.html %}
```yaml
syncPolicy:
  automated:
    enabled: true
    prune: true
    allowEmpty: true
```

## Retry

Sync가 실패했을 때의 재시도 정책을 설정합니다.

{% include code-header.html %}
```yaml
syncPolicy:
  retry:
    limit: 5
    backoff:
      duration: 5s
      factor: 2
      maxDuration: 3m
```

## Sync Options

Sync를 수행할 때의 세부 동작을 조정합니다.

{% include code-header.html %}
```yaml
syncPolicy:
  syncOptions:
    # destination.namespace가 없으면 생성
    - CreateNamespace=true
    # OutOfSync 상태의 리소스만 적용
    - ApplyOutOfSyncOnly=true
    # 다른 리소스의 Sync가 끝난 뒤 Prune
    - PruneLast=true
    # 삭제 전파 방식 지정 (foreground, background, orphan)
    - PrunePropagationPolicy=foreground
```

---

지금까지 Argo CD를 설치하고, App of Apps 패턴으로 구성한 GitOps 저장소를 통해 테스트 애플리케이션을 배포하는 환경을 구성했습니다. 다음 글에서는 Cilium Gateway API를 도입하여 외부의 HTTP 요청을 클러스터의 애플리케이션으로 전달하는 구성을 다루겠습니다.

# 참고 자료

[**Argo CD - Getting Started**](https://argo-cd.readthedocs.io/en/stable/getting_started)

[**Architectural Overview**](https://argo-cd.readthedocs.io/en/stable/operator-manual/architecture)

[**Cluster Bootstrapping**](https://argo-cd.readthedocs.io/en/stable/operator-manual/cluster-bootstrapping)

[**Automated Sync Policy**](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync)

[**Sync Options**](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options)

[**Private Repositories**](https://argo-cd.readthedocs.io/en/stable/user-guide/private-repositories)

[**Helm**](https://argo-cd.readthedocs.io/en/stable/user-guide/helm)
