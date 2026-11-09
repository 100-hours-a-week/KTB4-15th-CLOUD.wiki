# EKS 기반 V3 플랫폼 구축 및 운영 체계 정비

| 순서 | 큰 작업 | 쉽게 설명하면 | 완료 기준 |
| --- | --- | --- | --- |
| 1 | Metrics Server 구축 | Kubernetes에 현재 CPU·메모리 사용량을 알려주는 계기판 | `kubectl top nodes/pods` 정상, CPU·메모리 HPA가 지표 조회 가능 |
| 2 | 모니터링 연결 | 과거 기록과 장애 원인을 남기는 블랙박스 | Node·Pod·Karpenter·Argo CD 지표, 로그, Event가 기존 모니터링 EC2에서 조회됨 |
| 3 | Secret·워크로드 IAM 기반 | 비밀번호와 API Key를 Git 밖에서 Pod로 안전하게 전달 | CSI Driver·ASCP 설치, IRSA 테스트 Pod로 파일 마운트 확인, Parameter Store 전환 범위 정리 |
| 4 | 사용자 권한·플랫폼 안전장치 | 사람과 잘못된 배포가 클러스터를 함부로 바꾸지 못하게 제한 | 개발자 조회·로그 권한, Argo CD 권한, Admission Policy, 핵심 배포 정책 적용 |
| 5 | 배포 자동화 마무리 | 앱 이미지를 만들면 GitOps 변경 PR까지 자동 생성 | Digest 갱신 PR, dev 검증 후 prod 승격, Argo CD 장애 알림 |
| 6 | 확장·Node·장애 검증 | Pod와 Node가 실제로 늘고 줄며 장애에도 버티는지 시험 | KEDA 설치, Karpenter 생성·회수, System Node 격리, CoreDNS 분산 및 장애 시나리오 검증 |
| 7 | Dev 워크로드 연결 | 준비한 플랫폼 위에 실제 FE·BE·AI를 올리는 단계 | 10개 워크로드 설정·Secret·권한·Probe·HPA 완성 및 Auto Sync 활성화 |
| 8 | Prod 구축·승격 검증 | Dev에서 검증한 구조를 운영 환경에 재현 | prod EKS/GitOps 구성, 동일 Digest 승격 및 복구 절차 검증 |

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

Karpenter Application Node는 애플리케이션 Pod가 없어지면 회수될 수 있으므로, Metrics Server를 항상 유지되는 System Node에 배치하도록 했다.

Helm Chart를 기반으로 Argo CD를 통해 설치하도록 했다.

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

- NS — Metrics Server는 애플리케이션이 아니라 클러스터 공통 구성요소이므로 `kube-system`에 배치하도록 했다.
- replica 2 — 가용성을 위해 System Node에 분산 배치하고, 같은 Node에 몰리지 않도록 Pod Anti-Affinity를 설정하도록 했다.
- System Node에 고정하고 ARM 기반으로 구성하도록 했다.
- PDB — 최소 한 개를 유지하도록 설정했다.
- 네트워크 경로를 확인해야 할 항목으로 정리했다.

## 2. Secret 관련 설정

**AWS에 보관된 Secret을 필요한 Kubernetes Pod에만 안전하게 전달하는 구조**를 구축 목표로 설정했다.

### 2-1. Secret 분류 및 목표 설계

- Secrets Manager로 이전할 대상을 정리했다.
- Secret 이름과 서비스별 묶음 단위를 설계 항목으로 정리했다.
- 워크로드별 IAM 권한을 설계 항목으로 정리했다.
- Pod 내부 마운트 경로를 설계 항목으로 정리했다.
- 갱신된 Secret을 앱이 다시 읽는 방법을 설계 항목으로 정리했다.

### 2-2. 클러스터 공통 기반 구축

Pod에 Secret을 전달하는 방식을 비교했다.

| 방식 | Secret이 Pod에 도착하는 형태 | Git에 원문 | Kubernetes etcd 저장 | 앱 변경 |
| --- | --- | --- | --- | --- |
| **ASCP + CSI Driver** | 읽기 전용 임시 파일 | 없음 | 없음 | 파일 읽기 필요 |
| **애플리케이션이 AWS SDK로 직접 조회** | 프로세스 메모리 | 없음 | 없음 | 큼 |
| **External Secrets Operator** | Kubernetes Secret | 없음 | **있음** | 거의 없음 |
| **HashiCorp Vault Agent** | 메모리 볼륨 파일 | 없음 | 없음 | 적음 |

#### i. ASCP + Secrets Store CSI Driver

*ASCP — **Amazon EKS 환경에서 AWS Secrets Manager**에 저장된 시크릿이나 **SSM Parameter Store**의 파라미터를 쿠버네티스 파드(Pod) 내부에 파일 형태로 안전하게 탑재(Mount)할 수 있게 해주는 CSI(Container Storage Interface) 드라이버 공급자로 정리했다.

*CSI Driver — 외부 엔터프라이즈 비밀 관리 시스템(Secret Store)에 저장된 비밀(Secrets), 키, 인증서 등을 Kubernetes Pod 내부의 파일 시스템으로 안전하게 마운트해 주는 오픈소스 CSI(Container Storage Interface) 플러그인으로 정리했다.

```yaml
Secrets Manager
    │ IRSA 인증
    ▼
ASCP
    │
    ▼
CSI Driver
    │
    ▼
Pod의 읽기 전용 임시 파일
```

Git에는 다음 정보만 저장하도록 했다.

```yaml
objectName: lookddak/dev/identity-api
mountPath: /mnt/secrets-store
serviceAccountName: identity-api
```

장점

- Secret 원문이 Git에 남지 않는다는 장점을 확인했다.
- Kubernetes Secret을 만들지 않으면 etcd에도 값이 남지 않는다는 장점을 확인했다.
- 애플리케이션마다 AWS SDK 코드를 작성하지 않아도 된다는 장점을 확인했다.
- IRSA를 이용해 Pod별 최소 권한을 적용할 수 있다고 판단했다.
- Spring, FastAPI 등 언어와 프레임워크에 상관없이 같은 방식을 사용할 수 있다고 판단했다.
- Secrets Manager와 Parameter Store를 모두 지원하므로 점진적으로 이전할 수 있다고 판단했다.
- Pod가 시작될 때 Secret 조회에 실패하면 애플리케이션 컨테이너도 시작하지 않으므로, 잘못된 설정으로 서비스가 기동되는 것을 막을 수 있다고 판단했다.

단점

- 애플리케이션이 환경변수 대신 파일을 읽도록 조정해야 한다고 정리했다.
- CSI Driver와 ASCP를 클러스터에서 운영해야 한다고 정리했다.
- 회전 후 파일이 갱신되면 Pod를 재시작해야 한다고 정리했다.
- 노드가 완전히 장악되거나 권한이 과도한 privileged Pod가 있으면 마운트된 값이 노출될 수 있으므로, 노드·Pod 보안도 필요하다고 정리했다.

 AWS EKS의 ASCP 사용 안내

#### ii. 애플리케이션이 AWS SDK로 직접 조회

CSI Driver를 거치지 않고 Spring이나 FastAPI가 직접 Secrets Manager API를 호출하는 방식으로 정리했다.

```yaml
Spring / FastAPI
    │ AWS SDK + IRSA
    ▼
Secrets Manager
    │
    ▼
애플리케이션 메모리
```

이 방식은 Secret이 파일이나 Kubernetes etcd에 저장되지 않고 앱 메모리에만 머무를 수 있으므로, **데이터가 복제되는 장소만 보면 가장 적다고 판단했다.**

다만, 다음 책임이 애플리케이션 코드로 전환된다고 정리했다.

- AWS 인증과 SDK 설정
- Secret 조회 실패 처리
- 재시도와 타임아웃
- 캐싱
- 새로운 값으로 DB 연결 등을 다시 만드는 처리
- Spring, FastAPI 등 언어별 구현과 테스트

보안성이 낮은 방식은 아니지만, 현재 각 서비스별 언어 및 환경이 존재하며 클러스터 공통 기반을 만드는 단계에서는 각 앱에 동일한 보안 로직을 구현하는 것이 더 낫다고 판단했다.

#### iii. External Secrets Operator

Operator가 Secrets Manager에서 값을 조회해 일반 Kubernetes Secret을 만들어 주는 방식으로 정리했다.

```
Secrets Manager
    │
    ▼
External Secrets Operator
    │
    ▼
Kubernetes Secret
    │
    ├─ 환경변수
    └─ 볼륨 파일
```

