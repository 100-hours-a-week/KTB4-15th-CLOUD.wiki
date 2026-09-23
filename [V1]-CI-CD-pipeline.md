<details><summary><h1>1. CI pipeline</h1></summary>

## **1. FE Workflow**

- FE는 Next.js SSR을 사용하며, 최종 배포는 ECR에 push된 Docker 이미지를 ECS/EC2 환경에서 실행하는 방식
- 기존처럼 GitHub Actions Runner의 Node 환경에서만 빌드하면, CI에서 사용하는 Node 버전과 Dockerfile 내부 Node 버전이 달라질 수 있다. 이 경우 “CI는 통과했지만 배포된 컨테이너에서는 실행되지 않는 문제”가 발생할 수 있다. 따라서 FE도 BE/AI와 동일하게 Docker 기반 빌드로 검증한다.

### **Steps**

1. 소스코드 다운로드
2. Docker Buildx 구성
3. Docker 컨테이너 기반 빌드
4. builder stage에서 타입 검사, 린트, Next.js 빌드 수행
- FE Workflow
    
    ```yaml
    name: Lookddack Frontend CI
    
    on:
      pull_request:
        branches: [ "develop", "main" ]
    
    concurrency:
      group: fe-ci-${{ github.head_ref }}
      cancel-in-progress: true
    
    jobs:
      test-and-build:
        name: Frontend CI Pipeline (Docker)
        runs-on: ubuntu-24.04-arm
        timeout-minutes: 15
    
        steps:
          - name: Checkout code
            uses: actions/checkout@v4
    
          - name: Set up Docker Buildx
            uses: docker/setup-buildx-action@v3
    
          - name: Build and Test in Docker
            uses: docker/build-push-action@v5
            with:
              context: .
              target: builder
              push: false
              cache-from: type=gha
              cache-to: type=gha,mode=max
    ```
    

### **FE Dockerfile 기준**

Dockerfile의 `builder` stage에는 다음 흐름이 포함되어야 한다.

```
FROM node:24 AS builder

WORKDIR /app

COPY package.json pnpm-lock.yaml ./
RUN corepack enable && pnpm install --frozen-lockfile

COPY . .

RUN pnpm lint
RUN pnpm exec tsc --noEmit
RUN pnpm build
```

`lint`, `tsc --noEmit`, `next build` 중 하나라도 실패하면 Docker build 자체가 실패하고, CI도 실패한다.

#### **`output: 'standalone'` 설정**

Next.js를 Docker로 배포할 때 앱과 `node_modules` 전체를 이미지에 넣으면 이미지가 매우 커질 수 있다. 특히 Next.js, React, 빌드 도구, TypeScript, ESLint, 각종 dev dependency까지 최종 이미지에 섞이면 이미지 크기가 불필요하게 커진다.

Next.js의 `output: 'standalone'`은 빌드 시 실제 실행에 필요한 파일만 추적하여 `.next/standalone` 폴더를 생성한다.

공식 문서:

- https://nextjs.org/docs/app/api-reference/config/next-config-js/output
- https://docs.docker.com/guides/nextjs/

`next.config.js` 또는 `next.config.ts`에 다음 설정을 추가한다.

```
const nextConfig = {
  output: 'standalone',
};

module.exports = nextConfig;
```

단, `output: 'standalone'`은 서버 실행에 필요한 파일은 모아주지만, 다음 두 디렉터리는 기본으로 함께 복사하지 않는다.

```
public/
.next/static
```

따라서 runtime stage에서 아래 내용을 추가한다.

```
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public
```

standalone output은 보통 `next start`가 아니라 다음 방식으로 실행한다.

```
CMD ["node", "server.js"]
```

---

## **2. BE Workflow**

BE는 Spring Boot 기반 서버이며, CI에서도 Docker 기반 빌드로 검증한다.

Runner의 JDK 환경으로 빌드하고 CD에서 Dockerfile로 이미지를 다시 빌드하면, CI와 CD의 빌드 환경이 달라질 수 있다. 이 경우 JDK 버전, Gradle 설정, OS 패키지 차이로 인해 CI는 통과했지만 배포 이미지 빌드에서 실패할 수 있다.

따라서 BE는 Dockerfile의 멀티 스테이지 빌드 구조를 사용하고, CI에서는 `builder` stage까지 빌드하여 테스트와 컴파일을 검증한다.

### **Steps**

1. 소스코드 다운로드
2. Docker Buildx 구성
3. Docker 컨테이너 기반 빌드
4. builder stage에서 Gradle 테스트 및 빌드 수행
- BE Workflow
    
    ```yaml
    name: Lookddack BE CI
    
    on:
      pull_request:
        branches: [ "develop", "main" ]
    
    concurrency:
      group: be-ci-${{ github.head_ref }}
      cancel-in-progress: true
    
    jobs:
      test-and-build:
        name: Backend CI Pipeline (Docker)
        runs-on: ubuntu-24.04-arm
        timeout-minutes: 15
    
        steps:
          - name: Checkout code
            uses: actions/checkout@v4
    
          - name: Set up Docker Buildx
            uses: docker/setup-buildx-action@v3
    
          - name: Build and Test in Docker
            uses: docker/build-push-action@v5
            with:
              context: .
              target: builder
              push: false
              cache-from: type=gha
              cache-to: type=gha,mode=max
    ```
    

---

## **3. AI Workflow**

AI 서버도 FE/BE와 동일하게 Docker 기반 빌드로 검증한다.

Python 의존성, 시스템 패키지, 런타임 환경이 Runner와 Docker 이미지에서 달라질 수 있으므로, CI에서 최종 배포 이미지와 동일한 Dockerfile 흐름을 검증한다.

### **Steps**

1. 소스코드 다운로드
2. Docker Buildx 구성
3. Docker 컨테이너 기반 빌드
4. builder stage에서 의존성 설치, 코드 검사, 테스트 수행
- AI Workflow
    
    ```yaml
    name: Lookddack AI CI
    
    on:
      pull_request:
        branches: [ "develop", "main" ]
    
    concurrency:
      group: ai-ci-${{ github.head_ref }}
      cancel-in-progress: true
    
    jobs:
      test-and-build:
        name: AI Backend CI Pipeline
        runs-on: ubuntu-24.04-arm
        timeout-minutes: 15
    
        steps:
          - name: Checkout code
            uses: actions/checkout@v4
    
          - name: Set up Docker Buildx
            uses: docker/setup-buildx-action@v3
    
          - name: Build and Test in Docker
            uses: docker/build-push-action@v5
            with:
              context: .
              target: test
              push: false
              cache-from: type=gha
              cache-to: type=gha,mode=max
    ```
    

#### **`concurrency`를 사용하는 이유**

PR에 커밋을 연달아 push하면 이전 실행 결과는 의미가 없어지는 경우가 많다.

`cancel-in-progress: true`를 설정하면 같은 브랜치에서 새 CI가 시작될 때 이전 실행을 자동 취소한다.

이를 통해 GitHub Actions 실행 시간을 줄이고, 불필요한 중복 빌드를 방지한다.

---

## **4. Crawler Workflow**

크롤러는 계속 실행되는 서버가 아니라, 정해진 시간에 실행되어 데이터를 수집하고 종료되는 배치 작업이다.

| 구분 | FE / BE / AI | Crawler |
| --- | --- | --- |
| 실행 형태 | 계속 실행되는 서버 | 실행 후 종료되는 배치 |
| 실행 환경 | EC2 컨테이너 | ECS Fargate |
| 성공 판단 | 서버 기동·healthcheck | 프로세스 종료 코드 |
| 배포 방식 | 이미지 태그 교체 | 이미지 태그 교체·태스크 정의 등록 |
| 주요 실패 | 빌드·서버 기동 실패 | JSON 변경·검증 실패·DB 저장 실패 |

```
Python crawler
  ↓
BFF API 호출
  ↓
JSON 응답 수신
  ↓
응답 구조와 필수 필드 검증
  ↓
상품 데이터 변환·저장
```

현재는 크롤러 코드와 JSON 파싱 테스트가 아직 구현되지 않은 상태다.
따라서 지금 CI의 목적은 다음으로 제한한다.

> ”현재 Dockerfile을 사용해
최종 runtime 이미지를 정상적으로 빌드할 수 있는가?”
> 

### **CI와 CD의 역할 분리**

| 검증 항목 | 담당 |
| --- | --- |
| Dockerfile 문법과 최종 이미지 빌드 | CI |
| Python 운영 의존성 설치 | CI |
| JSON fixture 기반 파싱 테스트 | 추후 CI에 추가 |
| 실제 BFF API 응답 검증 | 운영 크롤러 |
| ECR 이미지 push | CD |
| Fargate Task Definition 등록 | CD |
| Fargate Task 기동 | CD |
| Task Role 권한 | CD |
| 외부 API 네트워크 접근 | CD |
| 운영 DB 연결 | CD |
| 제한된 메모리 안에서 작업 완료 | CD·운영 |

