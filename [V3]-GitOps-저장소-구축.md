## 1. GitOps 저장소

https://github.com/100-hours-a-week/KTB4-15th-GITOPS

## 2. Directory

```
KTB4-15th-GITOPS/
│
├─ charts/
│  ├─ lookddak-workload/
│  │  ├─ Chart.yaml
│  │  ├─ values.yaml
│  │  └─ templates/
│  │     ├─ _helpers.tpl
│  │     ├─ deployment.yaml
│  │     ├─ cronjob.yaml
│  │     ├─ service.yaml
│  │     ├─ hpa.yaml
│  │     ├─ pdb.yaml
│  │     ├─ serviceaccount.yaml
│  │     ├─ secret-provider-class.yaml
│  │     └─ httproute.yaml
│  │
│  └─ lookddak-domain/
│     ├─ Chart.yaml
│     ├─ values.yaml
│     └─ templates/
│        ├─ _helpers.tpl
│        ├─ resource-quota.yaml
│        ├─ limit-range.yaml
│        ├─ network-policy.yaml
│        └─ cilium-network-policy.yaml
│
├─ environments/
│  ├─ dev/
│  │  ├─ images.yaml
│  │  └─ domains/
│  │     ├─ web/
│  │     │  ├─ domain.yaml
│  │     │  └─ workloads/
│  │     │     └─ web-bff.yaml
│  │     ├─ identity/
│  │     │  ├─ domain.yaml
│  │     │  └─ workloads/
│  │     │     ├─ identity-api.yaml
│  │     │     └─ body-image-validator.yaml
│  │     ├─ commerce/
│  │     │  ├─ domain.yaml
│  │     │  └─ workloads/
│  │     │     ├─ commerce-api.yaml
│  │     │     └─ price-crawler.yaml
│  │     ├─ chat/
│  │     │  ├─ domain.yaml
│  │     │  └─ workloads/
│  │     │     ├─ chat-api.yaml
│  │     │     └─ chat-ai.yaml
│  │     └─ fitting/
│  │        ├─ domain.yaml
│  │        └─ workloads/
│  │           ├─ fitting-api.yaml
│  │           ├─ fitting-worker.yaml
│  │           └─ vton-orchestrator.yaml
│  │
│  └─ prod/
│     ├─ images.yaml
│     └─ domains/
│        ├─ web/
│        │  ├─ domain.yaml
│        │  └─ workloads/
│        │     └─ web-bff.yaml
│        ├─ identity/
│        │  ├─ domain.yaml
│        │  └─ workloads/
│        │     ├─ identity-api.yaml
│        │     └─ body-image-validator.yaml
│        ├─ commerce/
│        │  ├─ domain.yaml
│        │  └─ workloads/
│        │     ├─ commerce-api.yaml
│        │     └─ price-crawler.yaml
│        ├─ chat/
│        │  ├─ domain.yaml
│        │  └─ workloads/
│        │     ├─ chat-api.yaml
│        │     └─ chat-ai.yaml
│        └─ fitting/
│           ├─ domain.yaml
│           └─ workloads/
│              ├─ fitting-api.yaml
│              ├─ fitting-worker.yaml
│              └─ vton-orchestrator.yaml
│
├─ platform/
│  ├─ dev/
│  │  ├─ networking/
│  │  │  ├─ cilium/
│  │  │  │  └─ README.md
│  │  │  ├─ istio/
│  │  │  │  └─ README.md
│  │  │  └─ gateway/
│  │  │     └─ README.md
│  │  ├─ karpenter/
│  │  │  └─ README.md
│  │  ├─ keda/
│  │  │  └─ README.md
│  │  ├─ observability/
│  │  │  └─ README.md
│  │  └─ secrets-store-csi/
│  │     └─ README.md
│  │
│  └─ prod/
│     ├─ networking/
│     │  ├─ cilium/
│     │  │  └─ README.md
│     │  ├─ istio/
│     │  │  └─ README.md
│     │  └─ gateway/
│     │     └─ README.md
│     ├─ karpenter/
│     │  └─ README.md
│     ├─ keda/
│     │  └─ README.md
│     ├─ observability/
│     │  └─ README.md
│     └─ secrets-store-csi/
│        └─ README.md
│
└─ argocd/
   ├─ projects/
   ├─ dev/
   └─ prod/
```

## 3. 공통 Workload Chart 생성