Git에는 Secret 값이 아닌 `ExternalSecret` 리소스만 올라가며, 기존 애플리케이션이 환경변수를 사용한다면 변경이 거의 필요 없다는 장점을 확인했다.

다만, 실제 Secret 값은 Kubernetes Secret으로 복제되어 etcd에 저장된다고 정리했다. EKS 1.28 이상에서는 Kubernetes API 데이터가 기본 envelope encryption되지만, 다음 접근면은 여전히 존재한다고 정리했다.

- Kubernetes API에서 Secret을 읽을 수 있는 사용자
- 해당 namespace에 Pod를 생성할 수 있는 사용자
- 해당 노드의 kubelet
- 과도한 RBAC 권한을 가진 운영 도구

현실적인 후보지만, “값을 다른 곳에 그대로 남기지 않기”라는 기준에는 CSI 방식이 더 잘 맞는다고 판단했다.

#### iv. Vault Agent

Vault Agent가 Pod에 sidecar로 들어가 Secret을 메모리 볼륨에 렌더링하는 방식으로 정리했다.

```
Vault Cluster
    │
    ▼
Pod 내부 Vault Agent sidecar
    │
    ▼
공유 메모리 볼륨
```

장점

- 동적 DB 계정처럼 짧은 수명의 Secret 발급에 강점이 있다고 판단했다.
- Secret 템플릿 변환 기능을 장점으로 정리했다.
- 자동 갱신 관리를 장점으로 정리했다.
- AWS 외 멀티클라우드 Secret을 통합하기 좋다고 판단했다.

단점

- Vault 서버 자체의 고가용성, 백업, 복구, 업그레이드, unseal, 인증 정책을 운영해야 한다고 정리했다.
- 모든 애플리케이션 Pod에 sidecar가 추가될 수 있다고 정리했다.

현재 서비스에서는 **운영 복잡도 대비 얻는 이점이 작다고 판단했다.**

따라서 **Secrets Manager + IRSA + ASCP + CSI 파일 마운트 방식**을 선택했다.

```yaml
Secrets Manager만 Secret의 영구 원본
        │
        │ 워크로드별 IRSA 최소 권한
        ▼
ASCP + CSI Driver
        │
        │ Kubernetes Secret 동기화 금지
        ▼
Pod의 읽기 전용 파일
        │
        ▼
애플리케이션이 파일을 직접 읽음
```

선정 근거를 다음과 같이 정리했다.

1. **Git에 Secret을 저장하지 않으며, K8s etcd에도 secret을 저장하지 않도록 했다.**
    
    ```yaml
    금지: Secrets Manager → Kubernetes Secret → Pod
    채택: Secrets Manager → 임시 CSI Volume → Pod
    ```
    
    `kubectl get secret`으로 애플리케이션 Secret을 조회할 수 없는 구조로 설계했다. GitOps 저장소에도 시크릿 이름이나 파일 이름, 마운트 경로와 같은 metadata만 존재하도록 했다.
    

1. 애플리케이션별 AWS 연동 코드가 필요하지 않도록 했다.
    
    직접 SDK 방식과 달리 Spring, FastAPI 모두 동일한 파일 인터페이스를 사용해 파일 읽기만 구현하면 된다고 정리했다.
    
    *현재 V2에서는 다음과 같은 방식으로 시크릿을 조회하는 것으로 정리했다.
    
    ```yaml
    Parameter Store
        │
        │ ECS Agent가 조회
        ▼
    ECS Task의 환경변수
        │
        ▼
    BE(Spring) / AI(FastAPI)가 환경변수로 읽음
    ```
    
    이를 CSI를 활용하는 방식으로 변경하려면 아래와 같은 변경이 필요하다고 정리했다.
    
    BE
    
    ```yaml
    CSI 파일
    → Spring configtree
    → 기존 ConfigurationProperties
    ```
    
    - Java 변경은 거의 없으며, yaml 한 곳을 변경하는 것으로 정리했다.
    - 환경변수로 Secret을 올리지 않도록 했다.
    - 회전 시 Pod를 재시작하도록 했다.
    
    AI
    
    ```yaml
    CSI 파일
    → 공통 read_secret()
    → DB·LLM·Runware 설정
    ```
    
    - 소수의 설정 관련 파일을 변경하는 것으로 정리했다.
    - 외부 API SDK에 Secret을 명시적으로 전달하도록 했다.
    - 회전 시 Pod를 재시작하도록 했다.
    
    FE
    
    ```yaml
    Secrets Manager
    → GitHub Actions
    → BuildKit Secret
    ```
    
    - CSI를 사용하지 않도록 했다.
    - 앱 코드 변경은 없는 것으로 정리했다.
    - 빌드 워크플로만 Parameter Store에서 Secrets Manager로 전환하도록 했다.
    
    CSI+ASCP 적용을 위해 애플리케이션 전체를 변경할 필요는 없다고 판단했다.
    
    - **BE: 매우 작은 변경으로 판단했다.**
    - **AI: 중간보다 작은 설정 계층 변경으로 판단했다.**
    - **FE: 런타임 변경이 없는 것으로 판단했다.**

## 3. 워크로드 설정

GitOps Chart는 `LOOKDDAK_RUNTIME_ROLE` 환경변수를 다음과 같이 주입하도록 구성했다.

```
BE Image
├─ identity-api
├─ chat-api
├─ commerce-api
├─ fitting-api
└─ fitting-worker

AI Image
├─ chat-ai
├─ vton-orchestrator
└─ body-image-validator
```

### 3-1. Image Digest

| 이미지 그룹 | ECR Repository | Digest | ECR Tag | Push 시각 | 아키텍처 |
| --- | --- | --- | --- | --- | --- |
| FE | `686496667254.dkr.ecr.ap-northeast-2.amazonaws.com/lookddak-dev-nextjs` | `sha256:f7e76d22444fdec1706556c2417a9811d47f712690a6a0c7616abb140e440367` | `ebea5ac` | 2026-11-04 15:11 KST | `linux/arm64` |
| BE | `686496667254.dkr.ecr.ap-northeast-2.amazonaws.com/lookddak-dev-spring` | `sha256:81685b22a82074ebce86269edda78aead1b8717fc494dfa2c37ecd10e445005e` | `0cd4d6f` | 2026-11-03 22:24 KST | `linux/arm64` |
| AI | `686496667254.dkr.ecr.ap-northeast-2.amazonaws.com/lookddak-dev-fastapi` | `sha256:cb75f88dfc924a01abe5fdeaa0e79763490689d37d37e15c857dc0edb1a3b98f` | `e45a80b` | 2026-11-04 13:35 KST | `linux/arm64` |
| Crawler | `686496667254.dkr.ecr.ap-northeast-2.amazonaws.com/lookddak-dev-crawler` | `sha256:07c8759a1647537af88e4ea47c0ca7d7c420a057f40c71413ffbc721ff58a5f8` | `7e2569f`, `e5bb909` | 2026-10-22 16:43 KST | `linux/arm64` |

*ECR Dev repo의 최신 이미지를 사용하도록 했다.

### 3-2. 초기 replica

| 적용 대상 | 초기값 | 근거 |
| --- | --- | --- |
| 9개 Deployment | `replicaCount: 2` | Pod 하나가 종료돼도 다른 Pod 유지 |
| `price-crawler` | 실행 시 `1` | 중복 가격 갱신 방지 |

### 3-3. Rolling update

9개 Deployment에 다음 정책을 적용하도록 했다.

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 0
    maxSurge: 1
```

- 기존 Ready Pod를 먼저 줄이지 않도록 했다.
- 신규 Pod가 Ready가 된 후 기존 Pod를 종료하도록 했다.
- 배포 중 일시적으로 Replica보다 Pod가 1개 많아질 수 있다고 정리했다.

### 3-4. 종료 유예시간

| 워크로드 종류 | `terminationGracePeriodSeconds` | 이유 |
| --- | --- | --- |
| `web-bff` | 30 | 일반 HTTP·SSR 요청 마무리 |
| `identity-api`, `commerce-api` | 60 | 일반 API 요청과 DB 처리 마무리 |
| `chat-api`, `fitting-api` | 330 | SSE 연결 종료와 Gateway drain 고려 |
| `fitting-worker` | 120 | 처리 중인 Outbox·SQS 작업 마무리 |
| `chat-ai`, `body-image-validator` | 120 | 진행 중인 AI·이미지 요청 마무리 |
| `vton-orchestrator` | 330 | 외부 작업·Webhook·Queue 처리 마무리 |

애플리케이션이 SIGTERM을 정상 처리하는지는 별도로 검증하도록 했다.

### 3-5. Node 배치 및 가용성

모든 애플리케이션 Pod는 System Node가 아니라 Karpenter `general-purpose` Node에만 배치하도록 했다.

```yaml
nodeSelector:
  lookddak.io/node-pool: general-purpose
  kubernetes.io/arch: arm64