### **Crawler CI 흐름**

```
1. 크롤러 코드 checkout
2. Docker Buildx 설정
3. builder stage 실행
4. Python 운영 의존성 설치
5. runtime stage 생성
6. 최종 이미지 빌드 성공 여부 확인
```

- Crawler Workflow
    
    ```yaml
    name: LookDDak Crawler CI
    
    on:
      pull_request:
        branches: ["main"]
    
    # CI는 저장소 코드를 읽기만 한다.
    permissions:
      contents: read
    
    # 같은 브랜치에 새로운 commit이 올라오면
    # 이전에 실행 중이던 CI를 취소한다.
    concurrency:
      group: crawler-ci-${{ github.head_ref }}
      cancel-in-progress: true
    
    jobs:
      build:
        name: Build Crawler Image
        runs-on: ubuntu-24.04
        timeout-minutes: 20
    
        steps:
          # PR의 소스 코드를 GitHub Runner로 가져온다.
          - name: Checkout code
            uses: actions/checkout@v7
            with:
              persist-credentials: false
    
          # BuildKit 캐시를 사용할 수 있도록
          # Docker Buildx 빌더를 준비한다.
          - name: Set up Docker Buildx
            uses: docker/setup-buildx-action@v4
    
          # Dockerfile의 builder와 runtime 단계를 끝까지 빌드한다.
          # PR CI이므로 ECR에는 이미지를 push하지 않는다.
          - name: Build runtime image
            uses: docker/build-push-action@v7
            with:
              context: .
              push: false
              build-args: |
                GIT_SHA=${{ github.sha }}
              tags: lookddak-crawler:ci
              cache-from: type=gha
              cache-to: type=gha,mode=max
    ```
</details>

<details><summary><h1>2. CD pipeline</h1></summary>

## 1. 기본 구조

1. **중단 배포(in-place recreate)**: 기존 컨테이너를 내리고 새 컨테이너를 올리는 방식
2. **GitHub OIDC 인증**: GitHub에 AWS 장기 키를 저장하지 않음 
3. **SSM으로 EC2 접속**: SSH·22번 포트 없음
4. **이미지는 컨테이너 교체 전에 미리 받기**: pull 시간을 다운타임에서 빼는 방향
5. **실패하면 직전 버전으로 되돌리기**

### 1-1. 설계 문서와 달라지는 부분

1. compose 기반 배포 스크립트로 변경 — *설계는 `docker run`
2. 헬스체크는 compose의 헬스체크로 통일
3. Nginx가 컨테이너가 새로 뜰 경우에 네트워크 안의 IP가 달라져 Nginx가 이전 컨테이너를 바라보는 상황이 발생할 수 있음
    - **nginx.conf에서 도커 DNS를 매번 조회하게 설정**
4. 배포 스크립트
    - `get-command-invocation`을 반복 조회해 최대 15분(실측 필요)처럼 충분한 시간 동안 실제 성공·실패 상태를 확인하도록 변경
        - EC2에서 실행 중인 배포 명령의 현재 상태를 물어보는 명령
    - 같은 저장소의 중복 배포는 GitHub Actions의 `concurrency`로 막음
    - 서로 다른 BE·AI 저장소가 같은 EC2 Compose를 동시에 조작하는 문제는 EC2의 `flock`으로 방지
    - SSM 실행 타임아웃도 별도로 설정해 배포 스크립트가 무한정 실행되지 않도록 제한
5. image tag — Git SHA 7자리
6. 시크릿 조회 — 애플리케이션이 시작할 때 직접 Parameter Store를 조회
7. IMDS hop limit 2 — 컨테이너 안의 Spring이 EC2 인스턴스 역할로 AWS에 인증하려면 인스턴스 메타데이터(IMDS)에서 자격증명을 받아야 함
    - 그런데 IMDSv2 토큰 응답의 hop 제한은 기본값이 1이라서, 추가 네트워크 hop을 넘을 수 없습니다.
    - 도커 브리지 네트워크에서는 기본값 1 때문에 컨테이너가 토큰 응답을 받지 못할 수 있음
        
        ```yaml
        Spring 컨테이너
            ↑
        Docker 가상 네트워크와 veth
            ↑
        EC2 호스트
            ↑
        IMDS
        ```
        
    - AWS도 컨테이너 환경에서 IMDSv2를 필수로 쓰면 hop 제한을 2로 권장
    - **EC2 인스턴스 또는 Launch Template의 Metadata options**에 설정

## BE workflow

BE 신규 배포는 사람이 Actions 버튼을 누르는 방식이 아니라, **BE 레포의 main 브랜치가 갱신되면 자동으로 실행**한다. PR을 main에 merge하는 경우도 결과적으로 main에 push가 발생하므로 자동 배포 대상이다.

수동 실행인 workflow_dispatch는 신규 배포에 사용하지 않는다. 이미 ECR에 있는 7자리 SHA 태그로 되돌리는 **운영 롤백 전용 진입점**으로만 남긴다.

| 이벤트 | 목적 | 빌드 | 배포 태그 |
| --- | --- | --- | --- |
| push to main | 신규 버전 자동 배포 | 실행 | 해당 main 커밋의 SHA 7자리 |
| workflow_dispatch | 기존 이미지로 수동 롤백 | 생략 | 운영자가 입력한 SHA 7자리 |

```
개발자가 PR을 main에 merge
  ↓
main push 이벤트가 BE CD를 자동 실행
  ↓
Dockerfile 빌드와 테스트
  ↓ 성공한 경우에만
Git SHA 7자리로 ECR push
  ↓
OIDC deploy role로 AWS 인증
  ↓
ECR 이미지 존재 확인
  ↓
SSM으로 EC2 deploy.sh 실행
  ↓
EC2 flock 획득
  ↓
새 이미지와 롤백 이미지 미리 pull
  ↓
.env의 BACKEND_IMAGE_TAG 교체
  ↓
Spring 컨테이너만 recreate
  ↓
Compose healthcheck + Nginx 경유 smoke
  ├─ 성공: 배포 완료
  └─ 실패: 직전 이미지로 Spring 롤백
```

