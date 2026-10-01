## 1. BE Dockerfile

- JDK 25
    
    
    | 종류 | 예시 | 의미 |
    | --- | --- | --- |
    | 일반 버전 | 22, 23, 24, 26 | 약 6개월짜리 단기 버전 |
    | LTS 버전 | 17, 21, 25 | 몇 년 동안 보안 업데이트 받는 장기지원 버전 |
    - JDK 24는 일반 버전 → 2025년 3월쯤 나왔고, 25년 9월에 지원 끝남
    - 보안 취약점 생길 수 있음
    - ECR `scan-on-push`로 이미지 보안 스캔 → 고칠 수 없는 취약점이 생기는 구조
- 빌드 도구 — Gradle

```docker
1. 최종 이미지에는 JDK/Gradle 같은 빌드 도구를 넣지 않는다.
2. Docker layer cache를 활용해서 빌드 속도를 줄인다.
3. Spring Boot jar를 dependencies/application 등으로 쪼개 ECR push/pull 양을 줄인다.
4. root가 아닌 사용자로 실행해서 보안을 높인다.
```

```docker

# syntax=docker/dockerfile:1

# =========================
# Build stage
# - Gradle 테스트 실행
# - Spring Boot bootJar 생성
# - jar를 레이어별로 추출
# =========================
FROM eclipse-temurin:25-jdk-noble AS builder

WORKDIR /build

# Gradle 설정 파일을 먼저 복사해 의존성 다운로드 레이어를 캐시한다.
COPY gradlew .
COPY gradle gradle
COPY build.gradle settings.gradle ./

# gradlew 실행 권한을 보장하고 의존성을 미리 받아둔다.
RUN chmod +x gradlew \
 && ./gradlew dependencies --no-daemon

# 소스 코드는 의존성 설치 후 복사해 캐시 효율을 높인다.
COPY src src

# CI와 CD에서 최종 이미지를 빌드할 때 반드시 테스트를 실행한다.
# 테스트가 실패하면 builder stage가 실패하므로 runtime 이미지를 만들 수 없다.
# bootJar 산출물 이름은 build.gradle에서 app.jar로 고정한다.
RUN ./gradlew test bootJar --no-daemon

# Spring Boot jar를 레이어별로 분리한다.
# 애플리케이션 코드만 바뀌면 application 레이어 위주로 다시 전송된다.
RUN java -Djarmode=tools \
    -jar build/libs/lookddak-be.jar \
    extract \
    --layers \
    --launcher \
    --destination extracted

# =========================
# Runtime stage
# - JRE 기반 최종 실행 이미지
# - JDK와 Gradle을 포함하지 않음
# =========================
FROM eclipse-temurin:25-jre-noble AS runtime

# 변경: CD에서 전달한 전체 Git SHA를 이미지 내부 메타데이터에 기록한다.
# 7자리 이미지 태그와 별개로 어떤 원본 커밋에서 만들어졌는지 추적할 수 있다.
ARG GIT_SHA=unknown
LABEL org.opencontainers.image.revision="${GIT_SHA}"

# 변경: Compose 헬스체크에서 사용하는 bash와 grep이 이미지에 있는지 확인한다.
# 현재 헬스체크는 curl을 사용하지 않으므로 curl은 설치하지 않는다.
# 베이스 이미지가 바뀌어 두 명령이 사라지면 이미지 빌드 단계에서 바로 실패한다.
RUN command -v bash > /dev/null \
 && command -v grep > /dev/null \
 && groupadd --system --gid 1001 spring \
 && useradd --system --uid 1001 --gid spring spring

WORKDIR /app

# 변경 빈도가 낮은 레이어부터 복사해 Docker layer cache 효율을 높인다.
COPY --from=builder /build/extracted/dependencies/ ./
COPY --from=builder /build/extracted/spring-boot-loader/ ./
COPY --from=builder /build/extracted/snapshot-dependencies/ ./
COPY --from=builder /build/extracted/application/ ./

# Spring 애플리케이션을 root가 아닌 전용 사용자로 실행한다.
USER spring

# 문서화용 포트다. 실제 외부 노출은 Compose 또는 ECS에서 결정한다.
EXPOSE 8080

# 메모리와 timezone 설정은 JAVA_TOOL_OPTIONS로 외부에서 주입한다.
# 레이어 추출 방식이므로 app.jar 대신 Spring Boot JarLauncher를 실행한다.
ENTRYPOINT [ \
  "java", \
  "-XX:+ExitOnOutOfMemoryError", \
  "org.springframework.boot.loader.launch.JarLauncher" \
]

```