```

동일 워크로드의 Replica 2개는 두 AZ에 분산하도록 했다.

```yaml
topologySpreadConstraints:
  - maxSkew: 1
    minDomains: 2
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: DoNotSchedule
    labelSelector:
      matchLabels:
        app.kubernetes.io/name: <workload-name>
  - maxSkew: 1
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: ScheduleAnyway
    labelSelector:
      matchLabels:
        app.kubernetes.io/name: <workload-name>
```

| 분산 기준 | 정책 | 의미 |
| --- | --- | --- |
| AZ | `DoNotSchedule` | 두 AZ를 확보하지 못하면 두 번째 Pod를 억지로 같은 AZ에 배치하지 않음 |
| Node | `ScheduleAnyway` | Node 분산을 우선하지만 불필요한 Node 생성을 강제하지 않음 |
| `maxSkew` | `1` | 위치별 Pod 수 차이를 1 이하로 유지 |

### 3-6. Port와 Service

| 워크로드 | Container Port | Service | Service Port | 외부 Route |
| --- | --- | --- | --- | --- |
| `web-bff` | `3000` | O | `80` | O |
| `identity-api` | `8080` | O | `80` | O |
| `chat-api` | `8080` | O | `80` | O |
| `commerce-api` | `8080` | O | `80` | O |
| `fitting-api` | `8080` | O | `80` | O |
| `fitting-worker` | 없음 | X | 없음 | X |
| `chat-ai` | `8000` | O | `80` | X, Cluster 내부 전용 |
| `vton-orchestrator` | `8000` | O | `80` | O, Webhook만 허용 |
| `body-image-validator` | `8000` | O | `80` | X, Cluster 내부 전용 |
| `price-crawler` | 없음 | X | 없음 | X |

Service는 모두 `ClusterIP`를 사용하도록 했다. 외부 노출이 필요한 워크로드도 직접 LoadBalancer를 만들지 않고 Istio Gateway의 HTTPRoute를 사용하도록 했다.

### 3-7. Gateway API Route

#### 검증 도메인

```
검증 단계
v3-dev.lookddak.com
→ V3 CloudFront
→ Internal NLB
→ Istio Gateway
→ V3 EKS

기존 유지
dev.lookddak.com
→ V2
```

V3 검증이 끝난 뒤 `dev.lookddak.com`의 CloudFront Alias와 Route53 레코드를 V3로 전환하도록 계획했다.

#### Gateway Listener 추가

```yaml
- name: https-v3-dev
  port: 443
  protocol: HTTPS
  hostname: v3-dev.lookddak.com
  tls:
    mode: Terminate
    certificateRefs:
      - group: ""
        kind: Secret
        name: dev-lookddak-com-tls
  allowedRoutes:
    namespaces:
      from: Selector
      selector:
        matchExpressions:
          - key: lookddak.com/domain
            operator: Exists
```

인증서에도 검증 도메인을 추가하도록 했다.

```
spec:
  dnsNames:
    - v3-dev.lookddak.com
    - dev.lookddak.com
    - argocd.dev.lookddak.com
    - grafana.dev.lookddak.com
```

추가로 필요한 AWS 설정:

- CloudFront Viewer 인증서에 `v3-dev.lookddak.com`을 추가하도록 했다.
- V3 CloudFront Alias에 `v3-dev.lookddak.com`을 추가하도록 했다.
- Route53 A·AAAA Alias를 V3 CloudFront에 연결하도록 했다.

#### 워크로드 Route Host 변경

기존:

```
hostnames:
  - dev.lookddak.com
```

변경:

```
parentRefs:
  - name: lookddak-gateway
    namespace: istio-ingress
    sectionName: https-v3-dev

hostnames:
  - v3-dev.lookddak.com
```

Route 경로는 기존과 동일하게 유지하도록 했다.

| PathPrefix | Backend |
| --- | --- |
| `/api/v1/auth` | `identity-api` |
| `/api/v1/members` | `identity-api` |
| `/api/v1/full-body-image` | `identity-api` |
| `/api/v1/chat-rooms` | `chat-api` |
| `/api/v1/products` | `commerce-api` |
| `/api/v1/wishlists` | `commerce-api` |
| `/api/v1/fitting-candidates` | `fitting-api` |
| `/api/v1/fitting-jobs` | `fitting-api` |
| `/api/v1/fitting-results` | `fitting-api` |
| `/api/v1/notifications` | `fitting-api` |
| `/api/v2/webhooks/runware` | `vton-orchestrator` |
| `/` | `web-bff` |

`web-bff` Route

```
routing:
  enabled: true
  parentRefs:
    - name: lookddak-gateway
      namespace: istio-ingress
      sectionName: https-v3-dev
  hostnames:
    - v3-dev.lookddak.com
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
```

### 3-8. Probe

- Readiness 실패: Service Endpoint에서만 제외하고 컨테이너를 재시작하지 않도록 했다.
- Liveness 실패: 응답 불능으로 판단하여 컨테이너를 재시작하도록 했다.
- Startup Probe: 모델 로딩 등 시작 시간이 긴 워크로드에만 적용하도록 했다.
- RDS, SQS, 외부 LLM, VTON API 등 외부 의존성을 Probe에 포함하지 않도록 했다.
- SSE URL은 Probe하지 않고 짧게 끝나는 HTTP Health Endpoint를 사용하도록 했다.

| 애플리케이션 | 현재 Endpoint | 적용 방식 |
| --- | --- | --- |
| FE Next.js | `/health` | Readiness·Liveness 공용 |
| AI FastAPI | `/health` | Readiness·Liveness 공용 |
| BE Spring | Actuator | Liveness·Readiness 분리 |

#### FE·AI

기존 `/health`를 그대로 사용하도록 했다.

```
readiness:
  httpGet:
    path: /health
    port: http
  periodSeconds: 5
  timeoutSeconds: 2
  failureThreshold: 6

liveness:
  httpGet:
    path: /health
    port: http
  initialDelaySeconds: 30
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3
```

#### BE

### Spring 설정

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,prometheus
  endpoint:
    health:
      show-details: never
      probes:
        enabled: true
```

### Security 설정

```yaml
.requestMatchers(
        HttpMethod.GET,
        "/actuator/health",
        "/actuator/health/**",
        "/actuator/prometheus"
).permitAll()
```

### Kubernetes 설정

```yaml
readiness:
  httpGet:
    path: /actuator/health/readiness
    port: http
  periodSeconds: 5
  timeoutSeconds: 2
  failureThreshold: 6

liveness:
  httpGet:
    path: /actuator/health/liveness
    port: http
  initialDelaySeconds: 30
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3
```

### 3-9. 초기 Resource

부하 테스트 전 시작점으로 다음 값을 사용하도록 했다. 최종 운영 사양은 아닌 것으로 정리했다.

| 워크로드 | CPU Request | CPU Limit | Memory Request | Memory Limit |
| --- | --- | --- | --- | --- |
| `web-bff` | `250m` | `500m` | `384Mi` | `1Gi` |
| `identity-api` | `500m` | `1` | `1Gi` | `2Gi` |
| `chat-api` | `500m` | `1` | `1Gi` | `2Gi` |
| `commerce-api` | `500m` | `1` | `1Gi` | `2Gi` |
| `fitting-api` | `500m` | `1` | `1Gi` | `2Gi` |
| `fitting-worker` | `500m` | `1` | `1Gi` | `2Gi` |
| `chat-ai` | `500m` | `1` | `1Gi` | `2Gi` |
| `vton-orchestrator` | `500m` | `1` | `1Gi` | `2Gi` |
| `body-image-validator` | `1` | `1` | `2Gi` | `2Gi` |
| `price-crawler` | `250m` | `1` | `512Mi` | `1Gi` |

Replica 2개 기준 장기 실행 Pod의 전체 Request를 대략 다음과 같이 정리했다.

```
CPU Request: 9.5 vCPU
Memory Request: 약 18.75Gi
```

Crawler 실행 중에는 `250m`, `512Mi`가 추가된다고 정리했다. 현재 NodePool 상한 `32 CPU / 64Gi` 안에 들어가지만, 실제 EC2 대수와 종류는 Karpenter가 Pod 배치 조건에 따라 결정하도록 했다.

