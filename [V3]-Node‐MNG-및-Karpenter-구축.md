## 1. Node(MNG + Karpenter 기반) 구축

### 1-1. System Managed Node Group 기반 구성

```bash
EKS Control Plane
└─ Worker Node 없음

구축 후
EKS Control Plane
└─ System Managed Node Group
   ├─ System Node 1
   └─ System Node 2
```

다음 구성 요소가 배치된다.

- Cilium Agent·Operator
- CoreDNS
- Karpenter Controller
- Argo CD
- Metrics Server
- KEDA
- Istio Control Plane 등

사용자 요청을 처리하는 `web-bff`, API, AI, Worker는 이후 Karpenter가 생성하는 `general-purpose` Node에 배치한다.

AWS EKS Managed Node Group은 EC2 생성, EKS 등록, 업데이트와 종료 시 Pod Drain 같은 Node 수명주기를 관리하며, 별도 MNG 수수료는 없고 EC2·EBS 비용만 발생한다. AWS Managed Node Group

#### 설정

| 항목 | 권장 설정 |
| --- | --- |
| Node Group 이름 | `lookddak-dev-system` |
| 공급 방식 | EKS Managed Node Group |
| 용량 유형 | On-Demand |
| Node 수 | `min=2`, `desired=2`, `max=3` |
| Subnet | V3 Node 전용 Private Subnet 2a·2c |
| 인스턴스 후보 | `m7i.large`, `m6i.large` |
| 아키텍처 | AMD64 |
| AMI | EKS Optimized AL2023 x86_64 |
| Root Volume | 암호화된 `gp3`, 초기 30GiB |
| Kubernetes Label | `lookddak.io/node-pool=system` |
| 업데이트 정책 | `maxUnavailable=1` |
| 원격 접속 | SSH Key 없음 |
| Node Auto Repair | 초기 비활성화, Cilium 정상화 후 활성화 |
| Security Group | Custom SG 없이 EKS Cluster SG 사용 |

**`Node 2대 구성`**

Node가 한 대 뿐이면 장애 대응이 되지 않으므로, 최소 2대를 유지하며 Node Subnet 두 개를 이용해 2개 AZ에 분산한다. 

System Node는 애플리케이션 트래픽에 따라 확장하지 않는다. **평균 96 RPS에서 Peak 672 RPS로 증가하는 트래픽은 Karpenter의 Application Node가 처리한다.** System MNG의 목적은 트래픽 처리보다 운영 플랫폼을 안정적으로 유지하는 것이다.

**인스턴스 유형 —** **`m7i.large`, `m6i.large` 허용**

두 인스턴스는 “최종 확정값”이 아니라 현재 System Workload에 맞춘 초기 후보이다. 아직 Argo CD, Karpenter, Istio 등의 실제 `requests`가 확정되지 않았기 때문에 적합성을 부하와 자원 측정으로 검증해야 한다.

System Node에는 성격이 다른 여러 Controller가 동시에 실행된다.

| 구성요소 | 주로 사용하는 자원 |
| --- | --- |
| Cilium | CPU·Memory·Network |
| CoreDNS | CPU·Memory |
| Karpenter | CPU·Memory |
| Argo CD | Memory·CPU |
| Metrics Server·KEDA | CPU·Memory |
| Istio Control Plane | Memory·CPU |

CPU만 많이 쓰거나 Memory만 많이 쓰는 구성이 아니므로 CPU와 Memory가 균형 잡힌 M 계열을 초기 구성으로 선택한다. 

```yaml
m7i.large / m6i.large
→ 2 vCPU, 8GiB

c7i.large
→ 2 vCPU, 4GiB
→ System Controller를 함께 실행하기에는 Memory가 작을 수 있음

r7i.large
→ 2 vCPU, 16GiB
→ 초기 System Node에는 과도할 가능성이 있음

t3.medium
→ 2 vCPU, 4GiB + CPU Credit
→ 지속 실행하는 Controller에는 성능·Memory 여유가 부족할 수 있음
```

T 계열은 일정 CPU 성능을 보장받는 구조가 아니라 기본 성능을 넘으면 CPU Credit을 소비하므로 항상 실행되는 플랫폼 구성요소에는 Credit 상태까지 관리해야 하므로 제외한다.

