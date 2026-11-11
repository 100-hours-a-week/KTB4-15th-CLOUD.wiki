## 1. 작업 순서
 
### 1단계 — 운영 클러스터 기반
 
| 순서 | 저장소 | PR 단위 | 주요 작업 | 완료 기준 |
| --- | --- | --- | --- | --- |
| 1 | Cloud | Prod V3 Terraform 실행 경계 구성 | 신규 Prod V3 리소스의 State·Backend·CI 실행 범위를 결정합니다. 기존 리소스는 이동하지 않고 신규 Prod V3만 별도 State로 둘 수 있는지 검토합니다. | Dev 변경 없이 Prod V3 Plan만 독립 실행 가능 |
| 2 | Cloud | Prod V3 Network·EKS Control Plane | 기존 Prod VPC를 활용해 Private Subnet, EKS, Access Entry, Cluster SG, Control Plane Logging을 구성합니다. | EKS API 접근 가능, 기존 V1·V2 리소스 변경 없음 |
| 3 | Cloud | System Node Group·EKS Add-ons | CoreDNS·Cilium 운영에 필요한 On-Demand System Node Group과 EKS Add-on을 구성합니다. | System Node가 Multi-AZ로 Ready, CoreDNS 정상 |
| 4 | Cloud | Karpenter·Controller IAM 기반 | Karpenter Node Role·Controller IRSA, ALB Controller, cert-manager, Cilium Operator IAM을 구성하고 EC2·ENI Quota를 점검합니다. | 각 ServiceAccount가 최소 권한 Role 사용 가능 |
| 5 | GitOps | Prod Argo CD Bootstrap | Prod AppProject, Application 구조, Namespace, Repository 경로와 Auto Sync 정책을 구성합니다. | Prod Application이 빈 상태로 `Synced/Healthy` |
| 6 | GitOps | Prod 플랫폼 Controller 설치 | Cilium, Karpenter, Istio Ambient, ztunnel, Istio Gateway, AWS LB Controller, cert-manager를 설치합니다. | 모든 Controller Ready, Application Node 자동 생성 가능 |
 
### 2단계 — 운영 데이터와 권한
 
| 순서 | 저장소 | PR 단위 | 주요 작업 | 완료 기준 |
| --- | --- | --- | --- | --- |
| 0 | BE·AI·Crawler·Cloud 조회 | 사전 호환성 검증 | V2/V3 메시지 형식, Webhook·SSE 흐름, S3 Key, DB Schema, Queue 환경변수, Worker 이미지 호환성 확인 | 어느 환경의 Worker가 메시지를 가져가도 동일한 DB·S3 결과를 만들고, SSE 유실 시 재조회로 복구 가능 |
| 1 | Cloud | **Prod V3 공용 Database 접근 기반** | 기존 Prod MySQL·PostgreSQL 조회, 기존 DB·Table 재사용, V3 전용 계정 생성, EKS→RDS SG 연결, V3 Parameter Store 경로 구성, 계정 Bootstrap 문서화 | V3 계정으로 기존 DB 접근 성공, V2 계정·리소스 변경 없음, Dev/V2 Terraform 변경 없음 |
| 2 | Cloud | **Prod 공용 Queue·S3 연결 및 워크로드 IRSA** | 기존 Prod SQS·DLQ·S3 조회, V3 Parameter 경로 구성, 워크로드별 SSM·SQS·S3·KMS 최소 권한 IRSA, V2/V3 로그 구분과 Auto Scaling 충돌 기준 문서화 | 기존 Queue·S3를 V3에서 사용 가능, 워크로드 간 교차 권한 없음, 기존 V2 IAM 변경 없음 |
| 3 | Cloud | **공용 Prod 데이터 보호 보정** — 조건부 | RDS PITR·Backup Retention, SQS DLQ·보존 기간·암호화, S3 Versioning·암호화·Lifecycle, KMS·복구 절차 보강 | 부족한 보호 설정만 보완하고 V1·V2 영향 검토 완료. 현재 설정이 충분하면 PR 생략 |
| 4 | GitOps | **Prod Redis Pod 구축** | Dev와 같은 Kubernetes Redis 구성에 Prod 인증·TLS·PVC·PDB·백업·AZ 장애 대응 추가 | Redis가 EKS 내부 허용 경로에서만 접근 가능하고 재시작·복구 검증 완료 |
 
### 3단계 — 네트워크와 검증 진입점
 