### 3-10. HPA 및 PDB

| 워크로드 | 확장 지표 |
| --- | --- |
| `web-bff` | CPU |
| `identity-api`, `commerce-api` | CPU + RPS |
| `chat-api` | 활성 SSE 연결 수 + RPS |
| `fitting-api` | RPS + 활성 SSE 연결 수 |
| `fitting-worker`, `vton-orchestrator` | SQS backlog·메시지 대기시간 |
| `chat-ai` | 동시 AI 생성 요청 수 |
| `body-image-validator` | CPU + 동시 검증 수 |
| `price-crawler` | HPA 없음 |
- 이 단계에서는 HPA를 활성화하지 않고, 고정 Replica로 먼저 정상 상태를 만든 뒤 확장 기능을 별도로 검증하도록 했다.

### 3-11. PDB

9개 Deployment에 PDB를 적용하도록 했다.

```yaml
pdb:
  enabled: true
  maxUnavailable: 1
```

- 자발적 Node Drain에서 Replica 2개가 동시에 중단되는 것을 제한하도록 했다.
- Node 장애처럼 비자발적 장애를 막아 주는 기능은 아니라고 정리했다.
- CronJob에는 PDB를 적용하지 않도록 했다.

### 3-12. ServiceAccount

모든 워크로드에 고유 ServiceAccount를 생성하도록 했다.

| 워크로드 | ServiceAccount |
| --- | --- |
| `web-bff` | `web-bff` |
| `identity-api` | `identity-api` |
| `chat-api` | `chat-api` |
| `commerce-api` | `commerce-api` |
| `fitting-api` | `fitting-api` |
| `fitting-worker` | `fitting-worker` |
| `chat-ai` | `chat-ai` |
| `vton-orchestrator` | `vton-orchestrator` |
| `body-image-validator` | `body-image-validator` |
| `price-crawler` | `price-crawler` |

이 단계에서는 IAM Role Annotation과 Secret 마운트를 설정하지 않도록 했다.

```yaml
serviceAccount:
  create: true
  roleArn: ""

secrets:
  enabled: false
```

일반 설정값만 `container.env`에 넣고, 비밀번호·API Key·JWT Key는 넣지 않도록 했다.

### 3-13. `price-crawler` CronJob

```yaml
cronJob:
  schedule: "0 4 * * *"
  timeZone: Asia/Seoul
  concurrencyPolicy: Forbid
  restartPolicy: Never
  backoffLimit: 3
  activeDeadlineSeconds: 3600
  successfulJobsHistoryLimit: 1
  failedJobsHistoryLimit: 3
```

- 매일 한국시간 04시에 실행하도록 했다.
- 이전 실행이 끝나지 않았으면 새 Job을 동시에 시작하지 않도록 했다.
- 한 번의 실행이 1시간을 넘으면 실패 처리하도록 했다. 실제 크롤링 소요시간을 측정한 후 조정하도록 했다.
- 당시 Chart에는 `timeZone`, 동시 실행 제한, Deadline, History Limit 입력이 없으므로 확장이 필요하다고 정리했다.
- 필요하면 배포 직후 `suspend: true`로 생성한 뒤 의존성 연결 후 활성화하도록 했다.

| 순서 | PR | 주요 범위 | 클러스터 반영 |
| --- | --- | --- | --- |
| 선행 | ~~V3 검증 도메인 구성~~ | `v3-dev.lookddak.com` Listener·인증서·CloudFront·DNS | 외부 진입 경로 생성 |
| 1 | ~~공통 Workload Chart 확장~~ | Node 배치·AZ 분산·Rolling Update·종료 유예시간 | 아직 Pod 배포 안 됨 |
| 2 | `~~web-bff` 최초 배포~~ | FE Digest·Replica·Probe·Resource·Service·Route·PDB | Pod 2개 배포 |
| 3 | ~~검증 결과 보정~~ | 실제 기동시간·Resource·분산 문제 수정 | 필요한 경우에만 적용 |

| 순서 | PR 단위 | 대상 워크로드 | 주요 작업 | 배포 결과 |
| --- | --- | --- | --- | --- |
| 1 | ~~워크로드 Auto Sync 기반~~ | 공통 ApplicationSet | 워크로드별 Auto Sync 선택 기능, 최신 BE·AI·Crawler 이미지 Digest 스냅샷, 미완성 Route 렌더링 방지 | 아직 신규 Pod 없음 |
| 2 | Identity 도메인 배포 | `identity-api`, `body-image-validator` | Replica·Probe·Resource·Service·PDB·Runtime Role, 필요한 Secret·환경변수 확인, Auto Sync 활성화 | Pod 4개 |
| 3 | Commerce 도메인 배포 | `commerce-api`, `price-crawler` | API 배포 설정, Crawler CronJob 주기·동시 실행 정책·Resource, Auto Sync 활성화 | 상시 Pod 2개 + 실행 시 Job Pod 1개 |
| 4 | Chat 도메인 배포 | `chat-api`, `chat-ai` | Replica·Probe·Resource·Service·PDB, SSE 종료 유예시간, AI 의존 설정, Auto Sync 활성화 | Pod 4개 |
| 5 | Fitting 도메인 배포 | `fitting-api`, `fitting-worker`, `vton-orchestrator` | API·Worker·AI 역할별 설정, SSE·Worker 종료 처리, Service·PDB, Auto Sync 활성화 | Pod 6개 |
| 6 | 전체 배포 검증·보정 | 배포된 9개 워크로드 | 재시작·Probe·Resource·AZ 분산·Karpenter·PDB 확인, 필요한 값만 수정 | 최종 안정화 |

## 4. 워크로드별 Role 설정

워크로드별 ServiceAccount 1개 + IAM Role 1개를 설정하도록 했다. 워크로드는 ‘확장의 기준’에 따라 구분했으며, **Secret 사용 범위도 다르기 때문**이라고 정리했다.

```yaml
identity-api
└─ DB 비밀번호, JWT Secret, OAuth Client Secret

ai-api
└─ OpenAI Key, Runware Key

frontend
└─ AWS Secret을 사용하지 않음
```

```yaml
identity-api Role
└─ identity-api Secret ARN만 GetSecretValue 허용

ai-api Role
└─ ai-api Secret ARN만 GetSecretValue 허용

frontend
└─ Secret 조회 권한 자체가 없음
```

서로 다른 Secret 권한이 필요한 워크로드마다 전용 ServiceAccount를 만들고, AWS Secret 조회가 필요한 ServiceAccount에는 최소 권한 IAM Role을 연결하도록 했다. 동일 워크로드의 Replica와 AZ별 Pod는 같은 ServiceAccount와 IAM Role을 공유하도록 했다.

| Namespace | 워크로드 | 실제 ServiceAccount |
| --- | --- | --- |
| `lookddak-web` | `web-bff` | `web-bff` |
| `lookddak-identity` | `identity-api` | `identity-api` |
| `lookddak-identity` | `body-image-validator` | `body-image-validator` |
| `lookddak-commerce` | `commerce-api` | `commerce-api` |
| `lookddak-commerce` | `price-crawler` | `price-crawler` |
| `lookddak-chat` | `chat-api` | `chat-api` |
| `lookddak-chat` | `chat-ai` | `chat-ai` |
| `lookddak-fitting` | `fitting-api` | `fitting-api` |
| `lookddak-fitting` | `fitting-worker` | `fitting-worker` |
| `lookddak-fitting` | `vton-orchestrator` | `vton-orchestrator` |

### 4-1. 공통 Parameter store 권한

ASCP는 Parameter Store 값을 파일로 마운트할 때 Pod의 IRSA Role을 사용하는 것으로 정리했다. AWS 문서 기준으로 다음 권한이 필요하다고 정리했다.

```yaml
{
  "Effect": "Allow",
  "Action": [
    "ssm:GetParameters"
  ],
  "Resource": [
    "워크로드가 사용하는 정확한 Parameter ARN"
  ]
}
```

다음 권한은 부여하지 않도록 했다.

```
ssm:GetParametersByPath
ssm:GetParameterHistory
ssm:PutParameter
ssm:DeleteParameter
secretsmanager:*
```

특히 `GetParametersByPath`는 상위 경로를 허용하면 하위 Parameter까지 읽을 수 있어 워크로드 격리가 어려워진다고 판단했다. 최소 권한을 위해 위 규칙을 유지하도록 했다. Parameter Store 접근 제한 항목으로 정리했다.