- **빌드 단계**와 **실행 단계 분리**
    - `builder` 단계에서는 JDK로 테스트와 `bootJar`를 실행
    - `runtime` 단계에서는 JRE만 사용 — 최종 이미지에는 Gradle, javac, 소스 빌드 도구가 빠져서 더 작고 단순해짐
    
- 소스코드는 자주 바뀌지만 의존성 파일은 덜 바뀜 → Gradle 파일을 먼저 복사하고 의존성을 미리 받아두면, 코드만 수정했을 때 의존성 다운로드 레이어를 재사용 가능
- `bootJar` 산출물을 `app.jar`로 고정
    - `*.jar`는 jar가 여러 개 생길 때 엉뚱한 파일을 잡을 수 있음
    - 파일명을 고정 → Dockerfile이 항상 `build/libs/app.jar`만 바라보게 됨
- `jarmode=tools extract --layers`는 Spring Boot jar를 레이어로 풀어내는 단계 — 외부 라이브러리와 작성한 코드를 분리해서, 코드만 바뀐 배포에서는 주로 `application` 레이어만 바뀌게 하려는 목적

- `XX:+ExitOnOutOfMemoryError` — 메모리 부족이 발생했을 때 JVM이 애매하게 살아있는 상태로 멈추지 않고 종료되게 함
    - 컨테이너 환경에서는 죽고 재시작되는 편이 더 예측 가능
- `-Xmx`, `-Xms` 같은 메모리 튜닝값은 Dockerfile에 넣지 않음 → 실측 후 바뀔 가능성이 큰 값이라 compose나 ECS 환경변수로 분리하는 방향
- UTC도 `-Duser.timezone=UTC`로 실행 환경에서 주입

## 2. AI Dockerfile

- FastAPI 0.141.1

```docker
1. builder
   운영 의존성 설치

2. test
   코드 복사 + dev 의존성 설치 + ruff/pytest 실행

3. runtime
   운영용 최종 이미지 생성
```

```docker
# builder/test/runtime이 같은 Python 이미지와 경로를 쓰도록 한 곳에서 관리한다.
ARG PYTHON_IMAGE=python:3.12-slim-bookworm

# =========================
# 1. Builder stage
# - 운영 의존성 설치
# - venv 생성
# =========================
FROM ${PYTHON_IMAGE} AS builder

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

# runtime에 그대로 복사할 운영 venv를 만든다.
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

WORKDIR /build

# 운영 의존성은 해시 고정된 requirements.txt 기준으로 설치한다.
COPY requirements.txt .
RUN pip install --require-hashes -r requirements.txt

# =========================
# 2. Test stage
# - 코드 검사
# - 테스트 실행
# =========================
FROM builder AS test

# 테스트/린트용 dev 의존성은 test stage에만 설치한다.
COPY requirements-dev.txt .
RUN pip install --require-hashes -r requirements-dev.txt

WORKDIR /app

# pyproject.toml의 ruff/pytest 설정을 로컬 개발 환경과 동일하게 적용한다.
COPY pyproject.toml .
COPY app ./app
COPY tests ./tests

# 최종 이미지 빌드 시 테스트가 반드시 실행되도록 통과 표시 파일을 만든다.
RUN ruff check app tests \
 && pytest -q \
 && touch /tmp/.tests-passed

# =========================
# 3. Runtime stage
# - 운영용 최종 이미지
# - dev 의존성 없이 운영 venv와 app 코드만 포함
# =========================
FROM ${PYTHON_IMAGE} AS runtime

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH="/opt/venv/bin:$PATH"

# FastAPI 애플리케이션은 root 권한이 필요 없으므로 non-root 사용자로 실행한다.
RUN groupadd --system --gid 1001 app \
 && useradd --system --uid 1001 --gid app app

# test stage가 성공해야만 최종 이미지가 만들어지도록 한다.
COPY --from=test /tmp/.tests-passed /tmp/.tests-passed

# 운영 의존성만 설치된 venv를 복사한다.
COPY --from=builder /opt/venv /opt/venv

WORKDIR /app

# 운영 이미지에는 테스트 코드를 포함하지 않는다.
COPY app ./app

USER app

# 문서화용 포트 선언. 실제 노출은 compose/ECS 설정에서 결정한다.
EXPOSE 8000

# workers는 v1 메모리 예산을 고려해 1개로 제한한다.
# graceful shutdown 시간은 compose/ECS stop timeout보다 짧게 맞춘다.
CMD ["uvicorn", "app.main:app", \
     "--host", "0.0.0.0", \
     "--port", "8000"]

```