```yaml

name: BE CD

run-name: >-
  ${{ github.event_name == 'push'
      && format('BE auto deploy - {0}', github.sha)
      || format('BE rollback - {0}', inputs.image_tag) }}

on:
  # main이 갱신되면 자동 배포 (develop→main 머지, hotfix→main 머지 모두 포함)
  push:
    branches: ["main"]
    # 문서만 바뀐 커밋으로 다운타임을 만들지 않는다.
    # CD는 필수 상태 체크가 아니므로 경로 필터를 써도 머지가 막히지 않는다.
    paths-ignore:
      - "**.md"
      - "docs/**"
      - ".github/ISSUE_TEMPLATE/**"

  # 수동 실행은 이미 ECR에 존재하는 이미지로 롤백할 때만 사용한다.
  workflow_dispatch:
    inputs:
      image_tag:
        description: "롤백할 ECR 이미지 태그(7자리 SHA)"
        required: true
        type: string
      reason:
        description: "롤백 사유"
        required: true
        type: string

# 기본 권한을 모두 닫고 job별로 필요한 권한만 연다.
permissions: {}

# 같은 BE 레포의 배포가 겹치지 않게 한다.
# 다른 레포인 AI 배포와의 충돌은 EC2 deploy.sh의 flock이 막는다.
concurrency:
  group: lookddak-be-production
  cancel-in-progress: false

env:
  AWS_REGION: ap-northeast-2
  ECR_REPOSITORY: lookddak-spring
  SERVICE_KEY: be
  SSM_EXEC_TIMEOUT: "780" # EC2 배포 스크립트 실행 제한: 13분
  POLL_TIMEOUT: "900"     # GitHub의 SSM 결과 대기 제한: 15분

jobs:
  # main push일 때만 새 이미지를 빌드하고 ECR에 push한다.
  # workflow_dispatch는 기존 이미지 롤백이므로 이 job을 건너뛴다.
  build-and-push:
    if: ${{ github.event_name == 'push' }}
    runs-on: ubuntu-24.04-arm
    timeout-minutes: 25
    environment: production
    permissions:
      id-token: write
      contents: read
    outputs:
      tag: ${{ steps.vars.outputs.tag }}

    steps:
      - name: Guard - feature/cd 브랜치 확인
        if: ${{ github.ref != 'refs/heads/main' }}
        run: |
          echo "main 브랜치만 자동 배포할 수 있습니다. 현재 ref: ${GITHUB_REF}"
          exit 1

      - name: Checkout
        uses: actions/checkout@v4

      - name: 이미지 태그 결정
        id: vars
        run: echo "tag=${GITHUB_SHA::7}" >> "$GITHUB_OUTPUT"

      - name: AWS 인증 - build role
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.BE_BUILD_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: ECR 로그인
        id: ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Buildx 준비
        uses: docker/setup-buildx-action@v3

      # Dockerfile의 builder 단계가 테스트를 실행한다는 전제다.
      # 테스트가 실패하면 이미지 push와 이후 deploy job이 실행되지 않는다.
      - name: 빌드 및 ECR push
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ${{ steps.ecr.outputs.registry }}/${{ env.ECR_REPOSITORY }}:${{ steps.vars.outputs.tag }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    needs: build-and-push
    if: >-
      ${{
        always() &&
        (
          (github.event_name == 'push' && needs.build-and-push.result == 'success') ||
          github.event_name == 'workflow_dispatch'
        )
      }}
    runs-on: ubuntu-24.04
    timeout-minutes: 20
    environment: production
    permissions:
      id-token: write
      contents: read

    steps:
      - name: Guard - feature/cd 브랜치 확인
        if: ${{ github.ref != 'refs/heads/feature/cd' }}
        run: |
          echo "feature/cd 브랜치의 워크플로만 운영에 배포할 수 있습니다. 현재 ref: ${GITHUB_REF}"
          exit 1

      - name: 배포 태그와 사유 확정
        id: deploy_meta
        env:
          EVENT_NAME: ${{ github.event_name }}
          INPUT_TAG: ${{ inputs.image_tag }}
          INPUT_REASON: ${{ inputs.reason }}
          BUILT_TAG: ${{ needs.build-and-push.outputs.tag }}
        run: |
          if [[ "$EVENT_NAME" == "push" ]]; then
            TAG="$BUILT_TAG"
            REASON="main push by ${GITHUB_ACTOR}"
          else
            TAG="$INPUT_TAG"
            REASON="$INPUT_REASON"
          fi

          if [[ ! "$TAG" =~ ^[0-9a-f]{7}$ ]]; then
            echo "태그 형식이 잘못되었습니다: '$TAG' (7자리 소문자 SHA 필요)"
            exit 1
          fi

          echo "tag=$TAG" >> "$GITHUB_OUTPUT"
          echo "reason=$REASON" >> "$GITHUB_OUTPUT"

      - name: AWS 인증 - deploy role
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.BE_DEPLOY_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      # 존재하지 않는 롤백 태그나 push 실패를 EC2 작업 전에 차단한다.
      - name: ECR 이미지 존재 확인
        env:
          TAG: ${{ steps.deploy_meta.outputs.tag }}
        run: |
          aws ecr describe-images \
            --repository-name "$ECR_REPOSITORY" \
            --image-ids imageTag="$TAG" > /dev/null \
          || { echo "ECR에 ${ECR_REPOSITORY}:${TAG} 이미지가 없습니다."; exit 1; }

      - name: SSM으로 배포 요청
        id: send
        env:
          TAG: ${{ steps.deploy_meta.outputs.tag }}
          INSTANCE_ID: ${{ vars.EC2_INSTANCE_ID }}
        run: |
          PARAMS=$(jq -nc \
            --arg cmd "/opt/lookddak/scripts/deploy.sh ${SERVICE_KEY} ${TAG} ${GITHUB_RUN_ID}" \
            --arg timeout "$SSM_EXEC_TIMEOUT" \
            '{commands: [$cmd], executionTimeout: [$timeout]}')

          COMMAND_ID=$(aws ssm send-command \
            --instance-ids "$INSTANCE_ID" \
            --document-name "AWS-RunShellScript" \
            --comment "${SERVICE_KEY}-cd ${TAG} run ${GITHUB_RUN_ID}" \
            --timeout-seconds 60 \
            --parameters "$PARAMS" \
            --cloud-watch-output-config "CloudWatchOutputEnabled=true,CloudWatchLogGroupName=/lookddak/deploy" \
            --query "Command.CommandId" --output text)

          echo "command_id=$COMMAND_ID" >> "$GITHUB_OUTPUT"

      - name: 배포 결과 폴링
        env:
          COMMAND_ID: ${{ steps.send.outputs.command_id }}
          INSTANCE_ID: ${{ vars.EC2_INSTANCE_ID }}
          TAG: ${{ steps.deploy_meta.outputs.tag }}
          REASON: ${{ steps.deploy_meta.outputs.reason }}
        run: |
          DEADLINE=$(( $(date +%s) + POLL_TIMEOUT ))
          STATUS="Pending"
          while [ "$(date +%s)" -lt "$DEADLINE" ]; do
            STATUS=$(aws ssm get-command-invocation \
              --command-id "$COMMAND_ID" --instance-id "$INSTANCE_ID" \
              --query "Status" --output text 2>/dev/null || echo "NotYet")
            echo "$(date '+%T') status=$STATUS"
            case "$STATUS" in
              Success|Failed|Cancelled|TimedOut) break ;;
              *) sleep 10 ;;
            esac
          done

          RESULT=$(aws ssm get-command-invocation \
            --command-id "$COMMAND_ID" --instance-id "$INSTANCE_ID" \
            --output json 2>/dev/null || echo '{}')
          CODE=$(echo "$RESULT" | jq -r '.ResponseCode // "unknown"')

          echo "----- EC2 스크립트 출력(끝부분) -----"
          echo "$RESULT" | jq -r '.StandardOutputContent // ""' | tail -n 60
          echo "$RESULT" | jq -r '.StandardErrorContent // ""' | tail -n 30

          {
            echo "### BE 배포 결과"
            echo "- 이벤트: ${GITHUB_EVENT_NAME}"
            echo "- 태그: \`${TAG}\`"
            echo "- 사유: ${REASON}"
            echo "- SSM 상태: ${STATUS} / 종료 코드: ${CODE}"
          } >> "$GITHUB_STEP_SUMMARY"

          case "$STATUS:$CODE" in
            Success:0) echo "배포 성공"; exit 0 ;;
            *:1)  echo "::error::새 버전 배포 실패 (서비스 미변경 또는 이전 버전 복구됨)"; exit 1 ;;
            *:2)  echo "::error::이전 버전 복구까지 실패! 즉시 수동 확인"; exit 1 ;;
            *:64) echo "::error::EC2 배포 설정 오류 (.env, compose, 명령 설치 상태 확인)"; exit 1 ;;
            *:75) echo "::error::다른 배포가 진행 중이라 시작하지 못함. 끝난 뒤 재실행"; exit 1 ;;
            *)    echo "::error::결과 확인 불가(status=$STATUS). CloudWatch /lookddak/deploy 확인"; exit 1 ;;
          esac

```

- push: 반드시 build-and-push를 통과한 현재 main 커밋만 배포한다.
- workflow_dispatch: 빌드는 건너뛰고 ECR에 이미 존재하는 태그만 배포한다.

최종 흐름

```yaml
main push
→ docker build
→ ./gradlew test
→ 테스트 성공
→ bootJar 및 runtime 이미지 생성
→ ECR push
→ EC2 배포
```

- Concuurency & flock
    
    GitHub concurrency는 같은 BE 저장소 안에서 두 배포가 동시에 실행되는 것을 막는다. 진행 중인 배포는 취소하지 않도록 cancel-in-progress: false를 사용한다.
    
    BE와 AI는 서로 다른 저장소이므로 GitHub concurrency 그룹을 공유하지 않는다. 두 workflow가 같은 EC2의 같은 .env와 Compose 프로젝트를 동시에 변경하는 문제는 EC2의 flock이 막는다.
    
    ```
    GitHub concurrency = 같은 BE 레포의 중복 실행 방지
    EC2 flock          = BE, AI, 클라우드 레포 전체의 동시 배포 방지
    ```
    

- build role과 deploy role 분리
    
    build job은 ECR push 권한만 필요하고 deploy job은 ECR 조회와 SSM 실행 권한만 필요하다. 두 역할을 나누면 한 역할의 자격증명이 오용되더라도 사용할 수 있는 AWS 작업이 제한된다.
    
    ```
    BE_BUILD_ROLE
      - ECR 로그인
      - lookddak-be 이미지 push
    
    BE_DEPLOY_ROLE
      - lookddak-be 이미지 조회
      - 지정 EC2에 SSM SendCommand
      - SSM GetCommandInvocation
    ```
    
    AWS trust policy는 BE 레포와 production environment에서 발급된 OIDC 토큰만 역할을 맡을 수 있게 제한한다.
    

## 배포 스크립트(BE/AI/FE)

```bash
GitHub Actions가 SSM으로 deploy.sh 실행
    ↓
입력값·EC2 환경 검사
    ↓
flock으로 다른 배포가 없는지 확인
    ↓
현재 배포된 이미지 태그 확인
    ↓
새 이미지와 롤백용 이미지를 미리 pull
    ↓
.env의 이미지 태그 변경
    ↓
해당 컨테이너만 재생성
    ↓
Compose healthcheck 확인
    ↓
Nginx 경유 smoke test까지 확인(BE/FE)
    ├─ 성공 → 배포 이력 기록·오래된 이미지 정리
    └─ 실패 → 직전 이미지로 롤백
                  ├─ 성공 → 서비스는 복구됐지만 배포는 실패
                  └─ 실패 → 즉시 수동 대응
```