### 4-2. 워크로드별 최소권한

#### i. `web-bff`

- 시크릿 권한을 부여하지 않도록 했다.
- AWS 권한을 부여하지 않도록 했다.
- IRSA Role을 생성하지 않도록 했다.
- ServiceAccount에 role-arn Annotation을 설정하지 않도록 했다.

근거

- API 호출은 내부 `web-bff → BE Service` HTTP 통신으로 정리했다.
- 이미지 Pull은 Pod가 아니라 Node의 kubelet이 담당하는 것으로 정리했다.
- 로그 수집은 Alloy 등 관측 에이전트가 담당하는 것으로 정리했다.
- 따라서 ECR, CloudWatch Logs 권한도 web-bff Role에는 필요하지 않다고 판단했다.

#### ii. `identity-api`

- parameter store
    
    ```yaml
    /lookddak/dev/v2/mysql/jdbc-url
    /lookddak/dev/rds/app/username
    /lookddak/dev/rds/app/password
    /lookddak/dev/spring/jwt-secret
    /lookddak/dev/internal/ai-api-key
    ```
    
- **AWS 런타임 권한**
    
    ```yaml
    s3:GetObject
    ```
    
- 대상
    
    ```
    arn:aws:s3:::lookddak-dev-images-686496667254-ap-northeast-2/body-images/*
    arn:aws:s3:::lookddak-dev-images-686496667254-ap-northeast-2/users/*/body-images/*
    ```
    
    두 번째 Prefix는 V2 데이터나 기존 DB에 `users/{id}/body-images/...` 형태의 Key가 남아 있을 가능성을 고려한 호환 범위로 정리했다. 실제 데이터를 확인한 후 사용하지 않으면 제거할 수 있도록 했다.
    

- 부여하지 않는 권한
    
    ```
    s3:PutObject
    s3:DeleteObject
    s3:ListBucket
    SQS 전체
    ```
    

근거

- 회원·프로필 DB 조회 때문에 MySQL 연결 정보가 필요하다고 정리했다.
- JWT 생성·검증 때문에 `JWT_SECRET`이 필요하다고 정리했다.
- 전신 이미지 검증 요청을 AI로 보내기 때문에 AI 내부 인증키가 필요하다고 정리했다.
- 프로필과 전신 이미지 응답에서 S3 Presigned GET URL을 생성하는 것으로 정리했다.
- 이미지를 실제로 저장하는 역할은 `body-image-validator`로 정리했다.
- 따라서 Identity는 이미지 조회만 가능하고 쓰기·삭제는 불필요하다고 판단했다.

#### iii. `body-image-validator`

Parameter Store

```
/lookddak/dev/internal/ai-api-key
/lookddak/dev/fastapi/body-image-validation/url
/lookddak/dev/fastapi/body-image-validation/proxy-key
/lookddak/dev/fastapi/body-image-validation/proxy-secret
/lookddak/dev/fastapi/body-image-validation/api-key
```

AWS 런타임 권한

```
s3:PutObject
```

대상

```
arn:aws:s3:::lookddak-dev-images-686496667254-ap-northeast-2/body-images/*
```

부여하지 않는 권한

```
s3:GetObject
s3:DeleteObject
s3:ListBucket
SQS 전체
DB Parameter
LLM·VTON API Key
```

근거

현재 공용 AI 이미지의 기본 명령을 다음과 같이 정리했다.

```
uvicorn app.main:app
```

다만, `app.main`은 시작할 때 VTON Key와 LLM Key도 강제로 확인하는 것으로 정리했다. 코드 수정 없이 현재 이미지를 그대로 사용하려면 다음도 필요하다고 정리했다.

```
/lookddak/dev/fastapi/runware-vton-api-key
/lookddak/dev/fastapi/runware-llm-api-key
```

#### iv. **`commerce-api`**

Parameter Store

```
/lookddak/dev/v2/mysql/jdbc-url
/lookddak/dev/rds/app/username
/lookddak/dev/rds/app/password
/lookddak/dev/spring/jwt-secret
/lookddak/dev/spring/internal-api-key
```

선택:

```
/lookddak/dev/spring/sentry_dsn
```

AWS 런타임 권한은 없는 것으로 정리했다.

**근거**

- 상품·찜·랭킹 데이터는 MySQL에서 처리하는 것으로 정리했다.
- `price-crawler`가 `/api/v1/internal/products`로 가격 갱신 요청을 보내므로 `INTERNAL_API_KEY`가 필요하다고 정리했다.
- 현재 상품 API 자체는 S3 또는 SQS를 사용하지 않는 것으로 정리했다.
- 외부 HTTP 통신은 IAM 권한이 아니라 NetworkPolicy와 애플리케이션 인증으로 제어하도록 했다.

#### v. `price-crawler`

Parameter Store

```
/lookddak/dev/v2/postgresql/app/database-url
/lookddak/dev/internal/price-refresh-backend-auth-headers
```

AWS 런타임 권한

Parameter Store 조회 외에는 없는 것으로 정리했다.

근거

- 상품 가격 수집 결과를 PostgreSQL에 반영하는 것으로 정리했다.
- Commerce 내부 API를 호출할 때 인증 헤더가 필요하다고 정리했다.
- V2에서는 EventBridge Scheduler가 ECS Task를 실행했지만, V3에서는 Kubernetes CronJob이 직접 실행하도록 했다.
- 따라서 Pod에 `ecs:RunTask`, `iam:PassRole`, EventBridge 권한은 필요하지 않다고 판단했다.

설계 문서에는 “AWS 권한 없음”으로 되어 있지만, ASCP가 Parameter Store를 읽으므로 **SSM 조회용 IRSA Role은 필요하다고 판단했다.**

#### vi. **`chat-api`**

Parameter Store

```
/lookddak/dev/v2/mysql/jdbc-url
/lookddak/dev/rds/app/username
/lookddak/dev/rds/app/password
/lookddak/dev/spring/jwt-secret
/lookddak/dev/internal/ai-api-key
```

AWS 런타임 권한

없는 것으로 정리했다.

근거

- 사용자와 채팅 데이터를 MySQL에 저장하는 것으로 정리했다.
- `chat-ai`를 내부 HTTP로 호출하므로 AI 내부 인증키가 필요하다고 정리했다.
- S3·SQS를 직접 사용하지 않는 것으로 정리했다.
- SSE도 Kubernetes Service와 Istio가 처리하는 네트워크 통신이며, AWS API 호출은 아니라고 정리했다.

#### vii. `chat-ai`

Parameter Store

```
/lookddak/dev/v2/postgresql/app/database-url
/lookddak/dev/v2/postgresql/app/checkpoint-dsn
/lookddak/dev/internal/ai-api-key
/lookddak/dev/fastapi/runware-llm-api-key
/lookddak/dev/fastapi/runware-vton-api-key
/lookddak/dev/fastapi/openAI-api-key
```

| Parameter | 사용 이유 |
| --- | --- |
| `database-url` | 상품 검색·추천 데이터 조회 |
| `checkpoint-dsn` | LangGraph 대화 상태 저장 |
| `ai-api-key` | BE의 내부 호출 인증 |
| `runware-llm-api-key` | 채팅 생성 |
| `openAI-api-key` | 상품 검색 임베딩 |
| `runware-vton-api-key` | 채팅 기능에는 필요 없지만 현재 `app.main` 시작 과정에서 강제 검증 |

AWS 런타임 권한

Parameter Store 조회 외에는 없는 것으로 정리했다.

근거

- 상품 검색과 추천을 위해 AI PostgreSQL을 조회하는 것으로 정리했다.
- LangGraph 대화 상태 보존을 위해 `CHECKPOINT_DSN`이 필요하다고 정리했다.
- 채팅 생성은 Runware LLM을 사용하는 것으로 정리했다.
- 상품 검색용 임베딩은 OpenAI를 사용하는 것으로 정리했다.
- S3·SQS는 채팅 경로에서 사용하지 않는 것으로 정리했다.
- 따라서 `RUNWARE_VTON_API_KEY`와 VTON Webhook Secret은 목표 구조에서는 불필요하다고 판단했다.

현재 코드상 주의점

현재 AI의 공용 `app.main`은 시작할 때 VTON Key와 LLM Key를 함께 검증하는 것으로 정리했다.

즉, 현재 상태 그대로 `chat-ai`가 공용 entrypoint를 사용하면 최소 권한과 상관없는 `RUNWARE_VTON_API_KEY`까지 요구한다고 정리했다.