`m7i.large`와 `m6i.large`는 모두 2 vCPU·8GiB여서 Kubernetes 스케줄링 관점에서는 같은 크기로 볼 수 있으며 종류를 허용하면 특정 AZ에서 한 세대의 EC2 용량이 부족할 때 다른 세대를 사용할 수 있다.

정상 상황에서 System Node의 CPU·Memory 요청량을 60~70% 이하로 유지하는 것을 초기 목표로 잡아 Node 한 대가 교체되는 동안 나머지 Node에 Pod를 옮길 여유를 확보하며 여유가 충분할시 더 작은 타입을 검토한다.

- 여유가 충분하면 `m7i.large` 유지
- Memory가 부족하면 `m7i.xlarge`
- 사용량이 지나치게 낮으면 더 작은 타입 검토

**`Launch Template`**

| 설정 | 권장값 | 이유 |
| --- | --- | --- |
| IMDS | IMDSv2 필수 | IMDSv1 사용 차단 |
| Metadata Hop Limit | 2 | Cilium Agent의 EC2 Metadata 접근 고려 |
| Root Volume | 30GiB `gp3` | 시스템 이미지와 로그 공간 확보 |
| EBS 암호화 | 활성화 | Node 디스크 데이터 보호 |
| Delete on termination | 활성화 | Node 종료 후 불필요한 Volume 방지 |
| EC2 Tag | Project·Environment·NodePool | 비용과 자원 식별 |

**`Label`**

```yaml
lookddak.io/node-pool: system
```

이 Label을 기준으로 다음 Pod를 System Node에 배치한다.

**`Taint`**

최종적으로는 일반 애플리케이션이 System Node에 배치되지 못하도록 Taint를 적용해야 하지만, 지금은 Cilium이 Node에 처음 배치되는 Bootstrap 단계이므로 Cilium 또는 CoreDNS에 Toleration이 누락되어 있으면 Node 초기화 자체가 막힐 수 있어 다음 PR에서 생성한다.

#### ECR Pull 권한

```yaml
Argo CD
→ Git의 YAML을 읽음
→ Deployment를 Kubernetes에 생성

Kubernetes Scheduler
→ Pod를 실행할 System Node 선택

System Node의 kubelet·containerd
→ YAML에 적힌 이미지를 Registry에서 Pull
→ 컨테이너 실행
```

Argo CD는 이미지를 다운로드하지 않는다. “이 이미지로 Pod를 실행해야 한다”는 Deployment를 Kubernetes에 생성할 뿐이며, 실제 이미지는 Pod가 배치된 Node의 `kubelet`과 `containerd`가 다운로드한다. 따라서 **System Node가 ECR 인증과 이미지 Layer 다운로드를 할 수 있어야 한다.**

- 이미지 조회: 가능
- 이미지 Pull: 가능
- 이미지 Push: 불가능
- 이미지 삭제: 불가능

## 2. System Node 네트워크·DNS 활성화

```yaml
System Node — ap-northeast-2a
└─ CoreDNS 100.65.51.1

System Node — ap-northeast-2c
└─ CoreDNS 100.65.108.37
```

**Cilium**

| 구성요소 | 기대 상태 | 실제 상태 |
| --- | --- | --- |
| Cilium Agent DaemonSet | Node마다 1개 | `2/2 Ready` |
| Cilium Envoy DaemonSet | Node마다 1개 | `2/2 Ready` |
| Cilium Operator | Replica 2개 | `2/2 Ready` |
| Cilium Agent 재시작 | 0회 | 모두 0회 |
| Cilium Operator 재시작 | 0회 | 모두 0회 |
| CiliumNode 등록 | Node 2개 | 2개 정상 등록 |

**CoreDNS**

| 항목 | 실제 상태 | 판정 |
| --- | --- | --- |
| EKS Add-on | `coredns` | 정상 |
| Add-on 상태 | `ACTIVE` | 정상 |
| Health Issue | 없음 | 정상 |
| 버전 | `v1.14.7-eksbuild.22` | 계획과 일치 |
| Deployment | `2/2 Available` | 정상 |
| CoreDNS Pod | 2개 모두 `Running` | 정상 |
| 재시작 | 모두 0회 | 정상 |
| Node 배치 | System Node에만 배치 | 정상 |
| AZ 분산 | `2a`, `2c`에 각각 1개 | 정상 |
| DNS Service | `172.20.0.10` | 정상 |
| DNS Endpoint | CoreDNS Pod IP 2개 | 정상 |
| 실제 DNS 조회 | `NOERROR` | 정상 |

