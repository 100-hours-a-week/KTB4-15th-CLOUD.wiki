# V2 ECS Dev CI/CD 설계 — Terraform 템플릿 + GitHub Actions 배포

- 대상: dev V2 (`lookddak-dev-v2` 클러스터), prod V2는 같은 패턴으로 이후 적용
- 레포: `KTB4-15th-FE`·`BE`·`AI`·`Crawler`

---

## 1. 결정 사항

| 항목 | 결정 |
|---|---|
| Task Definition 설정 | **Terraform이 템플릿(JSON)을 만든다.** Role·SSM·SQS·로그·CPU/메모리는 모두 Terraform output 참조 |
| Task Definition revision | **CI가 등록한다.** 템플릿 + 이번 빌드의 이미지 digest |
| 이미지 지정 | digest만 사용. 태그 덮어쓰기 없음 (ECR `IMMUTABLE` 유지) |
| 배포 도구 | 앱 레포 GitHub Actions |
| ECS Service | Terraform 관리, `ignore_changes = [task_definition, desired_count]` |

### 왜 이 방식인가

- Terraform state에 Task Definition 리소스가 없으므로 배포가 몇 번 일어나도 plan에 차이가 생기지 않는다
- 레포와 실제의 차이는 이미지 digest 하나뿐이고, 이는 의도된 차이다 (이미지의 기준은 ECR·ECS 배포 이력·Actions 실행 기록)
- 매 배포가 템플릿 기준으로 새 revision을 만들므로, 레포에서 바꾼 설정이 다음 배포에 반드시 반영된다

### 제외한 방식

| 방식 | 제외 이유 |
|---|---|
| Terraform `aws_ecs_task_definition` 직접 관리 | CI 배포 후 매 plan마다 Task Definition 교체 차이 발생 (image만 무시 불가) |
| 앱 레포 JSON | 인프라 값이 3레포 × 2환경에 흩어지고, 인프라 변경마다 레포별 PR 필요 |
| GitOps (digest를 인프라 레포에 커밋) | 배포마다 인프라 레포 커밋·apply 필요, 무거움 |

---

## 3. Terraform 변경

### 3-1. 템플릿 저장소: S3

| 후보 | 판단 |
|---|---|
| SSM Parameter Standard | 4KB 제한. 현재 fastapi 3.9KB라 곧 넘음 → 제외 |
| SSM Parameter Advanced | 8KB, 파라미터당 월 과금 |
| **S3 객체** | 크기 제한 없음, 버전 관리로 템플릿 변경 이력 보존 → **채택** |

```yaml
Bucket:        lookddak-ecs-taskdef-686496667254-ap-northeast-2   (dev·prod 공용, 키로 구분)
Key:           dev/v2/{nextjs,spring,fastapi,crawler}.json
               prod/v2/{...}.json
Versioning:    Enabled
Encryption:    SSE-S3
Public access: 모두 차단
Bucket policy: TLS 강제
접근:          dev deploy Role은 dev/v2/<자기 서비스>.json 읽기만
```

### 3-3. Circuit Breaker 설정

```hcl
deployment_circuit_breaker {
  enable   = true
  rollback = true
}
deployment_minimum_healthy_percent = 100
deployment_maximum_percent         = 200
```


## 4. CI 흐름 (dev)


```
develop push
  └─ dev-build ────── dev-v2-deploy   (V2: 신규)
                      1. deploy Role 인증 (OIDC)
                      2. digest 조회: ecr describe-images --image-ids imageTag=<sha7>
                      3. 템플릿 다운로드: s3 cp s3://.../dev/v2/<svc>.json
                      4. __DIGEST__ → sha256:... 치환, 치환 결과 검증 (__DIGEST__ 잔존 시 실패)
                      5. aws-actions/amazon-ecs-deploy-task-definition
                           task-definition: 4의 파일, cluster, service
                           wait-for-service-stability: true, wait-for-minutes: 15
                      6. 배포 결과 확인: PRIMARY 배포의 taskDefinition = 5에서 등록한 ARN
                         이고 rolloutState = COMPLETED일 때만 성공 (아니면 실패)
                      7. Step Summary: 태그, digest, 요청 revision, 실제 revision, 롤백 여부, 템플릿 S3 버전
```

- 등록·서비스 갱신·안정화 대기는 AWS 공식 액션 하나로 처리한다 (직접 스크립트 최소화)
- 6번이 필요한 이유 (추정, CI PR에서 실패 이미지로 검증): circuit breaker가 롤백을 끝내면 서비스는 배포 1개·running = desired가 되어
  `services-stable` 대기가 성공으로 끝날 수 있다. 실제로는 이전 revision이 떠 있는데 CI가 성공하는 상황을 막는다
- `concurrency`: 기존 레포별 그룹(`lookddak-be-dev`)을 그대로 써서 같은 서비스 배포가 겹치지 않게 한다
- 롤백: 기존 `workflow_dispatch`(이미지 태그 입력)가 V2 job에도 같은 태그로 동작 → 그 태그의 digest + **현재 템플릿**으로 재배포