| 파일 | 역할 | 설명 |
| --- | --- | --- |
| `Chart.yaml` | Helm Chart의 기본 정보 정의 | 이 폴더가 `lookddak-workload`라는 Helm Chart임을 알려주는 파일 |
| `values.yaml` | Template에 전달할 설정 항목과 기본값 정의 | 워크로드마다 바꿀 수 있는 설정의 입력 양식 |
| `_helpers.tpl` | 이름·Label·이미지 주소 등 공통 로직 정의 | 여러 YAML에서 반복되는 내용을 한곳에 모아둔 공통 함수 |
| `deployment.yaml` | Deployment 생성 | API·AI·Worker처럼 계속 실행되는 Pod를 생성하고 관리 |
| `cronjob.yaml` | CronJob 생성 | `price-crawler`처럼 지정된 시간에 실행하고 종료되는 작업 관리 |
| `service.yaml` | ClusterIP Service 생성 | 변경되는 Pod IP 앞에서 고정된 내부 주소와 트래픽 분산 제공 |
| `hpa.yaml` | HPA 생성 | 트래픽이나 CPU 등의 지표에 따라 Pod 수 자동 조절 |
| `pdb.yaml` | PodDisruptionBudget 생성 | Node 점검 등으로 정상 Pod가 한꺼번에 종료되는 것을 제한 |
| `serviceaccount.yaml` | ServiceAccount 생성 및 IRSA 연결 | Pod가 S3·SQS·Secrets Manager 등에 접근할 때 사용할 AWS 권한 연결 |
| `secret-provider-class.yaml` | Secrets Manager 마운트 설정 | 외부 Secret 중 어떤 값을 Pod 내부 파일로 제공할지 정의 |
| `httproute.yaml` | Gateway API 경로 라우팅 생성 | Istio Gateway가 특정 URL을 해당 워크로드의 Service로 전달하도록 설정 |

```
환경별 워크로드 values
예: chat-api.yaml
        │
        ▼
values.yaml의 입력 구조와 결합
        │
        ▼
Helm Template에서 필요한 파일만 활성화
        │
        ├─ deployment.yaml
        ├─ service.yaml
        ├─ hpa.yaml
        ├─ pdb.yaml
        ├─ serviceaccount.yaml
        └─ httproute.yaml
        │
        ▼
chat-api용 Kubernetes 리소스 생성
```

### 3-1. Domain chart 생성

| 파일 | 역할 |
| --- | --- |
| `Chart.yaml` | Domain Chart의 이름과 버전 정의 |
| `values.yaml` | ResourceQuota·LimitRange·NetworkPolicy의 활성화 여부와 입력 구조 |
| `_helpers.tpl` | Namespace 정책 리소스에서 공통으로 사용할 Label |
| `resource-quota.yaml` | Namespace 전체 자원 예산 생성 |
| `limit-range.yaml` | 컨테이너별 기본·최소·최대 자원 정책 생성 |
| `network-policy.yaml` | 표준 NetworkPolicy를 나중에 추가할 위치 |
| `cilium-network-policy.yaml` | Cilium FQDN 등 확장 정책을 나중에 추가할 위치 |

## 4. 환경별 파일

공통 Helm Chart에 전달할 dev/prod values

| 파일 | 역할 |
| --- | --- |
| `dev/images.yaml` | dev에서 사용할 FE·BE·AI·Crawler 이미지 |
| `prod/images.yaml` | prod에서 사용할 승인 이미지 |

### Domain 파일

| 파일 | 대상 Namespace | 역할 |
| --- | --- | --- |
| `web/domain.yaml` | `lookddak-web` | Web 도메인의 Quota·LimitRange·NetworkPolicy values |
| `identity/domain.yaml` | `lookddak-identity` | Identity 도메인 공통 정책 values |
| `commerce/domain.yaml` | `lookddak-commerce` | Commerce 도메인 공통 정책 values |
| `chat/domain.yaml` | `lookddak-chat` | Chat 도메인 공통 정책 values |
| `fitting/domain.yaml` | `lookddak-fitting` | Fitting 도메인 공통 정책 values |

*현재는 모든 정책 비활성화

### Workload 파일

| 파일 | 역할 | 현재 확정된 내용 |
| --- | --- | --- |
| `web-bff.yaml` | Next.js 웹·BFF | Deployment, FE 이미지, Service·Route 필요 |
| `identity-api.yaml` | 인증·회원·프로필 API | Deployment, BE 이미지, `identity-api` 역할, Service·Route 필요 |
| `body-image-validator.yaml` | 전신 이미지 검증 | Deployment, AI 이미지, 내부 Service 필요 |
| `commerce-api.yaml` | 상품·찜·랭킹 API | Deployment, BE 이미지, `commerce-api` 역할, Service·Route 필요 |
| `price-crawler.yaml` | 가격 크롤링 | CronJob, Crawler 이미지, Service 불필요 |
| `chat-api.yaml` | 채팅 API·SSE | Deployment, BE 이미지, `chat-api` 역할, Service·Route 필요 |
| `chat-ai.yaml` | AI 답변 생성 | Deployment, AI 이미지, 내부 Service 필요 |
| `fitting-api.yaml` | 피팅 API·알림 SSE | Deployment, BE 이미지, `fitting-api` 역할, Service·Route 필요 |
| `fitting-worker.yaml` | Outbox·SQS Worker | Deployment, BE 이미지, `fitting-worker` 역할, Service 불필요 |
| `vton-orchestrator.yaml` | VTON 요청·Webhook 처리 | Deployment, AI 이미지, Service·Webhook Route 필요 |