### 2-1. CoreDNS 세팅

CoreDNS는 Kubernetes 내부 DNS 서버이다. Pod가 다른 Service를 IP 주소 대신 이름으로 호출할 수 있게 한다.

직접 Manifest를 설치하지 않고 AWS EKS Managed Add-on으로 구성한다. CoreDNS는 애플리케이션이 아니라 **EKS Cluster의 필수 기반 기능**이다. EKS Managed Add-on으로 구성하면 **AWS가 EKS 버전과 호환되는 CoreDNS 배포 구성을 관리**한다.

| 설정 | 값 |
| --- | --- |
| Add-on | `coredns` |
| 버전 | `v1.14.7-eksbuild.22` |
| Replica | 2개 |
| 배치 Node | `lookddak.io/node-pool=system` |
| 생성 순서 | System Node Group 생성 후 |
| 설정 충돌 처리 | Terraform 선언으로 덮어쓰기 |
- replica 2 — 한 Pod가 종료되더라도 나머지 Pod가 DNS 요청을 처리할 수 있도록 2개를 실행한다. 실제로 두 CoreDNS Pod는 서로 다른 Node와 AZ에 분산됐다.

최종 요청 흐름

```yaml
애플리케이션 Pod
→ kube-dns Service: 172.20.0.10
→ CoreDNS Pod 2개 중 하나
→ Kubernetes Service 이름 조회
→ 대상 Service ClusterIP 반환
```

## 3. Karpenter Controller IAM & Node IAM

### 3-1. Karpenter Controller

Karpenter Controller는 Kubernetes 안에서 실행되는 Pod이다.

```yaml
Karpenter Controller Pod
→ Pending Pod 발견
→ 필요한 EC2 유형 선택
→ AWS EC2 생성
→ 필요 없어진 EC2 종료
```

하지만 기본 Pod에는 EC2를 생성하거나 종료할 AWS 권한이 없다. 따라서 Karpenter ServiceAccount와 전용 IAM Role을 IRSA로 연결한다.

```yaml
Karpenter ServiceAccount
→ IRSA
→ Karpenter Controller IAM Role
→ EC2·Pricing·SSM·EKS API 사용
```

다음 권한을 부여한다.

- EC2 인스턴스와 네트워크 정보 조회
- 적절한 EC2 인스턴스 생성
- Karpenter가 생성한 EC2 종료
- AMI 정보 조회
- Instance Profile을 EC2에 전달
- EKS Cluster Endpoint 조회
- Spot 가격과 인스턴스 유형 조회

### 3-2. Karpenter Node IAM

Karpenter Controller가 EC2를 생성하고, 그 EC2가 EKS Worker Node가 되도록 권한을 부여한다.

```yaml
Karpenter가 만든 EC2
→ Karpenter Node IAM Role 사용
→ EKS Cluster 인증
→ Worker Node로 등록
→ Pod 실행
```

- Karpenter Node IAM Role
- EC2가 Role을 사용하기 위한 Instance Profile
- 해당 Role이 EKS Cluster에 접속할 수 있도록 Access Entry
- ECR에서 컨테이너 이미지를 Pull할 권한
- EKS Worker Node 기본 권한

## 4. GitOps repo ArgoCD 기반 CD pipeline 구축

```yaml
1. GitOps 저장소에 Argo CD Helm values 작성
2. AppProject·Root Application 작성
3. GitOps CI로 lint·template 검증
4. main Merge

5. Bastion을 통해 Argo CD 최초 설치
6. Private GitOps 저장소 인증 연결
7. Root Application 최초 등록

8. Argo CD가 Karpenter를 자동 배포
9. 이후 모든 변경은 GitOps PR로만 수행
```

### 4-1. GitOps 저장소에 **Argo CD 설정 작성**

| 파일 | 역할 |
| --- | --- |
| Chart.yaml | 공식 Argo CD Chart `10.11.6` 사용 선언 |
| Chart.lock | 검증한 Chart 버전과 Digest 고정 |
| values.yaml | LookDDak dev용 Argo CD 실행 설정 |
| `templates/.gitkeep` | 의존성 전용 Wrapper Chart의 템플릿 디렉터리 유지 |
- 모든 Argo CD Pod를 `lookddak.io/node-pool=system`에 고정
- Dev 환경이므로 각 구성요소를 단일 Replica로 구성
- Argo CD Server는 `ClusterIP`
- 외부 기준 URL: `https://argocd-dev.lookddak.com`
    - Dex(구글, github 로그인) 비활성화
    - Notifications Controller 비활성화