따라서 chat-ai에도 VTON_API_KEY 권한을 부여하도록 했다.

#### viii. `fitting-api`

Parameter Store

목표 최소값:

```
/lookddak/dev/v2/mysql/jdbc-url
/lookddak/dev/rds/app/username
/lookddak/dev/rds/app/password
/lookddak/dev/spring/jwt-secret
```

선택:

```
/lookddak/dev/spring/sentry_dsn
```

AWS 런타임 권한

```
s3:GetObject
```

대상:

```
arn:aws:s3:::lookddak-dev-images-686496667254-ap-northeast-2/body-images/*
arn:aws:s3:::lookddak-dev-images-686496667254-ap-northeast-2/users/*/body-images/*
arn:aws:s3:::lookddak-dev-images-686496667254-ap-northeast-2/virtual-fitting/results/*
```

부여하지 않는 권한

```
s3:PutObject
s3:DeleteObject
SQS 전체
```

근거

- 사용자의 피팅 요청을 DB에 기록하는 것으로 정리했다.
- 요청 자체를 SQS로 직접 발행하지 않고 Outbox에 저장하도록 했다.
- 실제 Outbox 발행은 `fitting-worker`가 담당하도록 했다.
- 사용자 전신 이미지와 피팅 결과의 Presigned GET URL 생성이 필요하다고 정리했다.
- 따라서 S3 조회 권한만 필요하다고 판단했다.

현재 BE의 기존 동기 AI 호출 경로가 남아 있으면 일시적으로 `AI_INTERNAL_API_KEY`가 필요할 수 있다고 정리했다. V3 비동기 경로만 활성화하면 제거하는 것이 맞다고 판단했다.

#### ix. `fitting-worker`  — V3 Queue 반영

V2 Queue를 사용하지 않고 V3 전용 Queue만 허용하도록 했다.

Parameter Store

```
/lookddak/dev/v2/mysql/jdbc-url
/lookddak/dev/rds/app/username
/lookddak/dev/rds/app/password
/lookddak/dev/spring/jwt-secret
```

`JWT_SECRET`은 Worker 기능에는 필요 없지만, 현재 Spring 공통 설정에서 필수 값이므로 기동을 위해 필요하다고 정리했다.

SQS 권한

```yaml
sqs:SendMessage
→ lookddak-dev-v3-be-fitting-request

sqs:ReceiveMessage
sqs:DeleteMessage
sqs:ChangeMessageVisibility
→ lookddak-dev-v3-be-fitting-response
```

ARN:

```
arn:aws:sqs:ap-northeast-2:686496667254:lookddak-dev-v3-be-fitting-request
arn:aws:sqs:ap-northeast-2:686496667254:lookddak-dev-v3-be-fitting-response
```

V2 Queue ARN은 정책에 포함하지 않도록 했다.

부여하지 않는 권한

```
S3 전체
ai-fitting-response Queue
DLQ 직접 접근
sqs:PurgeQueue
sqs:DeleteQueue
```

근거

V2 Spring 역할도 같은 방향으로 정리했다.

```
DB Outbox
→ fitting-worker
→ be-fitting-request에 SendMessage

be-fitting-response
→ fitting-worker가 ReceiveMessage
→ DB 반영
→ 성공한 메시지만 DeleteMessage
```

`ChangeMessageVisibility`는 처리가 오래 걸릴 때 처리 중 메시지가 다른 Consumer에게 다시 전달되는 시간을 연장하기 위해 필요하다고 정리했다.

#### x. `vton-orchestrator` — V3 Queue 반영

Parameter Store

```
/lookddak/dev/v2/postgresql/app/database-url
/lookddak/dev/internal/ai-api-key
/lookddak/dev/fastapi/runware-vton-api-key
/lookddak/dev/fastapi/runware-llm-api-key
/lookddak/dev/fastapi/webhook-token
/lookddak/dev/fastapi/virtual-fitting-runware-webhook-url
```

필요하지 않음:

```
/lookddak/dev/v2/postgresql/app/checkpoint-dsn
/lookddak/dev/fastapi/openAI-api-key
```

`CHECKPOINT_DSN`은 채팅 상태용이고, VTON 후처리 LLM은 Runware Key를 사용하므로 OpenAI Key가 필요하지 않다고 판단했다.

S3 권한

```
s3:GetObject
→ body-images/*
→ users/*/body-images/*
→ virtual-fitting/results/*

s3:PutObject
→ virtual-fitting/results/*
```

`HeadObject`도 IAM에서는 `s3:GetObject` 권한으로 처리되는 것으로 정리했다.

SQS 권한

요청 Queue:

```
sqs:ReceiveMessage
sqs:DeleteMessage
sqs:ChangeMessageVisibility
→ lookddak-dev-v3-be-fitting-request
```

AI 중간 결과 Queue:

```
sqs:SendMessage
sqs:ReceiveMessage
sqs:DeleteMessage
sqs:ChangeMessageVisibility
→ lookddak-dev-v3-ai-fitting-response
```

BE 최종 결과 Queue:

```
sqs:SendMessage
→ lookddak-dev-v3-be-fitting-response
```

예상 ARN:

```
arn:aws:sqs:ap-northeast-2:686496667254:lookddak-dev-v3-be-fitting-request
arn:aws:sqs:ap-northeast-2:686496667254:lookddak-dev-v3-ai-fitting-response
arn:aws:sqs:ap-northeast-2:686496667254:lookddak-dev-v3-be-fitting-response
```

V2 Queue와 V3 Queue가 섞이지 않도록 IAM Resource를 정확한 V3 ARN으로 제한하도록 했다.

부여하지 않는 권한

```
s3:DeleteObject
s3:ListBucket
DLQ 직접 접근
sqs:PurgeQueue
sqs:DeleteQueue
```

근거

V2 FastAPI 역할과 동일한 업무 흐름이지만, 기존처럼 전체 이미지 버킷 RW를 부여하지 않고 필요한 Prefix만 제한하도록 했다.

```
be-fitting-request 소비
→ VTON 요청
→ ai-fitting-response에서 후처리
→ 결과 이미지 S3 저장
→ be-fitting-response로 최종 결과 전달
```

| 워크로드 | Parameter Store | S3 | SQS | IRSA |
| --- | --- | --- | --- | --- |
| `web-bff` | 없음 | 없음 | 없음 | 불필요 |
| `identity-api` | MySQL·JWT·AI 내부키·선택적 Sentry | 전신 이미지 GET | 없음 | 필요 |
| `body-image-validator` | AI 내부키·Modal 원격 설정 4개·VTON Key·LLM Key | `body-images/*` PUT | 없음 | 필요 |
| `commerce-api` | MySQL·JWT·내부 API Key·선택적 Sentry | 없음 | 없음 | 필요 |
| `price-crawler` | PostgreSQL·BE 인증 헤더 | 없음 | 없음 | 필요 |
| `chat-api` | MySQL·JWT·AI 내부키·선택적 Sentry | 없음 | 없음 | 필요 |
| `chat-ai` | PostgreSQL·Checkpoint·AI 내부키·LLM Key·VTON Key·OpenAI Key | 없음 | 없음 | 필요 |
| `fitting-api` | MySQL·JWT·선택적 Sentry | 전신 이미지·피팅 결과 GET | 없음 | 필요 |
| `fitting-worker` | MySQL·현재는 JWT | 없음 | V3 요청 발행·V3 결과 소비 | 필요 |
| `vton-orchestrator` | PostgreSQL·AI 내부키·VTON·LLM·Webhook | 전신 이미지 GET·결과 GET/PUT | V3 요청 소비·중간/최종 결과 처리 | 필요 |