| 순서 | 저장소 | PR 단위 | 주요 작업 | 완료 기준 |
| --- | --- | --- | --- | --- |
| 1 | GitOps | Prod 기본 NetworkPolicy | Namespace별 Default Deny, DNS, DB, Redis, SQS, S3, 외부 API egress 정책을 구성합니다. 네트워크 담당자 리뷰를 받습니다. | 허용된 통신만 성공, 불필요한 통신 차단 |
| 2 | GitOps | Prod Gateway·Route 구성 | Istio Gateway, HTTPRoute, SSE Timeout, 내부 Service Routing을 구성합니다. | NLB가 생성되고 내부 요청 라우팅 성공 |
| 3 | Cloud | 운영 검증용 Edge 구성 | 운영 주 도메인 대신 임시 검증 도메인의 CloudFront·WAF·인증서·Route53을 연결합니다. | 검증 도메인으로만 Prod EKS 접근 가능 |
 
## 4단계 — 전체 워크로드 배포 및 통합 검증
 
| 순서 | 저장소 | PR 단위 | 주요 작업 | 완료 기준 |
| --- | --- | --- | --- | --- |
| 1 | GitOps | Prod Web 도메인 배포 | `web-bff`, Service, Probe, PDB, Multi-AZ, NetworkPolicy, 운영 Parameter를 구성합니다. | Pod 2개 Ready, 검증 도메인 화면 진입 |
| 2 | GitOps | Prod Identity 도메인 배포 | `identity-api`, `body-image-validator`, DB·S3·외부 AI 연결을 구성합니다. | 로그인·회원·이미지 검증 성공 |
| 3 | GitOps | Prod Commerce 도메인 배포 | `commerce-api`, `price-crawler-apply`, `price-crawler-deliver`를 구성합니다. | 상품·찜·랭킹, 수동 Crawler Job 성공 |
| 4 | GitOps | Prod Chat 도메인 배포 | `chat-api`, `chat-ai`, Redis, SSE, 외부 AI 연결을 구성합니다. | 채팅·SSE·Redis 재연결 정상 |
| 5 | GitOps | Prod Fitting 도메인 배포 | `fitting-api`, `fitting-worker`, `vton-orchestrator`, S3·SQS·Webhook을 구성합니다. | VTON 전체 Queue·Webhook 흐름 성공 |
| 6 | GitOps | 전체 워크로드 통합 보정 | Service 통신, AZ 분산, PDB, 재시작, 종료 유예, CSI·IRSA를 통합 검증합니다. | 모든 Application `Synced/Healthy`, 핵심 E2E 성공 |
 
설정 준비는 한 묶음으로 하되 Web → Identity·Commerce → Chat·Fitting 순으로 검증한다.
 
## 6단계 — 운영 이미지 승격 파이프라인
 
| 순서 | 저장소 | PR 단위 | 주요 작업 | 완료 기준 |
| --- | --- | --- | --- | --- |
| 1 | GitOps | Prod 이미지 승격 중앙 워크플로 | Dev에서 검증된 digest를 Prod `images.yaml`로 승격하는 PR을 만듭니다. 자동 Merge는 금지합니다. | 승인된 PR만 Prod digest 변경 가능 |
| 2 | FE | FE Prod 승격 연결 | FE main 또는 수동 승격 이벤트가 GitOps Prod PR을 요청하도록 구성합니다. | `web-bff`만 동일 digest로 갱신 |
| 3 | BE | BE Prod 승격 연결 | BE 이미지가 5개 Spring 워크로드에 미치는 영향을 PR 본문에 기록합니다. | 5개 Deployment Rolling Update |
| 4 | AI | AI Prod 승격 연결 | AI 이미지가 `chat-ai`, `body-image-validator`, `vton-orchestrator`에 반영되도록 구성합니다. | 세 워크로드 Ready 및 기능 정상 |
| 5 | Crawler | Crawler Prod 승격 연결 | Crawler digest를 두 CronJob의 Job Template에 반영합니다. | 다음 Job 및 수동 Job에서 새 이미지 사용 |
| 6 | GitOps | Prod 배포 실패 알림·복구 Runbook | Prod Sync·Health 실패 알림과 이전 digest Git Revert 절차를 문서화합니다. 자동 Revert는 아직 적용하지 않습니다. | 실패 알림과 수동 복구 리허설 성공 |
 
## 7단계 — 실제 도메인 전환 및 안정화
 
- 도메인 전환
- **정적 파일 CDN Caching 적용하기**