- Redis Standalone 사용 — Argo CD는 Git 저장소 조회 결과, Application 상태 등을 빠르게 처리하기 위해 Redis를 캐시로 사용
    
    
- ApplicationSet Controller 활성화
- Argo CD CRD 설치 및 유지(K8s에 새로운 리소스 종류 등록)

### 4-2. Argo CD 최초 부트스트랩

#### 목적

GitOps 저장소의 선언을 EKS에 반영할 Argo CD를 최초 1회 수동으로 설치한다. 이후 애플리케이션과 플랫폼 구성은 `kubectl`로 직접 수정하지 않고 Argo CD가 GitOps 저장소를 기준으로 동기화한다.

#### 적용 내용

- SSM 터널을 통해 Private EKS API에 접근
- 임시 kubeconfig를 생성하여 `lookddak-dev` Cluster 연결
- System Node 2대와 Cilium·CoreDNS 정상 상태 확인
- GitOps 저장소의 Argo CD Helm Chart 의존성 다운로드
- `helm lint`와 `helm template`로 Chart 사전 검증
- `argocd` Namespace에 Argo CD 최초 설치
- Argo CD CRD와 핵심 Controller 생성
- Argo CD Server를 `ClusterIP`로 유지
- Dex와 Notifications Controller는 현재 단계에서 제외
- ApplicationSet Controller는 활성화
- Port Forward를 통해 Argo CD UI 접속 및 초기 로그인 확인

#### 설치 결과

```
Helm Release: argocd
Namespace: argocd
Status: deployed
Revision: 1
Chart: lookddak-argocd-0.1.0
```

다음 컴포넌트가 모두 정상 실행됐다.

- Argo CD Application Controller
- ApplicationSet Controller
- Repo Server
- Argo CD Server
- Redis

Argo CD Service는 외부에 직접 노출하지 않았으며 현재는 Port Forward로만 접근한다. 외부 도메인과 Gateway API 연결은 네트워크 구성 단계에서 별도로 적용한다.

#### 결론

Argo CD의 최초 설치와 UI 로그인이 완료됐다. 다음 단계에서는 Private GitOps 저장소 인증을 연결하고 Root Application을 등록하여 `main` 브랜치의 선언 상태가 EKS에 자동 동기화되도록 구성한다.

### 4-3. Repo 인증 및 Root application 연결 및 자동 sync 설정

| 구성요소 | 역할 |
| --- | --- |
| Public GitOps Repository | EKS의 최종 Desired State 저장 |
| Root Application | GitOps 관리 구조 전체를 시작하는 최초 진입점 |
| AppProject | 허용할 Git 저장소와 배포 가능한 Namespace 범위 제한 |
| Domain ApplicationSet | 5개 도메인 설정을 읽어 Domain Application 자동 생성 |
| Workload ApplicationSet | 10개 워크로드 설정을 읽어 Workload Application 자동 생성 |
| Child Application | Helm Chart와 환경별 values를 조합해 실제 리소스 관리 |

#### i. Public Repository 연결

GitOps 저장소는 Public Repository이므로 GitHub Token이나 SSH Key를 Argo CD에 별도로 등록하지 않는다. EKS 내부의 `argocd-repo-server`가 다음 저장소를 HTTPS로 직접 조회한다.

```
Repository
→ https://github.com/100-hours-a-week/KTB4-15th-GITOPS.git

Branch
→ main
```

`argocd-repo-server`에서 `git ls-remote`를 실행하여 GitHub DNS, HTTPS 통신 및 Repository 읽기가 정상적으로 동작하는 것을 확인했다.

#### ii. Root Application 최초 등록

Argo CD 설치 후 최초 한 번만 다음 Root Application을 수동 등록했다.

```
lookddak-dev-root
```

Root Application은 다음 경로를 감시한다.

```
argocd/projects
└─ lookddak-dev AppProject

argocd/dev
├─ Namespace 5개
├─ Domain ApplicationSet
└─ Workload ApplicationSet
```

최초 Root Application 등록 이후에는 위 리소스를 `kubectl apply`로 직접 변경하지 않는다. 모든 변경은 GitOps 저장소 PR을 통해 수행한다.