- builder stage에 운영 의존성만 설치 → runtime에 FastAPI 실행에 필요한 패키지만 들어가도록 함
- test stage는 테스트용 의존성을 따로 설치
    
    ```docker
    ruff check
    → 코드 스타일/기본 오류 검사
    
    pytest
    → 테스트 실행
    
    touch /tmp/.tests-passed
    → 테스트 통과 표시 파일 생성
    ```
    
- runtime stage에는 dev 의존성을 넣지 않음 → 이미지 축소 및 보안 스캔 대상 축소
- test stage 성공해야 이미지 만들어지는 구조 — CI에서 별도의 테스트가 없기 때문
- Uvicorn worker는 1개로 제한 → v1은 다른 컨테이너들과 같은 EC2에서 뜨는 구조이므로 메모리를 아끼기 위함 — docker-compose.yml에 명시

## 3. FE Dockerfile

```docker
1. builder stage
→ 의존성 설치
→ lint
→ Next.js production build
→ .next/standalone 생성

2. runtime stage
→ 실행에 필요한 파일만 복사
→ non-root 사용자로 Next.js SSR 서버 실행
```

```docker
# builder와 runtime이 같은 Node 버전을 쓰도록 한 곳에서 관리
ARG NODE_IMAGE=node:24-bookworm-slim

# ============ 1단계: 검사 + 빌드 (CI가 검증하는 단계) ============
FROM ${NODE_IMAGE} AS builder
WORKDIR /app
ENV NEXT_TELEMETRY_DISABLED=1

# Node 24에는 corepack이 들어 있음 → pnpm 활성화
RUN corepack enable

# (1) 의존성 목록만 먼저 → 코드만 바뀐 PR은 설치 단계를 캐시에서 재사용
COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile

# (2) 코드 복사 (.dockerignore 필수)
COPY . .

# (3) 린트 → 빌드(타입 검사 포함). 하나라도 실패하면 이미지가 안 만들어짐
RUN pnpm lint
RUN pnpm build

# ============ 2단계: 런타임 ============
FROM ${NODE_IMAGE} AS runtime
WORKDIR /app

ENV NODE_ENV=production \
    NEXT_TELEMETRY_DISABLED=1 \
    PORT=3000 \
    HOSTNAME=0.0.0.0

RUN groupadd --system --gid 1001 nextjs \
 && useradd  --system --uid 1001 --gid nextjs nextjs

# standalone = 실행에 필요한 파일만 추려진 폴더
COPY --from=builder /app/.next/standalone ./
# standalone에 기본으로 안 들어가는 두 폴더
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public

# Next.js가 실행 중 캐시를 쓰는 폴더만 쓰기 권한 부여
RUN mkdir -p .next/cache && chown nextjs:nextjs .next/cache

USER nextjs
EXPOSE 3000

CMD ["node", "server.js"]
```

- `next.config.ts` → standalone 필요
- t3.medium 한 대에 여러 컨테이너가 같이 올라가는 구조 → FE 이미지가 불필요하게 커지거나 dev dependency가 섞이면 손해
    - `output: 'standalone'`은 실행에 필요한 파일만 남겨서 이미지 크기와 배포 부담을 줄임
- lock 파일 불일치 시 CI 실패
- `pnpm lint` 별도 실행 — Next.js 16에서 `next build`가 lint를 대신하지 않음
- Next.js가 런타임에 캐시를 쓸 수 있어서 해당 폴더 쓰기 권한 부여

*dockerignore — 추후 조정 가능