| 순서 | PR 단위 | 저장소 | 쉽게 설명하면 | 주요 작업 | 완료 기준 | 신규 앱 Pod |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | ~~CSI·ASCP 공통 기반~~ | GITOPS | 모든 Node가 AWS Parameter/Secret을 Pod에 파일로 넣을 수 있게 준비 | CSI Driver·AWS Provider 설치 | 모든 Node에서 Driver·Provider 실행 | 없음 |
| 2 | ~~V3 피팅 Queue 구축~~ | CLOUD | V3가 V2와 분리된 작업 대기열 사용 | Main Queue 3개·DLQ 3개·암호화·Redrive | Queue 6개 생성 확인 | 없음 |
| 3 | ~~워크로드별 IRSA Role 구축~~ | CLOUD | Pod마다 필요한 AWS 권한만 부여 | 9개 IAM Role·OIDC Trust·SSM·S3·SQS 정책 | AWS 적용 및 Trust 확인 | 없음 |
| 4 | ~~ServiceAccount와 IRSA 연결~~ | GITOPS | Kubernetes Pod와 AWS IAM Role 연결 | 9개 `serviceAccount.roleArn` 설정 | ServiceAccount에 정확한 Role ARN 렌더링 | 없음 |
| 5 | ~~공통 Secret 전달 기능~~ | GITOPS | CSI 파일을 기존 앱이 사용하는 환경변수로 바꿔주는 공통 장치 구현 | CSI 볼륨·마운트, `SecretProviderClass`, 공통 시작 스크립트 지원을 Workload Chart에 추가 | BE·AI·Crawler Fixture가 정상 렌더링되고 Secret 원문이 없음 | 없음 |
| 6 | ~~대표 BE Parameter 연결~~ | GITOPS | 대표 Spring Pod가 Parameter Store 값을 파일로 받고 환경변수로 실행되는지 시험 | 대표 BE의 Parameter 경로·파일명·마운트 설정, Auto Sync 활성화 | Pod 2개 기동·Probe 성공·Parameter 조회 성공 | 2개 |
| 7 | ~~대표 AI Parameter 연결~~ | GITOPS | Python/FastAPI도 같은 구조로 실행되는지 시험 | 대표 AI의 Parameter 경로·파일명·마운트 설정 | Pod 2개 기동·Probe 성공·외부 API 설정 로드 확인 | 2개 |
| 8 | ~~나머지 워크로드 연결~~ | GITOPS | 검증된 패턴을 나머지 BE·AI·Crawler에 확대 | 워크로드별 Parameter 목록·마운트·Auto Sync 설정 | 대상 워크로드가 단계적으로 정상 기동 | 단계적 |
| 9 | ~~실제 AWS 권한 검증~~ | GITOPS 또는 Wiki | 필요한 AWS 작업만 되고 불필요한 작업은 차단되는지 확인 | SSM·S3·V3 SQS 정상 동작 및 의도한 `AccessDenied` 시험 | 최소 권한 검증 결과 문서화 | 없음 |
| 10 | Secrets Manager 저장소 기반 | CLOUD | Parameter Store 대신 최종 Secret 저장 공간 준비 | 워크로드별 Secret 컨테이너·IAM `secretsmanager:GetSecretValue` 경로 추가 | Secret 메타데이터와 IAM 정책 생성 | 없음 |
| 운영 작업 | Secret 값 안전 이전 | AWS 콘솔/CLI | 기존 Parameter 값을 Secrets Manager에 안전하게 복사 | 실제 값 이전·버전 확인·값 비교 | Secret Version 정상, 값 일치 | 없음 |
| 11 | Secrets Manager 전환 | GITOPS | Pod가 읽는 원본을 SSM에서 Secrets Manager로 교체 | `ssmparameter`를 `secretsmanager`로 변경 | 대표 BE·AI부터 재시작 후 전체 정상 | 교체만 |
| 12 | Parameter Store 권한 제거 | CLOUD | 더 이상 사용하지 않는 옛 접근 권한 제거 | `ssm:GetParameter*` 권한 제거 | Secrets Manager만으로 전체 동작 | 없음 |
| 13 | 최종 IAM 재조정 | CLOUD + GITOPS | V3 개발 완료 후 실제 코드에 맞춰 권한을 다시 정리 | 최신 FE·BE·AI·Crawler `develop`과 CloudTrail 재검사 | 미사용 권한 제거, 최종 코드와 IAM 일치 | 없음 |

| 추천 순서 | 남은 작업 | 쉽게 설명하면 | 완료 기준 |
| --- | --- | --- | --- |
| 1 | ~~전체 기능 보정~~ | 배포는 됐지만 실제 요청에서 발견되는 앱·환경 설정 문제 수정 | 10개 워크로드 핵심 기능 E2E 성공 |
| 2 | 모니터링 연결 | 지금처럼 장애마다 직접 Pod 로그를 찾지 않아도 Grafana에서 원인을 확인 | Alloy·kube-state-metrics·로그·Event가 기존 모니터링 EC2에 저장 |
| 3 | Secrets Manager 전환 | 현재 Parameter Store Secret을 최종 저장소인 Secrets Manager로 이전 | Secret 값 이전, CSI 경로 변경, SSM 읽기 권한 제거 |
| 4 | 사용자 권한 정리 | 클라우드 담당자는 관리, 개발자는 상태·로그만 조회 | EKS Access Entry·RBAC·Argo CD RBAC 적용 |
| 5 | 플랫폼 안전장치 | Resource·Probe·승인 이미지 등이 빠진 잘못된 배포를 API Server가 차단 | ValidatingAdmissionPolicy, ResourceQuota, LimitRange, PriorityClass 적용 |
| 6 | HPA·KEDA 완성 | 트래픽·SQS·시간표에 따라 Pod가 자동으로 증가하거나 야간에 0개로 감소 | CPU HPA, SQS Worker KEDA, Dev Cron Scale-to-Zero 동작 |
| 7 | 배포 자동화 | 앱 이미지가 만들어지면 사람이 Digest를 옮기지 않아도 GitOps PR 생성 | FE·BE·AI·Crawler → ECR → Digest PR → Auto Sync |
| 8 | 알림·복구 | 배포 실패를 자동 통보하고 Git Revert로 복구 가능하게 구성 | Argo CD Notifications와 복구 절차 검증 |
| 9 | 부하·확장 검증 | 실제 Peak에서 Pod와 Node가 충분히 빠르게 늘어나는지 측정 | 672·874 RPS, HPA, Karpenter 생성·회수, 최대 Replica 확정 |
| 10 | 장애·운영 검증 | Node·Pod·AZ 장애와 Queue 적체에도 서비스가 유지되는지 시험 | PDB·AZ 분산·Rolling Update·SSE 종료·DLQ·CronJob 검증 |

#### Crawler cronjob 실행

현재 Crawler 이미지에는 두 실행 모드가 존재하는 것으로 정리했다.

- `-apply`: 상품 가격을 수집해 PostgreSQL에 반영하고 전송 대상을 Outbox에 적재하는 모드로 정리했다.
- `-deliver`: Outbox에 쌓인 데이터를 Commerce 내부 API로 전송하는 모드로 정리했다.

현재 코드와 V2 운영 방식은 두 명령을 별도로 실행하는 구조이므로, 단순히 `04:00에 --apply 한 번`만 실행하면 Commerce API로 전달하는 `--deliver` 단계가 빠질 수 있다고 판단했다.

따라서 Crawler 이미지로 **CronJob을 2개 만들어 실행**하도록 했다.

```yaml
price-crawler-apply
└─ 지정 시각에 Pod 생성
   └─ python -m price_refresh --apply
      └─ 가격 수집·DB 반영·Outbox 적재 후 종료

price-crawler-deliver
└─ apply 이후에 Pod 생성
   └─ python -m price_refresh --deliver
      └─ Outbox → commerce-api 전송 후 종료
```

두 CronJob은 다음 항목을 공유하도록 했다.

- 동일한 Crawler 이미지
- 동일한 `price-crawler` ServiceAccount와 IRSA
- 동일한 CSI Parameter 마운트
- `DATABASE_URL`
- `PRICE_REFRESH_BACKEND_BASE_URL=http://commerce-api`
- Deliver에 필요한 `PRICE_REFRESH_BACKEND_AUTH_HEADERS_JSON`

## 5. CI/CD 구축

### PR 1 — GitOps 이미지 갱신 안전장치

**저장소:** `KTB4-15th-GITOPS`

자동 PR을 받기 전에 먼저 검증 규칙을 만드는 PR로 계획했다.

주요 작업

- `environments/dev/images.yaml` 전용 변경 검사
- `fe`, `be`, `ai`, `crawler` 외의 키 변경 차단
- digest가 `sha256:<64자리>`인지 확인
- 이미지 자동화 PR에서는 digest 한 개만 변경 가능
- repository 주소 변경 차단
- 다른 플랫폼·워크로드 파일 동시 변경 차단
- 이미지 전용 PR은 필요한 워크로드만 빠르게 Helm 렌더링
- 일반 인프라 PR은 기존 전체 GitOps CI 유지
- required check 이름은 기존 `GitOps CI` 유지

완료 기준:

```
정상 digest 변경 PR
→ CI 성공

repository 변경
→ CI 실패

digest 두 개 동시 변경
→ CI 실패

images.yaml 외 파일 동시 변경
→ CI 실패
```