## 5. Platform 영역

클러스터 공통 구성요소를 관리할 위치

| 파일 | 나중에 관리할 대상 | 현재 README에 기록할 내용 |
| --- | --- | --- |
| `networking/cilium/README.md` | Cilium ENI·Hubble·공통 정책 | 네트워크 담당자 인계 후 설정 추가 |
| `networking/istio/README.md` | istiod·ztunnel·Ambient Mesh | Istio 설치 버전과 values는 추후 결정 |
| `networking/gateway/README.md` | NLB·Istio Gateway | 공용 Gateway 이름·Listener는 추후 결정 |
| `karpenter/README.md` | Karpenter Controller·NodePool | Terraform과 GitOps의 관리 경계 추후 확정 |
| `keda/README.md` | KEDA·ScaledObject | dev Scale-to-Zero 세부 설정 추후 결정 |
| `observability/README.md` | Alloy·kube-state-metrics·수집 설정 | 모니터링 구축 단계에서 추가 |
| `secrets-store-csi/README.md` | CSI Driver·AWS Provider | 설치 방식과 버전 추후 결정 |

## 6. ArgoCD 영역

| 파일 | 역할 |
| --- | --- |
| `argocd/projects/lookddak-dev.yaml` | Dev Argo CD가 접근할 Git 저장소, EKS-dev 클러스터, 배포 가능 Namespace 범위를 제한하는 `AppProject` |
| `argocd/projects/lookddak-prod.yaml` | Prod Argo CD가 접근할 Git 저장소, EKS-prod 클러스터, 배포 가능 Namespace 범위를 제한하는 `AppProject` |
| `argocd/dev/domain-applicationset.yaml` | Dev의 5개 `domain.yaml`을 공통 `lookddak-domain` Chart와 조합해 Namespace 공통 정책을 배포 |
| `argocd/dev/workload-applicationset.yaml` | Dev의 10개 워크로드 values를 공통 `lookddak-workload` Chart와 조합해 Deployment·Service 등을 배포 |
| `argocd/prod/domain-applicationset.yaml` | Prod의 5개 도메인 정책을 배포 |
| `argocd/prod/workload-applicationset.yaml` | Prod의 10개 워크로드를 배포 |
| `argocd/dev/README.md` | 아직 결정되지 않은 EKS-dev 식별자, Sync 정책, 저장소 인증 방식 등을 기록 |
| `argocd/prod/README.md` | 아직 결정되지 않은 EKS-prod 식별자와 운영 배포 정책을 기록 |

```
argocd/
├─ projects/
│  ├─ lookddak-dev.yaml
│  └─ lookddak-prod.yaml
├─ dev/
│  ├─ domain-applicationset.yaml
│  ├─ workload-applicationset.yaml
│  └─ README.md
└─ prod/
   ├─ domain-applicationset.yaml
   ├─ workload-applicationset.yaml
   └─ README.md
```

```
dev/workload-applicationset.yaml
        ↓
charts/lookddak-workload 공통 템플릿 선택
        +
environments/dev/images.yaml 공통 이미지 Digest
        +
environments/dev/domains/*/workloads/*.yaml 개별 설정
        ↓
워크로드별 Argo CD Application 생성
        ↓
EKS-dev의 담당 Namespace에 배포
```

## 7. 기본 검증 CI Workflow

- GitOps 저장소는  장기 `develop` 브랜치를 두지 않고, `main + 단기 작업 브랜치`만 사용한다.
- `main`에는 PR과 필수 상태 검사를 적용해 보호 브랜치에서 필수 검사가 성공해야 Merge할 수 있도록 설정한다.

### 7-1. CI 흐름

| 순서 | 실제 검사 | 검사 내용 |
| --- | --- | --- |
| 1 | 저장소 Checkout·Helm 설치 | PR 코드와 `main` 이력을 내려받고 Helm `v4.2.3` 준비 |
| 2 | YAML 문법 검사 | YAML 파싱 오류와 중복 키 검사 |
| 3 | 저장소 구조 검사 | dev/prod의 5개 도메인, 10개 워크로드, 필수 파일·이름·ApplicationSet 경로 검사 |
| 4 | `helm lint` | Workload Chart와 Domain Chart의 구조 및 템플릿 문법 검사 |
| 5 | `helm template` | 대표 Fixture 5개를 공통 Chart와 조합해 Manifest로 렌더링 |
| 6 | Helm Manifest Diff | `main`과 PR의 렌더링 결과를 비교하여 Actions Summary에 출력 |
| 7 | Kubernetes Schema 검사 | 렌더링된 기본 Kubernetes 리소스를 `kubeconform`으로 검사 |
| 8 | GitOps 정책 검사 | Secret 원문, `kind: Secret`, repository/digest 누락과 잘못된 Digest 형식 차단 |
| 9 | CI 결과 판정 | 검증 하나라도 실패하면 `GitOps CI` Job 실패 |