```docker
# Git
.git
.gitignore

# Dependencies
node_modules

# Next.js build outputs
.next
out

# Logs
npm-debug.log*
yarn-debug.log*
pnpm-debug.log*
*.log

# Environment / secrets
.env
.env.*
!.env.example

# Local caches
.cache
.turbo
.vercel

# Test / coverage
coverage
playwright-report
test-results

# IDE / editor
.idea
.vscode
*.iml

# OS files
.DS_Store
Thumbs.db

# Docker
Dockerfile*
docker-compose*.yml
docker-compose*.yaml

# Documentation / local notes
README.local.md
```

## 4. Crawler Dockerfile

- 배치 작업 — 하루 한 번 EventBridge가 Fargate Task를 실행
- 브라우저 없이 동작하는 작고 단순한 일회성 Python 실행 이미지를 만드는 것이 목표

```docker
1. builder stage
→ Python 가상환경 생성
→ 운영 의존성 설치

2. runtime stage
→ 운영 의존성이 설치된 가상환경 복사
→ 크롤러 코드 복사
→ non-root 사용자로 크롤러 실행
```

*별도의 test stage X → 크롤러 CI에서 저장된 BFF 응답 JSON fixture를 사용해 파싱 테스트를 먼저 실행하고,테스트를 통과한 경우에만 최종 이미지를 빌드하여 ECR에 push한다.

```docker
# builder와 runtime이 동일한 Python/OS를 사용해야 builder에서 만든 venv를 runtime에서 안전하게 실행할 수 있다.
ARG PYTHON_IMAGE=python:3.12-slim-bookworm

# =========================
# 1. Builder
# 운영에 필요한 Python 패키지만 설치한다.
# =========================
FROM ${PYTHON_IMAGE} AS builder

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

# 애플리케이션 전용 가상환경을 만든다.
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

WORKDIR /build

# 소스보다 requirements를 먼저 복사해서
# 코드만 변경된 경우 의존성 설치 레이어를 재사용한다.
COPY requirements.txt .

# wheel이 제공되는 패키지만 설치한다.
# 이 명령이 성공하면 gcc/build-essential 같은 컴파일러가 필요 없다.
RUN pip install \
      --require-hashes \
      --only-binary=:all: \
      -r requirements.txt

# =========================
# 2. Runtime
# Python, 운영 패키지, 크롤러 코드만 포함한다.
# =========================
FROM ${PYTHON_IMAGE} AS runtime

# Git SHA는 이미지 태그와 별개다.
# CI에서 전체 SHA를 전달하면 이미지 내부에도 원본 커밋을 기록할 수 있다.
ARG GIT_SHA=unknown
LABEL org.opencontainers.image.revision=$GIT_SHA

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH="/opt/venv/bin:$PATH" \
    HOME=/home/crawler

# 크롤러가 root 권한으로 실행될 이유가 없으므로 전용 사용자를 만든다.
RUN groupadd --system --gid 1001 crawler \
 && useradd --system --uid 1001 --gid crawler \
      --create-home crawler

# builder에서 설치한 운영용 Python 패키지만 가져온다.
COPY --from=builder /opt/venv /opt/venv

WORKDIR /app

# 테스트 코드와 로컬 fixture는 CI에서만 사용하고
# 운영 이미지에는 실제 크롤러 코드만 넣는다.
COPY --chown=crawler:crawler crawler ./crawler

USER crawler

# 서버가 아니라 한 번 실행 후 종료되는 배치 작업이다.
# 정상 완료는 exit 0, 실패는 0이 아닌 종료 코드를 반환해야 한다.
CMD ["python", "-m", "crawler.main"]
```

*EC2에서 계속 떠 있는 서버 컨테이너는 한 번 이미지를 받아두면 Docker layer cache를 재사용 가능하지만,
**Fargate는 매번 새 task → ECR pull → 컨테이너 실행 → 작업 끝나면 사라짐**

⇒ 이미지 크기, 안정성, 시작 시간이 중요

- **멀티스테이지 빌드**
    
    `builder` 단계에서 Python 가상환경과 운영 의존성을 설치하고, `runtime` 단계에는 완성된 가상환경과 크롤러 코드만 복사 — 빌드 과정에서 생기는 불필요한 파일을 제외해 최종 이미지를 작고 단순하게 유지한다
    
- **동일한 베이스 이미지 사용**
    
    builder와 runtime 모두 `python:3.12-slim-bookworm`을 사용
    