```bash
#!/usr/bin/env bash
# 클라우드 레포: scripts/deploy.sh
# EC2 배치 경로: /opt/lookddak/scripts/deploy.sh
# 사용법: deploy.sh <fe|be|ai> <7자리 이미지 태그> [github_run_id]

# 종료 코드
#   0  : 배포 성공 또는 같은 정상 버전이 이미 실행 중
#   1  : 새 버전 배포 실패, 기존 서비스 미변경 또는 이전 버전 복구 성공
#   2  : 이전 버전 복구까지 실패
#   64 : 입력값 또는 EC2 배포 설정 오류
#   75 : 다른 배포가 잠금을 사용 중
set -Eeuo pipefail

SERVICE_KEY="${1:-}"
NEW_TAG="${2:-}"
RUN_ID="${3:-manual}"

readonly APP_DIR="/opt/lookddak"
readonly ENV_FILE="${APP_DIR}/.env"
readonly LOCK_FILE="/var/lock/lookddak-deploy.lock"
readonly HISTORY_FILE="${APP_DIR}/deploy-history.log"
readonly AWS_REGION="ap-northeast-2"

readonly LOCK_WAIT=60
readonly WAIT_TIMEOUT=150
readonly SMOKE_RETRIES=10
readonly SMOKE_INTERVAL=3

log() {
  echo "[$(date '+%F %T')] [${SERVICE_KEY:-?}] $*"
}

trap 'log "예기치 않은 오류로 중단 (line ${LINENO})"' ERR

usage() {
  echo "usage: deploy.sh <fe|be|ai> <7-char-tag> [run_id]"
}

fail_config() {
  log "$1"
  exit 64
}

require_command() {
  command -v "$1" >/dev/null 2>&1 || fail_config "필수 명령이 없습니다: $1"
}

# 1. 입력값과 실행 도구 확인
case "$SERVICE_KEY" in
  fe)
    COMPOSE_SERVICE="nextjs"
    TAG_VAR="NEXTJS_IMAGE_TAG"
    ECR_REPO="lookddak-nextjs"
    # Nginx의 기본 FE 라우팅을 거쳐 Next.js health endpoint까지 확인한다.
    SMOKE_PATH="/health"
    ;;
  be)
    COMPOSE_SERVICE="spring"
    TAG_VAR="SPRING_IMAGE_TAG"
    ECR_REPO="lookddak-spring"
    SMOKE_PATH="/api/health"
    ;;
  ai)
    COMPOSE_SERVICE="fastapi"
    TAG_VAR="FASTAPI_IMAGE_TAG"
    ECR_REPO="lookddak-fastapi"
    # AI는 Nginx로 외부 공개하지 않으므로 Compose healthcheck까지만 확인한다.
    SMOKE_PATH=""
    ;;
  *)
    usage
    exit 64
    ;;
esac

if [[ ! "$NEW_TAG" =~ ^[0-9a-f]{7}$ ]]; then
  echo "잘못된 이미지 태그: '$NEW_TAG'"
  exit 64
fi

for command_name in aws docker flock grep cut mktemp xargs; do
  require_command "$command_name"
done

# 외부 경로를 검사하는 FE/BE 배포에만 EC2 호스트의 curl이 필요하다.
if [[ -n "$SMOKE_PATH" ]]; then
  require_command curl
fi

[[ -d "$APP_DIR" ]] || fail_config "애플리케이션 디렉터리가 없습니다: $APP_DIR"
[[ -f "$ENV_FILE" ]] || fail_config "환경 파일이 없습니다: $ENV_FILE"

cd "$APP_DIR"

if ! docker compose version >/dev/null 2>&1; then
  fail_config "Docker Compose 플러그인을 사용할 수 없습니다."
fi

COMPOSE_UP_HELP="$(docker compose up --help)" \
  || fail_config "Docker Compose up 도움말을 확인하지 못했습니다."
if [[ "$COMPOSE_UP_HELP" != *"--wait-timeout"* ]]; then
  fail_config "현재 Docker Compose는 --wait-timeout을 지원하지 않습니다."
fi

# 2. FE, BE, AI 배포가 같은 Compose 프로젝트를 동시에 바꾸지 않게 잠근다.
exec 9>"$LOCK_FILE"
log "배포 잠금 대기 (최대 ${LOCK_WAIT}s)"
if ! flock -w "$LOCK_WAIT" 9; then
  log "다른 배포가 진행 중입니다."
  exit 75
fi

# 3. .env를 안전하게 조회하고 한 번에 교체한다.
env_get() {
  grep -E "^$1=" "$ENV_FILE" | tail -n 1 | cut -d= -f2- || true
}

env_set() {
  local key="$1"
  local value="$2"
  local tmp

  tmp="$(mktemp "${ENV_FILE}.XXXXXX")" || return 1
  grep -vE "^${key}=" "$ENV_FILE" > "$tmp" || true
  echo "${key}=${value}" >> "$tmp" || return 1
  chmod 600 "$tmp" || return 1
  mv "$tmp" "$ENV_FILE" || return 1
}

ECR_REGISTRY="$(env_get ECR_REGISTRY)"
PUBLIC_DOMAIN="$(env_get PUBLIC_DOMAIN)"
PREV_TAG="$(env_get "$TAG_VAR")"

[[ -n "$ECR_REGISTRY" ]] || fail_config "ECR_REGISTRY 값이 비어 있습니다."
if [[ -n "$SMOKE_PATH" && -z "$PUBLIC_DOMAIN" ]]; then
  fail_config "PUBLIC_DOMAIN 값이 비어 있습니다."
fi
if [[ -n "$PREV_TAG" && ! "$PREV_TAG" =~ ^[0-9a-f]{7}$ ]]; then
  fail_config "${TAG_VAR} 값이 올바른 7자리 SHA가 아닙니다: '$PREV_TAG'"
fi

readonly IMAGE="${ECR_REGISTRY}/${ECR_REPO}"

# 이력 기록 실패가 실제 서비스 배포 결과를 뒤집지 않도록 best effort로 남긴다.
record() {
  local result="$1"
  if ! printf '%s service=%s from=%s to=%s result=%s run=%s\n' \
    "$(date -Is)" "$SERVICE_KEY" "${PREV_TAG:-none}" "$NEW_TAG" "$result" "$RUN_ID" \
    >> "$HISTORY_FILE"; then
    log "경고: 배포 이력을 기록하지 못했습니다."
  fi
}

smoke() {
  [[ -z "$SMOKE_PATH" ]] && return 0

  local i
  for ((i = 1; i <= SMOKE_RETRIES; i++)); do
    if curl -fsS -o /dev/null --max-time 5 \
      --resolve "${PUBLIC_DOMAIN}:443:127.0.0.1" \
      "https://${PUBLIC_DOMAIN}${SMOKE_PATH}"; then
      log "Nginx 경유 스모크 테스트 통과"
      return 0
    fi

    log "스모크 테스트 재시도 (${i}/${SMOKE_RETRIES})"
    sleep "$SMOKE_INTERVAL"
  done

  return 1
}

current_container_healthy() {
  local container_id
  local health

  container_id="$(docker compose ps -q "$COMPOSE_SERVICE")"
  [[ -n "$container_id" ]] || return 1

  health="$(docker inspect \
    --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
    "$container_id" 2>/dev/null || true)"

  [[ "$health" == "healthy" ]] || return 1
  smoke
}

switch_to() {
  local tag="$1"
  local force_recreate="${2:-false}"
  local -a compose_args

  env_set "$TAG_VAR" "$tag" || return 1

  compose_args=(
    up
    -d
    --no-deps
    --wait
    --wait-timeout "$WAIT_TIMEOUT"
  )

  if [[ "$force_recreate" == "true" ]]; then
    compose_args+=(--force-recreate)
  fi

  compose_args+=("$COMPOSE_SERVICE")

  log "compose 전환: ${COMPOSE_SERVICE}:${tag}, healthy 대기 최대 ${WAIT_TIMEOUT}s"
  docker compose "${compose_args[@]}" || return 1
}

dump_logs() {
  docker compose logs --no-color --tail 80 "$COMPOSE_SERVICE" || true
}

cleanup_images() {
  docker images "$IMAGE" --format '{{.Tag}}' \
    | grep -vxE "${NEW_TAG}|${PREV_TAG:-__none__}" \
    | xargs -r -I{} docker rmi "${IMAGE}:{}" > /dev/null 2>&1 || true
}

log "현재 태그=${PREV_TAG:-없음}, 요청 태그=${NEW_TAG}"

# 같은 태그를 재요청했더라도 실제 컨테이너가 정상인지 확인한다.
# 정상이라면 불필요한 recreate 없이 끝내고, 비정상이면 같은 이미지로 복구를 시도한다.
FORCE_RECREATE="false"
if [[ "$PREV_TAG" == "$NEW_TAG" ]]; then
  if current_container_healthy; then
    log "같은 태그가 이미 정상 실행 중입니다."
    record "skipped-same-tag"
    exit 0
  fi

  log "같은 태그지만 서비스가 정상이 아니므로 강제 재생성을 시도합니다."
  FORCE_RECREATE="true"
fi

# 4. 새 이미지와 롤백 이미지를 다운타임 전에 확보한다.
log "ECR 로그인"
if ! aws ecr get-login-password --region "$AWS_REGION" \
  | docker login --username AWS --password-stdin "$ECR_REGISTRY" > /dev/null; then
  record "ecr-login-failed-service-unchanged"
  log "ECR 로그인 실패. 실행 중인 컨테이너는 변경하지 않았습니다."
  exit 1
fi

log "새 이미지 pull: ${IMAGE}:${NEW_TAG}"
if ! docker pull "${IMAGE}:${NEW_TAG}"; then
  record "new-image-pull-failed-service-unchanged"
  log "새 이미지 pull 실패. 실행 중인 컨테이너는 변경하지 않았습니다."
  exit 1
fi

# 직전 이미지가 로컬에서 삭제됐더라도 롤백할 수 있도록 전환 전에 확보한다.
if [[ -n "$PREV_TAG" && "$PREV_TAG" != "$NEW_TAG" ]]; then
  if ! docker image inspect "${IMAGE}:${PREV_TAG}" >/dev/null 2>&1; then
    log "롤백용 이미지가 없어 미리 pull: ${IMAGE}:${PREV_TAG}"
    if ! docker pull "${IMAGE}:${PREV_TAG}"; then
      record "previous-image-pull-failed-service-unchanged"
      log "롤백용 이미지를 확보하지 못해 배포를 시작하지 않습니다."
      exit 1
    fi
  fi
fi

# 5. 새 버전으로 전환하고 내부 healthcheck와 외부 경로를 모두 확인한다.
if switch_to "$NEW_TAG" "$FORCE_RECREATE" && smoke; then
  record "success"
  cleanup_images
  log "배포 성공"
  exit 0
fi

log "새 버전 배포 실패. 컨테이너 로그를 출력합니다."
dump_logs

# 같은 태그의 비정상 컨테이너를 복구하려던 경우에는 별도 이전 태그가 없다.
if [[ "$PREV_TAG" == "$NEW_TAG" ]]; then
  record "failed-same-tag-recovery"
  log "같은 태그의 강제 재생성도 실패했습니다."
  exit 2
fi

# 6. 새 버전이 실패하면 직전 태그로 애플리케이션을 되돌린다.
if [[ -z "$PREV_TAG" ]]; then
  record "failed-no-previous"
  log "되돌아갈 이전 태그가 없습니다."
  exit 2
fi

log "이전 태그(${PREV_TAG})로 롤백"
if switch_to "$PREV_TAG" "false" && smoke; then
  record "rolled-back"
  log "애플리케이션 롤백 성공"
  exit 1
fi

dump_logs
record "rollback-failed"
log "롤백까지 실패했습니다. 즉시 수동 확인이 필요합니다."
exit 2

```