#### iii. 자동 동기화 흐름

```yaml
GitOps 작업 브랜치
        ↓
main 대상 PR 생성
        ↓
GitOps CI 검증
        ↓
main Merge
        ↓
Argo CD가 main 변경 감지
        ↓
Root Application 동기화
        ↓
AppProject·Namespace·ApplicationSet 갱신
        ↓
Child Application이 Chart와 values 비교
        ↓
자동 동기화가 허용된 리소스만 EKS에 반영
```

#### iv. Auto Sync 범위

| 대상 | Auto Sync | 설정 이유 |
| --- | --- | --- |
| Root Application | 활성화 | GitOps 관리 구조를 `main`과 일치시킴 |
| Domain Application | 활성화 | Namespace의 공통 정책을 자동 반영 |
| Workload Application | 비활성화 | 이미지·리소스·Probe 등 실배포 설정이 아직 미완성 |
| Namespace | Root가 관리 | 5개 도메인 Namespace 자동 생성 |
| Namespace 삭제 | 보호 | `Prune=false`로 실수에 의한 자동 삭제 방지 |

### 4-5. ArgoCD Application

| 구분 | 개수 | 역할 | 확인 요소 |
| --- | --- | --- | --- |
| `lookddak-dev-root` | 1 | AppProject·ApplicationSet·Karpenter Application·Namespace 등 GitOps 관리 구조를 등록 | 하위 Application과 ApplicationSet이 생성됐는지 |
| `dev-*-domain` | 5 | 각 도메인의 ResourceQuota·LimitRange·NetworkPolicy 등 공통 정책 관리 | 현재 활성화된 정책 리소스 |
| `lookddak-dev-karpenter-crd` | 1 | Kubernetes가 `NodePool`, `EC2NodeClass`, `NodeClaim`이라는 리소스 종류를 이해하도록 등록 | CRD가 정상 반영됐는지 |
| `lookddak-dev-karpenter-controller` | 1 | Pending Pod를 보고 EC2 생성·제거를 판단하는 Karpenter 프로그램 배포 | Deployment와 Controller Pod 상태 |
| `dev-web-bff` 등 워크로드 | 10 | 각 워크로드의 Deployment·Service 등을 관리 | 아직 미완성 설정으로 배포 준비 중 |

## 5. Karpenter Controller 배포

```yaml
Managed Node Group
├─ CoreDNS
├─ Argo CD
└─ Karpenter Controller
         │
         │ Pending Pod 감시
         ▼
EC2NodeClass + NodePool
         │
         │ AWS EC2 생성
         ▼
General-purpose Node
└─ Application Pod 실행
```

| 항목 | 정하는 내용 | 현재 설계 기준 |
| --- | --- | --- |
| Chart 버전 | 어떤 Karpenter 버전을 설치할지 | EKS 1.36 및 Terraform IAM 정책과 맞는 버전 고정 |
| Namespace | Controller 실행 위치 | `kube-system` |
| ServiceAccount | Controller의 Kubernetes 신원 | `karpenter` |
| IRSA | Controller가 사용할 AWS IAM Role | Terraform에서 생성한 Controller Role |
| Cluster | 관리 대상 EKS | `lookddak-dev` |
| 배치 위치 | Controller가 실행될 Node | `lookddak.io/node-pool=system` |
| Replica | Controller 가용성 | System Node 2대에 분산 |
| Resource | Controller CPU·메모리 | Helm 기본값 검토 후 명시 |
| Auto Sync | Git 변경 자동 반영 여부 | 활성화 |
| Prune·Self Heal | 삭제·수동 변경 복구 여부 | 활성화 |

```yaml
karpenter-crd 1.15.1
        ↓
karpenter controller 1.15.1
- kube-system
- ServiceAccount: karpenter
- IRSA Controller Role
- replica: 2
- System Node 고정
- Node·AZ 분산
- PDB 적용
- Auto Sync / Prune / Self Heal
        ↓
EC2NodeClass + NodePool
```

## 6. NodePool 구성

### 6-1. EC2NodeClass — EC2를 어떻게 만들지