- **Docker 레이어 캐시 활용**
    
    자주 변경되는 소스 코드보다 `requirements.txt`를 먼저 복사하고 의존성을 설치 → 의존성이 변경되지 않았다면 기존 설치 레이어를 재사용하므로 이미지 빌드 시간이 줄어듬
    
- **wheel 패키지만 설치**
    - `-only-binary=:all:`을 사용해 미리 컴파일된 wheel 패키지만 설치합니다. 빌드가 성공한다면 `gcc`, `make`, `build-essential` 같은 컴파일 도구가 필요하지 않아 이미지 구성이 단순해진다.
- **의존성 해시 검증**
    - `-require-hashes`로 다운로드한 패키지가 `requirements.txt`에 기록된 파일과 동일한지 확인합니다. 예상하지 않은 패키지나 변조된 파일이 설치되는 위험을 줄이기 위한 설정
- **non-root 실행**
    
    전용 `crawler` 사용자로 실행해 애플리케이션에 문제가 생겼을 때 컨테이너 내부에서 사용할 수 있는 권한을 제한
    
- **배치 실행 방식**
    
    크롤러는 요청을 계속 받는 서버가 아니라 데이터를 수집한 뒤 종료되는 일회성 작업입니다. 따라서 `EXPOSE`나 HTTP healthcheck는 필요하지 않고, 정상 완료는 `exit 0`, 실패는 0이 아닌 종료 코드로 알리는 방향으로 설계
    
- **Git SHA 기록**
    
    ECR 이미지 태그에는 짧은 Git SHA를 사용하고, 이미지 label에는 전체 Git SHA를 기록합니다. 이를 통해 실행 중인 이미지가 어떤 커밋에서 만들어졌는지 확인하고 이전 이미지로 쉽게 롤백 가능

---


## 5. Docker-compose.yaml

<h2><strong>네트워크 분리</strong></h2>
<ul>
<li><code>app-network</code>: nginx, nextjs, spring, fastapi 애플리케이션 계층 통신 네트워크</li>
<li><code>db-network</code>: fastapi, postgresql DB에 접근하기 위해 분리해놓은 네트워크</li>
</ul>
<h2><strong>의존성 체인</strong></h2>
<ul>
<li>단순 depends_on(컨테이너 생성 순서만 보장)이 아니라 <code>condition: service_healthy</code>를 써서, <strong>healthcheck를 통과해야만</strong> 다음 서비스가 시작한다. DB 커넥션이 아직 안 열렸는데 fastapi가 뜨거나, fastapi가 안 떴는데 spring이 뜨는 상황을 막기 위함.</li>
<li>단, 이 체크는 <strong>최초 기동 시 1회</strong>만 적용된다. 떠 있는 도중 하위 서비스가 죽어도 상위 서비스가 같이 내려가거나 재시작되진 않는다</li>
</ul>
<h3><strong>nginx</strong></h3>
<ul>
<li>유일하게 ports로 80/443을 호스트에 노출. 나머지는 다 expose만 써서 외부 진입점을 nginx 하나로 강제.</li>
<li>이미지 리소스(0.5 cpu / 256M)가 다른 서비스보다 작은 이유: 단순 리버스 프록시라 요청을 처리하지 않고 전달만 하므로 CPU/메모리 사용량이 적음.</li>
</ul>
<h3><strong>nextjs</strong></h3>
<ul>
<li><code>max-old-space-size=384</code>: V8은 컨테이너 memory limit(cgroup)을 인식하지 못하고 호스트 전체 메모리 기준으로 힙을 잡으려 하므로, 컨테이너 limit(512M)의 약 75%로 명시적 상한을 걸어 OOMKilled를 방지.</li>
</ul>
<h3><strong>spring</strong></h3>
<ul>
<li><code>JAVA_TOOL_OPTIONS</code>: <code>XX:+UseContainerSupport</code>로 JVM이 cgroup limit을 인식하게 하고, <code>XX:MaxRAMPercentage=75.0</code>으로 힙 상한을 고정 MB가 아니라 limit 대비 비율로 잡음.</li>
<li>메타스페이스는 비율 옵션이 없어 <code>XX:MaxMetaspaceSize=192m</code>로 절대값 지정 (없으면 클래스 로딩이 많은 Spring 특성상 무제한으로 늘어날 수 있음).</li>
<li>리소스 (1 cpu / 1G): JVM 자체의 기본 오버헤드(메타스페이스, JIT, GC)가 Node/Python보다 크기 때문.</li>
</ul>
<h3><strong>fastapi</strong></h3>
<ul>
<li><code>WEB_CONCURRENCY=1</code>: Python은 JVM/Node처럼 힙 상한을 거는 옵션이 없어서, 워커 프로세스 수 자체를 제한하는 게 메모리 통제의 핵심</li>
<li><code>MALLOC_ARENA_MAX=2</code>: glibc malloc이 멀티스레드 환경에서 락 경합을 줄이려 아레나를 계속 늘리는데, 그 과정에서 파편화로 실사용량보다 훨씬 큰 RSS를 점유하게 됨 (컨테이너 OOMKilled의 흔한 원인). 아레나 수를 2개로 제한해 방지.</li>
</ul>
<h3><strong>postgresql</strong></h3>
<ul>
<li><code>command</code>의 postgres 튜닝 파라미터는 컨테이너 limit(1G) 기준: <code>shared_buffers</code>는 전체의 ~25%, <code>effective_cache_size</code>는 실제 할당이 아니라 쿼리 플래너 힌트값, <code>work_mem</code>은 커넥션당 소모라 낮게 유지.</li>
</ul>
<h3><strong>certbot</strong></h3>
<ul>
<li><code>profiles: [&quot;ssl&quot;]</code>로 지정해 <code>docker compose up</code> 시 자동 실행되지 않게 함. 인증서 발급/갱신은 상시 필요한 작업이 아니라 명시적으로 호출할 때만 필요하기 때문.</li>
<li>nginx와 볼륨(<code>certbot-certs</code>, <code>certbot-challenge</code>)을 공유: 발급된 인증서를 nginx가 읽어야 하고, HTTP-01 challenge 검증 요청도 nginx가 응답해야 하기 때문.</li>
</ul>
<h2><strong>공통 패턴</strong></h2>