- 두 단계 정상 여부 확인 — 1차 Compose 헬스체크, 2차 Nginx smoke test
    
    ```
    Compose healthcheck
    → Spring 컨테이너 안에서 /actuator/health가 동작하는지 확인
    
    Nginx smoke test
    → TLS → Nginx → Docker DNS → Spring 전체 경로 확인
    ```
    
- FE, BE, AI가 하나의 배포 스크립트를 공유하며, 첫 번째 인자인 `fe`, `be`, `ai`에 따라 대상 Compose 서비스만 교체
- Parameter Store는 비밀번호 같은 시크릿을 관리하고, `.env`에는 Compose가 사용할 이미지 태그와 ECR 주소 등 비밀이 아닌 배포 상태를 저장
- 새 이미지를 먼저 내려받은 후 컨테이너를 교체하며, Compose 헬스체크가 실패하면 직전 태그로 자동 롤백
- FE는 `/health`, BE는 `/api/health`를 Nginx를 통해 추가 검증하고, 외부에 공개하지 않는 AI는 Compose 헬스체크까지만 확인
- 모든 서비스가 같은 Compose 프로젝트를 사용하므로 `flock`으로 동시 배포를 막음

## 2. AI

```
[AI 레포 / FE 레포] main push 또는 롤백 버튼
   │
   ├─ push → build-and-push
   │     main 확인 → SHA 7자리 → OIDC(build role) → 최종 이미지 빌드(검사 포함) → ECR push
   │
   └─ workflow_dispatch → 빌드 생략 (입력 태그 사용)
   ↓
deploy
   main 확인 → 태그 검사 → OIDC(deploy role) → ECR 존재 확인
   → SSM: deploy.sh <ai|fe> <tag> → 15분 폴링 → 종료 코드 판정
   ↓
[EC2] deploy.sh (BE와 같은 스크립트)
   잠금 → 이미지 확보(새 + 롤백용) → .env 태그 교체 → 해당 서비스만 recreate
   → Compose healthcheck
   → AI: 여기서 끝 / FE: Nginx 경유 /health + 정적 에셋 확인
   → 실패 시 직전 태그 롤백
```

| 항목 | BE | AI | FE |
| --- | --- | --- | --- |
| `ECR_REPOSITORY` | lookddak-spring | lookddak-ai | lookddak-fe |
| `SERVICE_KEY` | be | ai | fe |
| concurrency 그룹 | lookddak-be-production | lookddak-ai-production | lookddak-fe-production |
| Role 변수 | BE_* | AI_* | FE_* |
| 빌드 시 검사 | Gradle test | ruff + pytest (test 단계) | lint + next build |
| 스크립트 WAIT_TIMEOUT | 150s | 90s | 90s |
| 배포 후 확인 | healthcheck + `/api/health` | **healthcheck만** | healthcheck + `/health` + **정적 에셋** |

```
1. main 브랜치에 코드가 들어오면 AI CD가 자동으로 시작
2. 현재 커밋 SHA 앞 7자리를 이미지 태그로 사용
3. GitHub OIDC로 AI 빌드 역할을 받아 AWS에 인증
4. Dockerfile의 최종 runtime 이미지를 빌드
5. Dockerfile 구조상 ruff와 pytest가 통과해야 최종 이미지가 만들어지는 구조
6. 완성된 이미지를 lookddak-fastapi:<7자리 SHA>로 ECR에 push
7. 배포 역할로 다시 인증한 뒤 ECR에 해당 이미지가 존재하는지 확인
8. SSM으로 EC2의 deploy.sh ai <태그>를 실행
9. 배포 스크립트가 .env의 FASTAPI_IMAGE_TAG를 바꾸고 Compose의 fastapi 서비스만 교체
10. Compose /health 검사가 통과하면 성공하고, 실패하면 이전 이미지 태그로 롤백

*수동 실행인 workflow_dispatch는 새 이미지를 빌드하지 않습니다. 사용자가 입력한 기존 SHA 태그가 ECR에 있는지 확인한 후 그 이미지로 되돌리는 롤백 전용 흐름입니다.
```