| 항목 | 결정 | 근거 |
| --- | --- | --- |
| AMI 계열 | EKS 최적화 AL2023 | EKS 1.36에서 사용할 수 있고, AL2는 더 이상 신규 EKS 버전에 맞춰 제공되지 않음 |
| Node 권한 | Terraform에서 생성한 Karpenter Node Instance Profile | Node가 EKS에 등록되고 ECR 등 AWS 기능을 사용할 권한 |
| Subnet | 기존 Private Node Subnet | Application Node를 인터넷에 직접 노출하지 않음 |
| Security Group | Terraform에서 생성한 Worker Node SG | Control Plane·Node·Pod 간 필요한 통신 허용 |
| Root Volume | 암호화된 `gp3` 30Gi | 설계 비용 산정값과 일치하며 이미지·컨테이너 로그 공간을 기본 20Gi보다 여유 있게 확보 |
| 사용자 정의 UserData | 사용하지 않음 | 현재 Custom AMI나 OS 초기화 작업이 필요하지 않음 |

### 6-2. NodePool — 어떤 EC2까지 허용할지

| 항목 | 결정 | LookDDak 기준 근거 |
| --- | --- | --- |
| 이름 | `general-purpose` | 애플리케이션용 NodePool을 하나로 시작 |
| 운영 방식 | 동적 NodePool | 고정 Node 수 없이 Pending Pod가 생길 때 생성 |
| Node 라벨 | `lookddak.io/node-pool=general-purpose` | 애플리케이션과 플랫폼 Pod의 배치 위치 구분 |
| 운영체제 | Linux | 현재 FE·BE·AI 이미지가 Linux 컨테이너 |
| 아키텍처 | AMD64 | 현재 이미지의 ARM64 호환 여부를 검증하지 않았음 |
| 용량 유형 | On-Demand | API·SSE·AI 워크로드를 하나의 Pool에서 운영하므로 Spot 회수 위험을 우선 배제 |
| 인스턴스 계열 | C·M·R | CPU 중심 Next.js·이미지 처리, 범용 Spring API, 메모리 사용 JVM·AI 워크로드를 하나의 Pool에서 수용 |
| 세대 | 5세대 이상 | 오래된 인스턴스를 제외하면서 후보군은 넓게 유지 |
| Node 최소 수 | 0개 | Application Pod가 없으면 Node도 회수하는 구조 |
| AZ | Private Subnet이 있는 2개 이상 AZ | Pod의 AZ 분산 정책을 만족하기 위해 필요 |
| 고정 Taint | 적용하지 않음 | 모든 일반 애플리케이션이 공유하는 Pool이므로 별도 Toleration을 요구할 필요가 없음 |
- 인스턴스 크기는 2·4·8 vCPU로 제한
- Cilium 초기화용 Startup Taint 적용 — 새 Node가 EKS에 등록되더라도 Cilium이 네트워크를 준비하기 전에는 일반 Pod를 실행하지 않도록 함
- Pod가 없는 빈 Node만 제거하는 방식

#### 인스턴스 계열

| 계열 | 특징 | 같은 4 vCPU 예시 | 우리 서비스에서의 활용 가능성 |
| --- | --- | --- | --- |
| **C — Compute Optimized** | CPU 대비 메모리가 적음 | `c7i.xlarge`: 4 vCPU·8GiB | Next.js SSR·이미지 처리처럼 CPU 사용이 많은 조합 |
| **M — General Purpose** | CPU·메모리가 균형 잡힘 | `m7i.xlarge`: 4 vCPU·16GiB | Spring API·Worker 등 여러 Pod를 섞어 배치 |
| **R — Memory Optimized** | CPU 대비 메모리가 많음 | `r7i.xlarge`: 4 vCPU·32GiB | JVM·Python Pod가 모여 CPU보다 메모리가 먼저 부족한 경우 |
| **T — Burstable** | 평소 CPU 사용이 낮고 잠깐 증가하는 환경에 적합 | CPU Credit으로 일시적인 고성능 제공 | 사용량이 낮은 Dev 환경에서는 검토 가능 |

*T 제외 이유

Dev 클러스터는 **672·874 RPS 부하 테스트로 Pod 처리량과 확장 성능을 측정하는 용도**도 있다. T를 사용하면 같은 애플리케이션도 Credit 잔액에 따라 성능이나 비용이 달라져 결과를 해석하기 어려워 질 수 있다. 

### 동작 흐름