패턴 | 이유
-- | --
health check | 베이스 이미지(slim/noble)에 wget/curl이 기본 설치돼 있지 않음. 패키지를 추가 설치하느니 이미 있는 런타임으로 대체해 이미지 크기를 줄임
graceful shutdown | SIGTERM을 받은 프로세스가 정상 종료를 마칠 시간을 먼저 확보하고, 그래도 안 끝나면 Docker가 SIGKILL로 강제 종료
logging | 운영에서 CloudWatch Logs로 중앙 수집하기 위함.
image + build 동시 지정 (nextjs/spring/fastapi) | 운영은 CI가 미리 push한 ECR 이미지를 pull, 로컬은 그 이미지가 없으므로 같은 파일로 자동 로컬 빌드 (이미지가 로컬에 이미 있으면 빌드를 건너뜀)



```docker
name: lookddak

networks:
  app-network:
    driver: bridge
  db-network:
    driver: bridge

volumes:
  postgresql-data:
    name: lookddak-postgresql-data
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /srv/lookddak/postgresql
  certbot-certs:
    name: lookddak-certbot-certs
  certbot-challenge:
    name: lookddak-certbot-challenge

services:
  nginx:
    image: nginx:1.27-alpine
    container_name: lookddak-nginx
    restart: always
    ports:
      - "80:80"
      - "443:443"
    networks:
      - app-network
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://127.0.0.1/healthz"]
      interval: 30s
      timeout: 5s
      retries: 3
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - certbot-certs:/etc/nginx/ssl:ro
      - certbot-challenge:/var/www/certbot:ro
    ulimits:
      nofile: { soft: 65535, hard: 65535 }
    environment:
      TZ: KST-9
    depends_on:
      nextjs:
        condition: service_healthy
      spring:
        condition: service_healthy
    logging:
      driver: awslogs
      options:
        awslogs-region: ap-northeast-2
        awslogs-group: /lookddak/prod/nginx
        awslogs-create-group: "false"
        tag: "{{.Name}}/{{.ID}}"
        mode: non-blocking
        max-buffer-size: "4m"
        cache-max-size: "10m"
        cache-max-file: "3"
        cache-compress: "true"
    stop_grace_period: 15s
    deploy:
      resources:
        limits:
          cpus: "0.5"
          memory: 256M

  nextjs:
    image: "${ECR_REGISTRY:?ECR_REGISTRY is required}/lookddak-nextjs:${NEXTJS_IMAGE_TAG:?NEXTJS_IMAGE_TAG is required}"
    container_name: lookddak-nextjs
    restart: always
    expose:
      - "3000"
    networks:
      - app-network
    depends_on:
      spring:
        condition: service_healthy
    environment:
      API_BASE_URL: "${API_BASE_URL:-}"
      NEXT_PUBLIC_API_BASE_URL: "${NEXT_PUBLIC_API_BASE_URL:?NEXT_PUBLIC_API_BASE_URL is required}"
      NODE_OPTIONS: "--max-old-space-size=384"
      NODE_ENV: production
      TZ: KST-9
    healthcheck:
      # 임시 조치: FE 코드에 /health 라우트가 없어서 계속 404로 unhealthy 처리됨.
      # 라우트 추가 전까지 HTTP 체크 대신 3000번 포트 TCP 연결만 확인한다.
      # 라우트 생기면 아래 원래 방식으로 되돌릴 것.
      # test: ["CMD", "node", "-e", "require('http').get('http://localhost:3000/health', (r) => process.exit(r.statusCode === 200 ? 0 >
      test: ["CMD", "node", "-e", "require('net').createConnection(3000, 'localhost').on('connect', function(){this.end(); process.exi>
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
    logging:
      driver: awslogs
      options:
        awslogs-region: ap-northeast-2
        awslogs-group: /lookddak/prod/nextjs
        awslogs-create-group: "false"
        tag: "{{.Name}}/{{.ID}}"
        mode: non-blocking
        max-buffer-size: "4m"
        cache-max-size: "10m"
        cache-max-file: "3"
        cache-compress: "true"
    stop_grace_period: 30s
    deploy:
      resources:
        limits:
          cpus: "0.5"
          memory: 512M

  spring:
    image: "${ECR_REGISTRY:?ECR_REGISTRY is required}/lookddak-spring:${SPRING_IMAGE_TAG:?SPRING_IMAGE_TAG is required}"
    container_name: lookddak-spring
    restart: always
    expose:
      - "8080"
    networks:
      - app-network
    depends_on:
      fastapi:
        condition: service_healthy
    environment:
      DB_URL: "${DB_URL:-}"
      DB_USERNAME: "${DB_USERNAME:-}"
      DB_PASSWORD: "${DB_PASSWORD:-}"
      JWT_SECRET: "${JWT_SECRET:-}"
      AI_INTERNAL_API_KEY: "${AI_INTERNAL_API_KEY:-}"
      AI_SERVER_URL: "${AI_SERVER_URL:?AI_SERVER_URL is required}"
      AWS_S3_BUCKET: "${S3_BUCKET:?S3_BUCKET is required}"
      CORS_ALLOWED_ORIGINS: "${CORS_ALLOWED_ORIGINS:-}"
      SENTRY_DSN: "${SENTRY_DSN:-}"
      AWS_REGION: ap-northeast-2
      SPRING_PROFILES_ACTIVE: prod
      JAVA_TOOL_OPTIONS: "-XX:MaxRAMPercentage=75.0 -XX:InitialRAMPercentage=25.0 -XX:MaxMetaspaceSize=192m -XX:+UseContainerSupport ->
      TZ: KST-9
    healthcheck:
      # 임시 조치: /actuator/health를 쓰려면 spring-boot-starter-actuator 의존성이
      # 필요한데 build.gradle에 아직 없어서 HTTP 체크 대신 8080번 포트가 열려있는지
      # (TCP 연결)만 확인한다. 프로세스 생존만 확인하고 실제 헬스 상태는 검증 안 함
      # — actuator 의존성이 추가되면 아래 원래 방식으로 되돌릴 것.
      # test: ["CMD", "bash", "-c", "exec 3<>/dev/tcp/localhost/8080 && printf 'GET /actuator/health HTTP/1.1\\r\\nHost: localhost\\r\>
      test: ["CMD", "bash", "-c", "exec 3<>/dev/tcp/localhost/8080"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 40s
    logging:
      driver: awslogs
      options:
        awslogs-region: ap-northeast-2
        awslogs-group: /lookddak/prod/spring
        awslogs-create-group: "false"
        tag: "{{.Name}}/{{.ID}}"
        mode: non-blocking
        max-buffer-size: "4m"
        cache-max-size: "10m"
        cache-max-file: "3"
        cache-compress: "true"
    stop_grace_period: 30s
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 1G

  fastapi:
    image: "${ECR_REGISTRY:?ECR_REGISTRY is required}/lookddak-fastapi:${FASTAPI_IMAGE_TAG:?FASTAPI_IMAGE_TAG is required}"
    container_name: lookddak-fastapi
    restart: always
    expose:
      - "8000"
    networks:
      - app-network
      - db-network
    depends_on:
      postgresql:
        condition: service_healthy
    environment:
      DATABASE_URL: "${DATABASE_URL:-}"
      CHECKPOINT_DSN: "${CHECKPOINT_DSN:-}"
      INTERNAL_API_KEY: "${INTERNAL_API_KEY:-}"
      POSTGRES_DB: "${POSTGRES_DB:-}"
      POSTGRES_PASSWORD: "${POSTGRES_PASSWORD:-}"
      RUNWARE_VTON_API_KEY: "${RUNWARE_VTON_API_KEY:-}"
      RUNWARE_LLM_API_KEY: "${RUNWARE_LLM_API_KEY:-}"
      OPENAI_API_KEY: "${OPENAI_API_KEY:-}"
      S3_BUCKET: "${S3_BUCKET:?S3_BUCKET is required}"
      AWS_REGION: "${AWS_REGION:-ap-northeast-2}"
      WEB_CONCURRENCY: "1"
      MALLOC_ARENA_MAX: "2"
      UVICORN_TIMEOUT_GRACEFUL_SHUTDOWN: "30"
      TZ: KST-9
    healthcheck:
      # 임시 조치: /health 라우트가 앱에 아직 없어서 HTTP 체크 대신 8000번 포트가
      # 열려있는지(TCP 연결)만 확인한다. 프로세스 생존만 확인하고 실제 요청
      # 처리 여부는 검증하지 않음 — /health가 추가되면 원래 방식으로 되돌릴 것.
      test: ["CMD", "python", "-c", "import socket; socket.create_connection(('localhost', 8000), 3).close()"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
    logging:
      driver: awslogs
      options:
        awslogs-region: ap-northeast-2
        awslogs-group: /lookddak/prod/fastapi
        awslogs-create-group: "false"
        tag: "{{.Name}}/{{.ID}}"
        mode: non-blocking
        max-buffer-size: "4m"
        cache-max-size: "10m"
        cache-max-file: "3"
        cache-compress: "true"
    stop_grace_period: 40s
    deploy:
      resources:
        limits:
          cpus: "0.5"
          memory: 2G

  postgresql:
    image: pgvector/pgvector:0.8.6-pg16-bookworm
    container_name: lookddak-postgresql
    restart: always
    expose:
      - "5432"
    networks:
      - db-network
    environment:
      POSTGRES_DB: "${POSTGRES_DB:-}"
      POSTGRES_USER: "${POSTGRES_USER:-}"
      POSTGRES_PASSWORD: "${POSTGRES_PASSWORD:-}"
      PGDATA: /var/lib/postgresql/data/pgdata
      TZ: KST-9
    command: >
      postgres
      -c shared_buffers=256MB
      -c effective_cache_size=768MB
      -c maintenance_work_mem=64MB
      -c work_mem=8MB
    volumes:
      - postgresql-data:/var/lib/postgresql/data
      - ./postgresql/initdb/01-schema.sql:/docker-entrypoint-initdb.d/01-schema.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 3
      start_period: 30s
    logging:
      driver: awslogs
      options:
        awslogs-region: ap-northeast-2
        awslogs-group: /lookddak/prod/postgresql
        awslogs-create-group: "false"
        tag: "{{.Name}}/{{.ID}}"
        mode: non-blocking
        max-buffer-size: "4m"
        cache-max-size: "10m"
        cache-max-file: "3"
        cache-compress: "true"
    stop_grace_period: 30s
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
        reservations:
          memory: 512M

  certbot:
    image: certbot/certbot:v5.8.0
    container_name: lookddak-certbot
    profiles: ["ssl"]
    volumes:
      - certbot-certs:/etc/letsencrypt:rw
      - certbot-challenge:/var/www/certbot:rw

```