```yaml
# AI 레포: .github/workflows/ai-cd.yml
name: AI CD

run-name: >-
  ${{ github.event_name == 'push'
      && format('AI auto deploy - {0}', github.sha)
      || format('AI rollback - {0}', inputs.image_tag) }}

on:
  # main이 갱신되면 자동 배포 (develop→main 머지, hotfix→main 머지 모두 포함)
  push:
    branches: ["main"]
    # 문서만 바뀐 커밋으로 다운타임을 만들지 않는다.
    # CD는 필수 상태 체크가 아니므로 경로 필터를 써도 머지가 막히지 않는다.
    paths-ignore:
      - "**.md"
      - "docs/**"
      - ".github/ISSUE_TEMPLATE/**"

  # 수동 실행은 ECR에 이미 있는 이미지로 되돌리는 롤백 전용
  workflow_dispatch:
    inputs:
      image_tag:
        description: "롤백할 ECR 이미지 태그(7자리 SHA)"
        required: true
        type: string
      reason:
        description: "롤백 사유"
        required: true
        type: string

permissions: {}

# 같은 AI 레포의 배포끼리만 직렬화. BE/FE와의 충돌은 EC2 flock이 막는다.
concurrency:
  group: lookddak-ai-production
  cancel-in-progress: false

env:
  AWS_REGION: ap-northeast-2
  ECR_REPOSITORY: lookddak-fastapi
  SERVICE_KEY: ai
  SSM_EXEC_TIMEOUT: "780"   # 13분
  POLL_TIMEOUT: "900"       # 15분 (실측 후 조정)

jobs:
  build-and-push:
    if: ${{ github.event_name == 'push' }}
    runs-on: ubuntu-24.04
    timeout-minutes: 25
    environment: production
    permissions:
      id-token: write
      contents: read
    outputs:
      tag: ${{ steps.vars.outputs.tag }}
    steps:
      - name: Guard - main 브랜치 확인
        if: ${{ github.ref != 'refs/heads/main' }}
        run: |
          echo "main 브랜치만 배포할 수 있습니다. 현재 ref: ${GITHUB_REF}"
          exit 1

      - name: Checkout
        uses: actions/checkout@v4

      - name: 이미지 태그 결정
        id: vars
        run: echo "tag=${GITHUB_SHA::7}" >> "$GITHUB_OUTPUT"

      - name: AWS 인증 - build role
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AI_BUILD_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: ECR 로그인
        id: ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Buildx 준비
        uses: docker/setup-buildx-action@v3

      # target을 지정하지 않는다 → 최종 runtime 이미지를 빌드한다.
      # runtime 단계가 test 단계의 통과 표시 파일을 COPY하므로
      # ruff/pytest가 실패하면 이미지가 만들어지지 않는다.
      - name: 빌드 및 ECR push
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ${{ steps.ecr.outputs.registry }}/${{ env.ECR_REPOSITORY }}:${{ steps.vars.outputs.tag }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    needs: build-and-push
    if: >-
      ${{
        always() &&
        (
          (github.event_name == 'push' && needs.build-and-push.result == 'success') ||
          github.event_name == 'workflow_dispatch'
        )
      }}
    runs-on: ubuntu-24.04
    timeout-minutes: 20
    environment: production
    permissions:
      id-token: write
      contents: read
    steps:
      - name: Guard - main 브랜치 확인
        if: ${{ github.ref != 'refs/heads/main' }}
        run: |
          echo "main 브랜치의 워크플로만 운영에 배포할 수 있습니다. 현재 ref: ${GITHUB_REF}"
          exit 1

      - name: 배포 태그와 사유 확정
        id: meta
        env:
          EVENT_NAME: ${{ github.event_name }}
          INPUT_TAG: ${{ inputs.image_tag }}
          INPUT_REASON: ${{ inputs.reason }}
          BUILT_TAG: ${{ needs.build-and-push.outputs.tag }}
        run: |
          if [[ "$EVENT_NAME" == "push" ]]; then
            TAG="$BUILT_TAG"
            REASON="main push by ${GITHUB_ACTOR}"
          else
            TAG="$INPUT_TAG"
            REASON="$INPUT_REASON"
          fi
          if [[ ! "$TAG" =~ ^[0-9a-f]{7}$ ]]; then
            echo "태그 형식이 잘못되었습니다: '$TAG'"
            exit 1
          fi
          echo "tag=$TAG" >> "$GITHUB_OUTPUT"
          {
            echo "reason<<__EOF__"
            echo "$REASON"
            echo "__EOF__"
          } >> "$GITHUB_OUTPUT"

      - name: AWS 인증 - deploy role
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AI_DEPLOY_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: ECR 이미지 존재 확인
        env:
          TAG: ${{ steps.meta.outputs.tag }}
        run: |
          aws ecr describe-images \
            --repository-name "$ECR_REPOSITORY" \
            --image-ids imageTag="$TAG" > /dev/null \
          || { echo "ECR에 ${ECR_REPOSITORY}:${TAG} 이미지가 없습니다."; exit 1; }

      - name: SSM으로 배포 요청
        id: send
        env:
          TAG: ${{ steps.meta.outputs.tag }}
          INSTANCE_ID: ${{ vars.EC2_INSTANCE_ID }}
        run: |
          PARAMS=$(jq -nc \
            --arg cmd "/opt/lookddak/scripts/deploy.sh ${SERVICE_KEY} ${TAG} ${GITHUB_RUN_ID}" \
            --arg timeout "$SSM_EXEC_TIMEOUT" \
            '{commands: [$cmd], executionTimeout: [$timeout]}')

          COMMAND_ID=$(aws ssm send-command \
            --instance-ids "$INSTANCE_ID" \
            --document-name "AWS-RunShellScript" \
            --comment "${SERVICE_KEY}-cd ${TAG} run ${GITHUB_RUN_ID}" \
            --timeout-seconds 60 \
            --parameters "$PARAMS" \
            --cloud-watch-output-config "CloudWatchOutputEnabled=true,CloudWatchLogGroupName=/lookddak/deploy" \
            --query "Command.CommandId" --output text)

          echo "command_id=$COMMAND_ID" >> "$GITHUB_OUTPUT"

      - name: 배포 결과 폴링
        env:
          COMMAND_ID: ${{ steps.send.outputs.command_id }}
          INSTANCE_ID: ${{ vars.EC2_INSTANCE_ID }}
          TAG: ${{ steps.meta.outputs.tag }}
          REASON: ${{ steps.meta.outputs.reason }}
        run: |
          DEADLINE=$(( $(date +%s) + POLL_TIMEOUT ))
          STATUS="Pending"
          while [ "$(date +%s)" -lt "$DEADLINE" ]; do
            STATUS=$(aws ssm get-command-invocation \
              --command-id "$COMMAND_ID" --instance-id "$INSTANCE_ID" \
              --query "Status" --output text 2>/dev/null || echo "NotYet")
            echo "$(date '+%T') status=$STATUS"
            case "$STATUS" in
              Success|Failed|Cancelled|TimedOut) break ;;
              *) sleep 10 ;;
            esac
          done

          RESULT=$(aws ssm get-command-invocation \
            --command-id "$COMMAND_ID" --instance-id "$INSTANCE_ID" \
            --output json 2>/dev/null || echo '{}')
          CODE=$(echo "$RESULT" | jq -r '.ResponseCode // "unknown"')

          echo "----- EC2 스크립트 출력(끝부분) -----"
          echo "$RESULT" | jq -r '.StandardOutputContent // ""' | tail -n 60
          echo "$RESULT" | jq -r '.StandardErrorContent // ""' | tail -n 30

          {
            echo "### AI 배포 결과"
            echo "- 이벤트: ${GITHUB_EVENT_NAME}"
            echo "- 태그: \`${TAG}\`"
            echo "- 사유: ${REASON}"
            echo "- SSM 상태: ${STATUS} / 종료 코드: ${CODE}"
          } >> "$GITHUB_STEP_SUMMARY"

          case "$STATUS:$CODE" in
            Success:0) echo "배포 성공"; exit 0 ;;
            *:1)  echo "::error::새 버전 배포 실패 (서비스 미변경 또는 이전 버전 복구됨)"; exit 1 ;;
            *:2)  echo "::error::이전 버전 복구까지 실패! 즉시 수동 확인"; exit 1 ;;
            *:64) echo "::error::EC2 배포 설정 오류 (.env, compose, 명령 설치 상태 확인)"; exit 1 ;;
            *:75) echo "::error::다른 배포가 진행 중이라 시작하지 못함. 끝난 뒤 재실행"; exit 1 ;;
            *)    echo "::error::결과 확인 불가(status=$STATUS). CloudWatch /lookddak/deploy 확인"; exit 1 ;;
          esac
```

- Dockerfile은 `runtime` 단계가 `test` 단계의 `/tmp/.tests-passed` 파일을 복사
    - AI CD가 별도로 `pytest` 명령을 실행하지 않아도 최종 이미지를 빌드하는 과정에서 `ruff`와 `pytest`가 강제로 실행되며, 하나라도 실패하면 ECR push와 배포가 진행되지 않음
- AI는 Nginx를 통해 외부에 공개되지 않으므로 Nginx 스모크 테스트가 없음 — Compose의 `/health` 검사는 FastAPI 컨테이너 자체가 정상인지 확인하지만, Spring에서 FastAPI까지 실제 요청이 성공하는지는 확인하지 않는 구조
- `concurrency`는 같은 AI 저장소의 배포가 겹치지 않게 합니다. 실행 중인 배포는 취소하지 않고 새 배포를 대기시키며, 서로 다른 FE·BE 저장소와의 충돌은 EC2의 `flock`이 막음

## 3. FE

```yaml
main push
→ Git SHA 7자리 태그 생성
→ GitHub OIDC로 AWS build role 획득
→ Docker 최종 이미지 빌드
→ pnpm lint 및 pnpm build 실행
→ lookddak-nextjs:<SHA>로 ECR push
→ deploy role로 전환
→ ECR 이미지 존재 확인
→ SSM으로 EC2의 deploy.sh fe <SHA> 실행
→ .env의 NEXTJS_IMAGE_TAG 변경
→ Compose nextjs 컨테이너만 재생성
→ Compose /health 검사
→ Nginx 경유 /health 검사
→ 성공 또는 이전 태그로 롤백
```