```yaml
HPA·KEDA가 Pod 증가
→ 기존 Node에 공간 부족
→ Pod가 Pending
→ Karpenter가 NodePool 조건 확인
→ EC2NodeClass 설정으로 EC2 생성
→ Cilium Agent 준비
→ Node Ready
→ Pending Pod 배치
```

## 7. System Node 격리 정책 적용

핵심 구성요소용 Node에 일반 애플리케이션 Pod가 새로 들어오지 못하도록 제한한다.

System Node에 `CriticalAddonsOnly=true:NoSchedule` Taint를 설정하면, 이 Taint를 허용하는 Toleration이 없는 Pod는 해당 Node에 새로 배치되지 않는다. 애플리케이션이 Karpenter·CoreDNS·Argo CD의 CPU와 메모리를 사용하는 것을 제한하기 위한 배치 정책이다. 방화벽이나 Pod 통신 정책은 아니다.

| 설정 | 적용 대상 | 역할 |
| --- | --- | --- |
| Taint | System Node | Toleration 없는 Pod의 신규 배치를 제한 |
| Toleration | 핵심 구성요소 Pod | System Node의 Taint를 허용 |
| nodeSelector 또는 필수 Node Affinity | 핵심 구성요소 Pod | System Node에 배치 위치를 고정 |

`NoSchedule`은 기존 Pod를 퇴거시키지 않는다. 다만 Toleration 없는 Pod가 재시작되면 System Node에 다시 배치되지 못하므로, 필요한 구성요소를 먼저 준비하고 Taint를 나중에 적용한다.

| 추천 순서 | 남은 작업 | 쉽게 설명하면 | 지금 할 수 있는 범위 |
| --- | --- | --- | --- |
| 1 | **Metrics Server 구축** | Node·Pod가 CPU와 메모리를 얼마나 사용하는지 Kubernetes에 알려주는 도구 | 설치하고 `kubectl top nodes/pods`로 사용량 확인 |
| 2 | **모니터링 연결** | 장애가 나거나 자원이 부족할 때 원인을 볼 수 있게 만드는 작업 | Alloy·kube-state-metrics를 설치하고 기존 모니터링 EC2로 플랫폼 지표·로그·Event 전달 |
| 3 | **Secret 전달 기반 구축** | 비밀번호·API Key를 Git에 넣지 않고 Pod에 전달하는 통로 구축 | Secrets Store CSI Driver·AWS Provider 설치. 실제 앱 Secret 연결은 워크로드 배포 때 진행 |
| 4 | **사용자 접근 권한 정리** | 개발자가 상태와 로그는 확인하되, 운영 설정을 직접 바꾸지 못하도록 제한 | EKS Access Entry·RBAC와 Argo CD 사용자 권한 구성 |
| 5 | **배포 자동화 마무리** | 앱 이미지를 빌드하면 GitOps 저장소까지 자동으로 연결하는 작업 | 이미지 Digest 갱신 PR·prod 승격 Workflow 작성, Argo CD 장애 알림 구성 |
| 6 | **KEDA·운영 검증 준비** | 자동 확장과 비용 절감 기능을 준비하고, 실제로 동작하는지 확인 | KEDA 설치와 Karpenter 검증 절차 준비. 실제 확장 기준·시간표는 적용 전에 별도 확인 |

## 1. Metrics Server 구축
```yaml
System Managed Node Group
├─ System Node A
│  └─ Metrics Server Pod 1
└─ System Node B
   └─ Metrics Server Pod 2

Karpenter Application Nodes
├─ 일반 애플리케이션 Pod
└─ kubelet ← Metrics Server가 사용량 조회

```

Karpenter Application Node는 애플리케이션 pod가 없어지는 상황에 의해 회수당할 수 있기 때문에 항상 유지되는 System Node에 배치한다.

설치는 Helm Chart 기반으로 ArgoCD로 설치한다.
```yaml
platform/dev/metrics-server/
├─ Chart.yaml
├─ Chart.lock
├─ values.yaml
├─ README.md
└─ templates/
   └─ .gitkeep

argocd/dev/
└─ metrics-server-application.yaml

```

- NS — Metrics Server는 애플리케이션이 아니라 클러스터 공통 구성요소이므로 `kube-system`에 배치
- replica 2 — System Node에 분산 배치(가용성), 같은 Node에 몰리지 않도록 Pod Anti-Affinity를 설정
- System Node 고정, ARM 기반
- PDB — 최소 한 개는 유지하도록 설정
- 네트워크 경로 확인 필요