Manifest Diff는 변경이 있다는 이유로 CI를 실패시키지 않는다. 변경 결과를 PR에서 검토할 수 있도록 보여주는 용도로 사용한다. CI가 다시 실행되면 새로운 댓글을 계속 생성하지 않고 기존 Bot 댓글을 갱신한다.

***GitOps 정책 검사**

| 정책 | 검사 방법 |
| --- | --- |
| `kind: Secret` 차단 | YAML의 `kind`가 `Secret`이면 실패 |
| 이미지 Digest 형식 검사 | 값이 입력된 경우 `sha256:<64자리>`인지 확인 |
| 이미지 값 짝 검사 | `repository`와 `digest` 중 하나만 입력되면 실패 |
| Application 이름 중복 검사 | ApplicationSet이 생성할 이름을 계산해 중복 확인 |
| 저장소 구조 검사 | dev/prod 각각 도메인·워크로드 경로와 필수 파일 확인 |

**추후 적용**

| 정책 | 지금 적용하지 않는 이유 |
| --- | --- |
| 허용된 ECR Repository 검사 | AWS Account·Region·최종 Repository 이름이 아직 확정되지 않음 |
| Dev 이미지 PR 변경 범위 제한 | 이미지 갱신 GitHub Actions가 아직 없음 |
| Prod 이미지 PR 변경 범위 제한 | 승격 Workflow와 자동 PR 브랜치 규칙이 아직 없음 |
| Prod Digest의 Dev 검증 여부 | Digest 승격 기록을 어떤 방식으로 확인할지 아직 구현되지 않음 |
| CRD 전체 Schema 검사 | Cilium·Istio·Gateway API·Argo CD 버전을 먼저 확정해야 함 |

### 7-2. Manifest 확장 계획

현재 Manifest Diff는 실제 EKS 상태와 비교하는 단계가 아니다. `main`과 PR에서 동일한 Helm Fixture를 각각 렌더링하고, 두 Manifest의 차이를 비교한다.

```
main의 Chart + Fixture
          ↕
PR의 Chart + Fixture
```

따라서 현재 단계에서는 공통 Chart 변경으로 Deployment, Service, HPA, CronJob 등의 Manifest가 어떻게 달라지는지 확인할 수 있다. Argo CD와 EKS 구축이 완료되면 Git 코드끼리의 비교 외에, PR의 Desired State와 실제 EKS 상태를 비교하는 Live Diff를 추가한다.

#### Argo CD와 EKS Live State 비교

```
PR의 Helm Chart·values
          ↓
    Desired Manifest
          ↓
Argo CD가 관리하는 EKS Live State와 비교
          ↓
추가·수정·삭제 예정 리소스를 PR 댓글로 출력
```

*이 단계에서는 `argocd app diff`를 사용한다.

```bash
argocd app diff <application-name> \
  --local <rendered-manifest-path> \
  --server-side-generate
```

Argo CD는 로컬에서 전달한 설정과 Application의 Live State를 비교할 수 있다. `--server-side-generate`를 사용하면 Argo CD Repo Server가 실제 배포와 동일한 환경에서 Manifest를 생성한다.

Argo CD Local Diff

Argo CD Diff Strategies

***접근 권한**

GitHub Actions에는 EKS를 직접 변경할 수 있는 권한을 부여하지 않는다.

```bash
GitHub Actions
→ 제한된 Argo CD 조회·Diff 권한
→ Desired State와 Live State 비교
→ PR 댓글 작성

Argo CD
→ EKS 변경 권한
→ main Merge 후 실제 Sync
```

#### 최종 배포 흐름

```bash
GitOps PR
  ↓
YAML·Helm·Schema·정책 검사
  ↓
main ↔ PR Desired Manifest 비교
  ↓
PR Desired Manifest ↔ EKS Live State 비교
  ↓
변경 결과를 PR Bot 댓글로 출력
  ↓
사람이 변경 내용 검토
  ↓
main Merge
  ↓
Argo CD Auto Sync
  ↓
EKS 반영
```

Live Diff는 Terraform Plan처럼 적용 전 변경사항을 확인하기 위한 단계이며, 실제 리소스를 변경하지 않는다. EKS 반영은 기존 설계대로 `main`을 감시하는 Argo CD만 수행한다.