```yaml
# FE 레포: .github/workflows/fe-cd.yml
name: FE CD

run-name: >-
  ${{ github.event_name == 'push'
      && format('FE auto deploy - {0}', github.sha)
      || format('FE rollback - {0}', inputs.image_tag) }}

on:
  # main이 갱신되면 자동 배포 (develop→main 머지, hotfix→main 머지 모두 포함)
  push:
    branches: ["main"]
    # 문서만 바뀐 커밋으로 다운타임을 만들지 않는다.
    # CD는 필수 상태 체크가 아니므로 경로 필터를 써도 머지가 막히지 않는다.
    paths-ignore:
      - "**.md"
      - "docs/**"
      - ".github/ISSUE_TEMPLATE/**"

  # 수동 실행은 ECR에 이미 있는 이미지로 되돌리는 롤백 전용
  workflow_dispatch:
    inputs:
      image_tag:
        description: "롤백할 ECR 이미지 태그(7자리 SHA)"
        required: true
        type: string
      reason:
        description: "롤백 사유"
        required: true
        type: string

permissions: {}

# 같은 FE 레포의 배포끼리만 직렬화. BE/AI와의 충돌은 EC2 flock이 막는다.
concurrency:
  group: lookddak-fe-production
  cancel-in-progress: false

env:
  AWS_REGION: ap-northeast-2
  ECR_REPOSITORY: lookddak-nextjs
  SERVICE_KEY: fe
  SSM_EXEC_TIMEOUT: "780"   # 13분
  POLL_TIMEOUT: "900"       # 15분 (실측 후 조정)

jobs:
  build-and-push:
    if: ${{ github.event_name == 'push' }}
    runs-on: ubuntu-24.04
    timeout-minutes: 25
    environment: production
    permissions:
      id-token: write
      contents: read
    outputs:
      tag: ${{ steps.vars.outputs.tag }}
    steps:
      - name: Guard - main 브랜치 확인
        if: ${{ github.ref != 'refs/heads/main' }}
        run: |
          echo "main 브랜치만 배포할 수 있습니다. 현재 ref: ${GITHUB_REF}"
          exit 1

      - name: Checkout
        uses: actions/checkout@v4

      - name: 이미지 태그 결정
        id: vars
        run: echo "tag=${GITHUB_SHA::7}" >> "$GITHUB_OUTPUT"

      - name: AWS 인증 - build role
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.FE_BUILD_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: ECR 로그인
        id: ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Buildx 준비
        uses: docker/setup-buildx-action@v3

      # target을 지정하지 않는다 → builder(lint + next build)와 runtime을 모두 빌드한다.
      # lint나 타입 오류가 있으면 이미지가 만들어지지 않는다.
      # build-args가 없다: 브라우저는 상대 경로(/api)로 호출하므로 NEXT_PUBLIC_* 값을
      # 빌드 시점에 굽지 않는다 → CI가 검증한 이미지와 같은 조건으로 빌드된다.
      - name: 빌드 및 ECR push
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ${{ steps.ecr.outputs.registry }}/${{ env.ECR_REPOSITORY }}:${{ steps.vars.outputs.tag }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    needs: build-and-push
    if: >-
      ${{
        always() &&
        (
          (github.event_name == 'push' && needs.build-and-push.result == 'success') ||
          github.event_name == 'workflow_dispatch'
        )
      }}
    runs-on: ubuntu-24.04
    timeout-minutes: 20
    environment: production
    permissions:
      id-token: write
      contents: read
    steps:
      - name: Guard - main 브랜치 확인
        if: ${{ github.ref != 'refs/heads/main' }}
        run: |
          echo "main 브랜치의 워크플로만 운영에 배포할 수 있습니다. 현재 ref: ${GITHUB_REF}"
          exit 1

      - name: 배포 태그와 사유 확정
        id: meta
        env:
          EVENT_NAME: ${{ github.event_name }}
          INPUT_TAG: ${{ inputs.image_tag }}
          INPUT_REASON: ${{ inputs.reason }}
          BUILT_TAG: ${{ needs.build-and-push.outputs.tag }}
        run: |
          if [[ "$EVENT_NAME" == "push" ]]; then
            TAG="$BUILT_TAG"
            REASON="main push by ${GITHUB_ACTOR}"
          else
            TAG="$INPUT_TAG"
            REASON="$INPUT_REASON"
          fi
          if [[ ! "$TAG" =~ ^[0-9a-f]{7}$ ]]; then
            echo "태그 형식이 잘못되었습니다: '$TAG'"
            exit 1
          fi
          echo "tag=$TAG" >> "$GITHUB_OUTPUT"
          {
            echo "reason<<__EOF__"
            echo "$REASON"
            echo "__EOF__"
          } >> "$GITHUB_OUTPUT"

      - name: AWS 인증 - deploy role
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.FE_DEPLOY_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: ECR 이미지 존재 확인
        env:
          TAG: ${{ steps.meta.outputs.tag }}
        run: |
          aws ecr describe-images \
            --repository-name "$ECR_REPOSITORY" \
            --image-ids imageTag="$TAG" > /dev/null \
          || { echo "ECR에 ${ECR_REPOSITORY}:${TAG} 이미지가 없습니다."; exit 1; }

      - name: SSM으로 배포 요청
        id: send
        env:
          TAG: ${{ steps.meta.outputs.tag }}
          INSTANCE_ID: ${{ vars.EC2_INSTANCE_ID }}
        run: |
          PARAMS=$(jq -nc \
            --arg cmd "/opt/lookddak/scripts/deploy.sh ${SERVICE_KEY} ${TAG} ${GITHUB_RUN_ID}" \
            --arg timeout "$SSM_EXEC_TIMEOUT" \
            '{commands: [$cmd], executionTimeout: [$timeout]}')

          COMMAND_ID=$(aws ssm send-command \
            --instance-ids "$INSTANCE_ID" \
            --document-name "AWS-RunShellScript" \
            --comment "${SERVICE_KEY}-cd ${TAG} run ${GITHUB_RUN_ID}" \
            --timeout-seconds 60 \
            --parameters "$PARAMS" \
            --cloud-watch-output-config "CloudWatchOutputEnabled=true,CloudWatchLogGroupName=/lookddak/deploy" \
            --query "Command.CommandId" --output text)

          echo "command_id=$COMMAND_ID" >> "$GITHUB_OUTPUT"

      - name: 배포 결과 폴링
        env:
          COMMAND_ID: ${{ steps.send.outputs.command_id }}
          INSTANCE_ID: ${{ vars.EC2_INSTANCE_ID }}
          TAG: ${{ steps.meta.outputs.tag }}
          REASON: ${{ steps.meta.outputs.reason }}
        run: |
          DEADLINE=$(( $(date +%s) + POLL_TIMEOUT ))
          STATUS="Pending"
          while [ "$(date +%s)" -lt "$DEADLINE" ]; do
            STATUS=$(aws ssm get-command-invocation \
              --command-id "$COMMAND_ID" --instance-id "$INSTANCE_ID" \
              --query "Status" --output text 2>/dev/null || echo "NotYet")
            echo "$(date '+%T') status=$STATUS"
            case "$STATUS" in
              Success|Failed|Cancelled|TimedOut) break ;;
              *) sleep 10 ;;
            esac
          done

          RESULT=$(aws ssm get-command-invocation \
            --command-id "$COMMAND_ID" --instance-id "$INSTANCE_ID" \
            --output json 2>/dev/null || echo '{}')
          CODE=$(echo "$RESULT" | jq -r '.ResponseCode // "unknown"')

          echo "----- EC2 스크립트 출력(끝부분) -----"
          echo "$RESULT" | jq -r '.StandardOutputContent // ""' | tail -n 60
          echo "$RESULT" | jq -r '.StandardErrorContent // ""' | tail -n 30

          {
            echo "### FE 배포 결과"
            echo "- 이벤트: ${GITHUB_EVENT_NAME}"
            echo "- 태그: \`${TAG}\`"
            echo "- 사유: ${REASON}"
            echo "- SSM 상태: ${STATUS} / 종료 코드: ${CODE}"
          } >> "$GITHUB_STEP_SUMMARY"

          case "$STATUS:$CODE" in
            Success:0) echo "배포 성공"; exit 0 ;;
            *:1)  echo "::error::새 버전 배포 실패 (서비스 미변경 또는 이전 버전 복구됨)"; exit 1 ;;
            *:2)  echo "::error::이전 버전 복구까지 실패! 즉시 수동 확인"; exit 1 ;;
            *:64) echo "::error::EC2 배포 설정 오류 (.env, compose, 명령 설치 상태 확인)"; exit 1 ;;
            *:75) echo "::error::다른 배포가 진행 중이라 시작하지 못함. 끝난 뒤 재실행"; exit 1 ;;
            *)    echo "::error::결과 확인 불가(status=$STATUS). CloudWatch /lookddak/deploy 확인"; exit 1 ;;
          esac

```