이 PR에는 PR 자동 생성이나 자동 Merge를 아직 포함하지 않고, 안전장치부터 독립적으로 검증하도록 계획했다.

### PR 2 — GitOps 중앙 이미지 PR 자동화

**저장소:** `KTB4-15th-GITOPS`

애플리케이션 저장소가 전달한 digest를 받아 실제 GitOps PR을 만드는 중앙 워크플로우로 계획했다.

예상 파일:

```
.github/workflows/update-dev-image.yaml
scripts/update-dev-image.rb
```

입력값:

```
environment: dev
image_key: fe | be | ai | crawler
digest: sha256:...
source_repository: 100-hours-a-week/KTB4-15th-FE
source_sha: commit-sha
source_run_url: GitHub Actions URL
```

주요 작업:

1. 호출 저장소 allowlist 검사
2. 저장소와 `image_key` 조합 검사
    - FE → `fe`
    - BE → `be`
    - AI → `ai`
    - Crawler → `crawler`
3. digest 형식 검사
4. 현재 digest와 같으면 정상 종료
5. GitOps 브랜치 생성
6. 해당 digest 하나만 수정
7. PR 생성
8. `automated-dev-image` 라벨 추가
9. PR 본문에 원본 저장소·커밋·Actions 실행 링크 기록
10. `GitOps CI` 통과 후 Auto Merge 예약

브랜치 예시:

```
automation/dev-fe-<source-sha>
automation/dev-be-<source-sha>
```

PR 제목 예시:

```
chore(dev): FE 이미지 digest 갱신
chore(dev): BE 이미지 digest 갱신
```

동일 이벤트가 재전송되어도 PR이 중복 생성되지 않도록 idempotency도 적용하도록 계획했다.

완료 기준:

```
workflow_dispatch 또는 테스트 dispatch
→ 브랜치 생성
→ images.yaml digest 한 개 변경
→ PR 생성
→ GitOps CI 성공
→ main 자동 Merge
```

이 단계에서는 실제 애플리케이션 저장소와 연결하지 않고 수동 입력으로 검증하도록 계획했다.

---

### GitHub 설정 작업

PR 2와 FE 파일럿 사이에 진행하도록 계획했다.

필요한 설정:

- GitHub App 생성 및 GitOps 저장소에 설치
- GitOps 저장소 권한
    - Contents: Read/Write
    - Pull requests: Read/Write
    - Actions/Metadata: 필요한 최소 권한
- Organization 또는 Repository Secret 등록
- GitOps 저장소 Auto Merge 활성화
- `main` 직접 push 금지
- `GitOps CI` required check 지정
- 자동 이미지 PR은 사람 승인 없이 Merge할 수 있도록 Ruleset 구분
- 일반 인프라 PR은 기존 리뷰 정책 유지

가능하면 Fine-grained PAT보다 GitHub App을 사용하도록 했다.

### PR 3 — FE V2·V3 동시 배포 파일럿

**저장소:** `KTB4-15th-FE`

가장 영향 범위가 작은 FE로 전체 흐름을 먼저 검증하도록 계획했다.

기존 구조:

```
build-and-push
└─ deploy-v2
```

변경 구조:

```
build-and-push
├─ deploy-v2
└─ publish-v3-dev
```

`publish-v3-dev`는 다음 값을 전달하도록 했다.

```
image_key: fe
digest: ${{ needs.build-and-push.outputs.digest }}
```

가능하면 `docker/build-push-action`의 digest 출력을 그대로 사용하도록 했다. 같은 digest를 다시 찾기 위해 ECR을 중복 조회할 필요는 없다고 판단했다.

완료 기준:

1. FE `develop` Merge
2. 이미지 한 번만 빌드
3. 기존 V2 ECS 배포 성공
4. GitOps FE digest PR 자동 생성
5. GitOps CI 성공 및 자동 Merge
6. Argo CD Auto Sync
7. `web-bff` 두 Pod Rolling Update
8. V2와 V3에 동일 digest 사용
9. `v2-dev`, `v3-dev.lookddak.com` 기능 테스트 성공

FE에서는 다음 기능을 확인하도록 했다.

- 로그인
- 상품 목록과 상세 조회
- 29CM 이미지
- 찜
- 채팅 진입
- 브라우저 API 경로가 현재 접속한 호스트의 `/api/v1/`을 사용하는지 확인하도록 했다.

이 PR을 전체 자동화의 파일럿으로 설정했다. 여기서 문제가 생기면 BE·AI로 확장하기 전에 GitOps 자동화를 보정하도록 했다.

### PR 4 — BE V2·V3 동시 배포

**저장소:** `KTB4-15th-BE`

FE에서 검증한 `publish-v3-dev` Job을 같은 방식으로 추가하도록 계획했다.

```
image_key: be
```

BE 이미지 하나가 다음 5개 워크로드를 모두 갱신하도록 했다.

```
identity-api
commerce-api
chat-api
fitting-api
fitting-worker
```

GitOps 자동 PR 본문에 이 영향 범위를 표시하도록 했다.

완료 기준:

- V2 Spring ECS 배포 성공
- GitOps `images.be.digest` 자동 갱신
- 위 5개 Deployment 모두 Rolling Update 성공
- 각 Deployment 새 Pod 2개 Ready
- 이전 Pod 정상 종료
- API, SSE, SQS 기능 확인
- Argo CD 전체 `Synced / Healthy`

BE는 영향 범위가 가장 크므로 FE 다음에 진행하되, AI보다 먼저 적용하여 API 계층부터 안정화하도록 계획했다.

### PR 5 — AI V2·V3 동시 배포

**저장소:** `KTB4-15th-AI`

```
image_key: ai
```

영향 워크로드:

```
chat-ai
body-image-validator
vton-orchestrator
```

완료 기준:

- V2 FastAPI ECS 배포 성공
- GitOps `images.ai.digest` 자동 갱신
- 세 Deployment Rolling Update 성공
- 이미지 검증 API 정상
- 채팅 AI 정상
- VTON Queue·Webhook 흐름 정상
- 사용하지 않는 runtime role의 초기화 오류가 배포 실패로 이어지지 않음

AI도 하나의 이미지를 세 역할로 실행하므로 세 워크로드의 readiness를 각각 확인하도록 했다.

### PR 6 — Crawler V2·V3 동시 배포

**저장소:** `KTB4-15th-Crawler`

초기 자동화 검증에서는 제외하고 FE·BE·AI가 안정화된 다음 연결하도록 계획했다.

```
image_key: crawler
```

완료 기준:

- V2 ECS Task Definition 최신 revision 등록
- GitOps `images.crawler.digest` 자동 갱신
- EKS CronJob 두 개의 Job Template에 새 digest 반영
- 다음 실행부터 새 이미지 사용
- 수동 Job으로 `apply → deliver` 검증

Crawler에는 Rolling Update가 없다는 점을 주의사항으로 정리했다.

```
기존 완료 Job      → 변경 없음
현재 실행 중 Job   → 기존 이미지로 계속 실행
다음 CronJob 실행  → 새 digest 사용
```

따라서 배포 성공 검증은 CronJob YAML 변경만으로 끝내지 않고 수동 Job 실행까지 포함하도록 했다.

### PR 7 — 배포 결과 알림 보강

V3 EKS 배포 과정에서 문제가 발생했을 때만 기존 팀 Discord 채널로 알림을 전송하도록 했다.

알림 대상

- Argo CD Sync 실패
- Application Health Degraded
- Sync 상태 Unknown
- 배포 중 발생한 `ImagePullBackOff`, `CrashLoopBackOff` 등

정상 배포와 복구 성공 알림은 보내지 않도록 했다. 자동 digest 복구도 이번 작업에는 포함하지 않도록 했다.

#### 전체 구조

```yaml
Argo CD
└─ 배포 실패 감지
   └─ SQS: lookddak-alert-queue
      └─ 기존 Discord Alert Lambda
         └─ 팀 Discord 채널
```

Argo CD가 Discord를 직접 호출하지 않고, 이미 V2 배포 실패와 인스턴스 삭제 알림에 사용하는 중앙 알림 경로를 재사용하도록 했다.

이를 통해 기존의 다음 기능을 그대로 이용하도록 했다.

- Discord Webhook Secret 관리
- 실패 이벤트 재시도
- 여러 이벤트 배치 처리
- Discord 요청 제한 대응
- 처리 실패 이벤트의 DLQ 보관
- 기존 알림과 동일한 메시지 형식