## 4. Crawler

```markdown
## main 브랜치 push

#### [build-and-push job]

1. main 브랜치 Guard
2. 체크아웃
3. Git SHA 7자리 태그 생성
4. OIDC로 build role 획득
5. ECR 로그인
6. Buildx 준비
7. Docker 이미지 빌드 및 ECR push

#### [deploy job]

8. 체크아웃
9. 배포 태그 결정 (push=방금 태그 / 롤백=입력받은 태그)
10. OIDC로 deploy role 획득
11. ECR 레지스트리 조회
12. Task Definition 템플릿에 이미지 치환 → 새 리비전 등록
13. CRAWL_MODE=smoke 오버라이드로 검증 태스크 실행
14. 태스크 종료 대기
15. 종료 코드 확인 (0이 아니면 파이프라인 중단, 이후 스텝 스킵)
16. cheduled Task가 실행할 Task Definition을 교체 (새로운 이미지로 교체함)
17. 결과를 Step Summary에 기록
```

```yaml
# Crawler 레포: .github/workflows/crawler-cd.yml
name: Crawler CD

run-name: >-
  ${{ github.event_name == 'push'
      && format('Crawler auto deploy - {0}', github.sha)
      || format('Crawler rollback - {0}', inputs.image_tag) }}

on:
  push:
    branches: ["main"]
    paths-ignore:
      - "**.md"
      - "docs/**"
      - ".github/ISSUE_TEMPLATE/**"

  workflow_dispatch:
    inputs:
      image_tag:
        description: "롤백할 ECR 이미지 태그(7자리 SHA)"
        required: true
        type: string
      reason:
        description: "롤백 사유"
        required: true
        type: string

permissions: {}

concurrency:
  group: lookddak-crawler-production
  cancel-in-progress: false

env:
  AWS_REGION: ap-northeast-2
  ECR_REPOSITORY: lookddak-crawler

jobs:
  build-and-push:
    if: ${{ github.event_name == 'push' }}
    runs-on: ubuntu-24.04
    timeout-minutes: 20
    environment: production
    permissions:
      id-token: write
      contents: read
    outputs:
      image_tag: ${{ steps.vars.outputs.tag }}
    steps:
      - name: Guard - main 브랜치 확인
        if: ${{ github.ref != 'refs/heads/main' }}
        run: |
          echo "main 브랜치만 배포할 수 있습니다. 현재 ref: ${GITHUB_REF}"
          exit 1

      - name: Checkout
        uses: actions/checkout@v4

      - name: 이미지 태그 결정
        id: vars
        run: echo "tag=${GITHUB_SHA::7}" >> "$GITHUB_OUTPUT"

      - name: AWS 인증 - build role
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.CRAWLER_BUILD_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: ECR 로그인
        id: ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Buildx 준비
        uses: docker/setup-buildx-action@v3

      - name: 빌드 및 ECR push
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ${{ steps.ecr.outputs.registry }}/${{ env.ECR_REPOSITORY }}:${{ steps.vars.outputs.tag }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    needs: build-and-push
    if: ${{ !cancelled() && (needs.build-and-push.result == 'success' || needs.build-and-push.result == 'skipped') }}
    runs-on: ubuntu-24.04
    timeout-minutes: 20
    environment: production
    permissions:
      id-token: write
      contents: read
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: 배포할 이미지 태그 결정
        id: tag
        run: |
          if [ "${{ github.event_name }}" = "workflow_dispatch" ]; then
            echo "tag=${{ inputs.image_tag }}" >> "$GITHUB_OUTPUT"
            echo "롤백 실행 — 이미지: ${{ inputs.image_tag }}, 사유: ${{ inputs.reason }}"
          else
            echo "tag=${{ needs.build-and-push.outputs.image_tag }}" >> "$GITHUB_OUTPUT"
          fi

      - name: AWS 인증 - deploy role
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.CRAWLER_DEPLOY_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: ECR 레지스트리 조회
        id: ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Task Definition 렌더링 및 등록
        id: register-task-def
        env:
          IMAGE: ${{ steps.ecr.outputs.registry }}/${{ env.ECR_REPOSITORY }}:${{ steps.tag.outputs.tag }}
        run: |
          sed "s|<IMAGE_PLACEHOLDER>|${IMAGE}|g" \
            ecs/crawler-task-def.template.json > crawler-task-def.json

          ARN=$(aws ecs register-task-definition \
            --cli-input-json file://crawler-task-def.json \
            --query 'taskDefinition.taskDefinitionArn' \
            --output text)

          echo "task_def_arn=${ARN}" >> "$GITHUB_OUTPUT"

      - name: 배포 검증 - smoke 모드 실행
        id: smoke-test
        env:
          TASK_DEF_ARN: ${{ steps.register-task-def.outputs.task_def_arn }}
        run: |
          TASK_ARN=$(aws ecs run-task \
            --cluster "${{ vars.CRAWLER_CLUSTER }}" \
            --task-definition "${TASK_DEF_ARN}" \
            --launch-type FARGATE \
            --network-configuration "{
              \"awsvpcConfiguration\": {
                \"subnets\": [\"${{ vars.CRAWLER_SUBNET_ID }}\"],
                \"securityGroups\": [\"${{ vars.CRAWLER_SG_ID }}\"],
                \"assignPublicIp\": \"ENABLED\"
              }
            }" \
            --overrides '{
              "containerOverrides": [{
                "name": "crawler",
                "environment": [{"name": "CRAWL_MODE", "value": "smoke"}]
              }]
            }' \
            --query 'tasks[0].taskArn' \
            --output text)

          echo "task_arn=${TASK_ARN}" >> "$GITHUB_OUTPUT"
          echo "smoke 테스트 태스크 시작: ${TASK_ARN}"

      - name: smoke 테스트 종료 대기
        env:
          TASK_ARN: ${{ steps.smoke-test.outputs.task_arn }}
        run: |
          aws ecs wait tasks-stopped \
            --cluster "${{ vars.CRAWLER_CLUSTER }}" \
            --tasks "${TASK_ARN}"

      - name: 종료 코드 확인
        env:
          TASK_ARN: ${{ steps.smoke-test.outputs.task_arn }}
        run: |
          EXIT_CODE=$(aws ecs describe-tasks \
            --cluster "${{ vars.CRAWLER_CLUSTER }}" \
            --tasks "${TASK_ARN}" \
            --query 'tasks[0].containers[0].exitCode' \
            --output text)

          echo "컨테이너 종료 코드: ${EXIT_CODE}"

          if [ "${EXIT_CODE}" != "0" ]; then
            echo "::error::smoke 테스트 실패 (exit code ${EXIT_CODE}). CloudWatch Logs 확인 필요"
            exit 1
          fi

      - name: Scheduled Task 갱신
        if: success()
        env:
          TASK_DEF_ARN: ${{ steps.register-task-def.outputs.task_def_arn }}
        run: |
          aws events put-targets \
            --rule "${{ vars.CRAWLER_SCHEDULE_RULE_NAME }}" \
            --targets "[{
              \"Id\": \"${{ vars.CRAWLER_SCHEDULE_TARGET_ID }}\",
              \"Arn\": \"arn:aws:ecs:${{ env.AWS_REGION }}:${{ vars.AWS_ACCOUNT_ID }}:cluster/${{ vars.CRAWLER_CLUSTER }}\",
              \"RoleArn\": \"${{ vars.CRAWLER_EVENTBRIDGE_ROLE_ARN }}\",
              \"EcsParameters\": {
                \"TaskDefinitionArn\": \"${TASK_DEF_ARN}\",
                \"TaskCount\": 1,
                \"LaunchType\": \"FARGATE\",
                \"NetworkConfiguration\": {
                  \"awsvpcConfiguration\": {
                    \"Subnets\": [\"${{ vars.CRAWLER_SUBNET_ID }}\"],
                    \"SecurityGroups\": [\"${{ vars.CRAWLER_SG_ID }}\"],
                    \"AssignPublicIp\": \"ENABLED\"
                  }
                }
              }
            }]"

      - name: 배포 결과 요약
        if: always()
        run: |
          if [ "${{ github.event_name }}" = "workflow_dispatch" ]; then
            echo "### 롤백 ${{ job.status }}: \`${{ inputs.image_tag }}\` (사유: ${{ inputs.reason }})" >> "$GITHUB_STEP_SUMMARY"
          else
            echo "### 배포 ${{ job.status }}: \`${{ steps.tag.outputs.tag }}\`" >> "$GITHUB_STEP_SUMMARY"
          fi
```

</details>
