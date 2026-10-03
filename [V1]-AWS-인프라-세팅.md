
<img width="849" height="515" alt="image" src="https://github.com/user-attachments/assets/3a400fa0-37dc-4b0d-9249-8e78ce809222" />


## 1. VPC 설정
```
lookddak-prod-vpc (10.20.0.0/16)
├── lookddak-prod-public-a
│   ├── 10.20.1.0/24
│   ├── ap-northeast-2a
│   └── EC2 + Fargate 배치 예정
│
├── lookddak-prod-private-db-a
│   ├── 10.20.11.0/24
│   └── ap-northeast-2a
│
└── lookddak-prod-private-db-c
    ├── 10.20.12.0/24
    └── ap-northeast-2c
```

\*RDS DB Subnet Group은 Single-AZ RDS라도 서로 다른 가용 영역의 서브넷을 최소 2개 요구

| 서브넷                          | CIDR            | 가용 영역             | 배치            |
| ---------------------------- | --------------- | ----------------- | ------------- |
| `lookddak-prod-public-a`     | `10.20.1.0/24`  | `ap-northeast-2a` | EC2 + Fargate |
| `lookddak-prod-private-db-a` | `10.20.11.0/24` | `ap-northeast-2a` | RDS 후보        |
| `lookddak-prod-private-db-c` | `10.20.12.0/24` | `ap-northeast-2c` | RDS 후보        |

## 2. 보안 그룹 생성

### `lookddak-prod-app-sg`

인바운드

| 프로토콜 | 포트   | Source       | 용도                               |
| ---- | ---- | ------------ | -------------------------------- |
| TCP  | 80   | `0.0.0.0/0`  | HTTP 접속, HTTPS 리다이렉트, Certbot 인증 |
| TCP  | 443  | `0.0.0.0/0`  | 실제 HTTPS 서비스                     |
| TCP  | 5432 | `crawler-sg` | Fargate 크롤러가 EC2 PostgreSQL에 저장  |

아웃바운드

| 프로토콜 | 포트   | Destination | 용도                               |
| ---- | ---- | ----------- | -------------------------------- |
| TCP  | 80   | `0.0.0.0/0` | Ubuntu 패키지 저장소 등 초기 설치           |
| TCP  | 443  | `0.0.0.0/0` | ECR, SSM, CloudWatch, S3, 외부 API |
| TCP  | 3306 | `db-sg`     | Spring Boot에서 RDS MySQL 접근       |

`80` 아웃바운드는 서버 구축이 끝난 뒤 실제 사용 여부를 확인하고 제거

### `lookddak-prod-crawler-sg`

인바운드X — 외부 요청 받지 않음

아웃바운드

| 프로토콜 | 포트   | Destination | 용도                                 |
| ---- | ---- | ----------- | ---------------------------------- |
| TCP  | 80   | `0.0.0.0/0` | HTTP 크롤링 대상 접근                     |
| TCP  | 443  | `0.0.0.0/0` | HTTPS 크롤링, ECR, CloudWatch, 외부 API |
| TCP  | 5432 | `app-sg`    | EC2 PostgreSQL에 크롤링 결과 저장          |

### `lookddak-prod-db-sg`

인바운드

| 프로토콜 | 포트   | Source   | 용도                         |
| ---- | ---- | -------- | -------------------------- |
| TCP  | 3306 | `app-sg` | EC2의 Spring Boot에서만 RDS 접근 |

아웃바운드 X

<h2>3. EC2 세팅</h2>
<ul>
<li>
<p>t4g.medium</p>
<ul>
<li>동일한 2 vCPU·4GB에서 서울 리전 기준 약 20% 저렴</li>
</ul>

항목 | t3.medium | t4g.medium
-- | -- | --
CPU 아키텍처 | x86_64 | ARM64 Graviton2
vCPU / 메모리 | 2 / 4GiB | 2 / 4GiB
네트워크 | 최대 5Gbps | 최대 5Gbps
서울 리전 시간당 비용 | 약 $0.052 | 약 $0.0416
월 비용(730시간) | 약 $37.96 | 약 $30.37
월 절감액 |   | 약 $7.59, 20%


<ul>
<li>동일한 메모리와 네트워크 사양을 더 낮은 비용에 사용할 수 있음</li>
</ul>
</li>
</ul>
<!-- notionvc: 4bdf0b94-5899-4391-be42-2cad673d3ae8 -->

### 3-1. IAM 세팅 및 EIP 할당
```
인스턴스 프로파일: ec2-ssm
└── IAM 역할: ec2-ssm
    └── 정책: AmazonSSMManagedInstanceCore
```

### 3-2. EC2 생성

| 설정             | 결정                                  |
| -------------- | ----------------------------------- |
| 이름             | `lookddak-app-v1`                   |
| 리전             | `ap-northeast-2`                    |
| AMI            | 최신 공식 Ubuntu Server 24.04 LTS ARM64 |
| 인스턴스           | `t4g.medium`, On-Demand             |
| CPU 크레딧        | Unlimited                           |
| 키 페어           | 없음                                  |
| VPC            | `lookddak-prod-vpc`                 |
| 서브넷            | `lookddak-prod-public-a`            |
| 가용 영역          | `ap-northeast-2a`                   |
| 보안 그룹          | `lookddak-prod-app-sg`              |
| IAM 프로파일       | `ec2-ssm`                           |
| 공인 IP          | 자동 할당하지 않고 EIP 연결                   |
| IMDS           | 활성화, V2만 허용                         |
| IMDS hop limit | `2`                                 |
| 메타데이터 태그 접근    | 비활성화                                |
| 종료 동작          | 중지                                  |
| 종료 방지          | 활성화                                 |
| 중지 방지          | 비활성화                                |
| 테넌시            | 기본 공유 하드웨어                          |

### 3-3. 운영 도구 세팅 및 운영 파일 세팅

- Ubuntu 패키지 인덱스와 보안 패치를 적용
- Docker 공식 APT 저장소에서 ARM64 Docker Engine을 설치
- `docker-ce`, `containerd`, Buildx, Compose v2 플러그인을 설치
- AWS CLI v2 ARM64와 `curl`, `jq`, `unzip`, `ca-certificates`, `gnupg`, `util-linux`를 준비
  | 도구                | 필요한 이유                                    |
  | ----------------- | ----------------------------------------- |
  | AWS CLI v2 ARM64  | ECR 로그인, Parameter Store 조회, S3 확인        |
  | `curl`            | Nginx와 서비스 HTTP 응답 확인                     |
  | `jq`              | AWS CLI가 반환한 JSON에서 필요한 값을 추출             |
  | `unzip`           | 압축된 AWS CLI 설치 파일 해제                      |
  | `ca-certificates` | Docker·ECR·AWS의 HTTPS 인증서 검증              |
  | `gnupg`           | Docker 공식 APT 저장소의 서명 검증                  |
  | `util-linux`      | `lsblk`, `findmnt`, `mount`, `flock` 등 제공 |
- Docker 서비스를 부팅 시 자동 시작하도록 설정

#### **i. 파일 구조**
```bash
/opt/lookddak/
├── .env
├── .env.example
├── docker-compose.yaml
├── nginx/
│   └── conf.d/
│       └── default.conf
└── scripts/
    └── deploy.sh

/srv/lookddak/
└── postgresql/
```

- `deploy.sh` 설계 문서대로 변경할 예정

- 추후 추가

  ```swift
  /srv/lookddak/certbot/conf
  /srv/lookddak/certbot/www
  ```

- 루트 EBS 사용

- `/opt/lookddak/nginx/conf.d`와 영구 데이터 디렉터리를 생성

- 운영용 `docker-compose.yaml` 배치

- 기존 `nginx/conf.d/default.conf`를 배치

- 앱 Dockerfile과 `docker-compose-local.yml`은 EC2에 복사하지 않음

#### ii. Docker volume
```bash
/var/lib/docker/volumes/
├── lookddak-certbot-certs/
│   └── _data/
└── lookddak-certbot-challenge/
    └── _data/
```

- env.example

  ```ini
  # Copy to .env only after production values are prepared.
  # Never commit the real .env file.

  AWS_REGION=ap-northeast-2
  ECR_REGISTRY=686496667254.dkr.ecr.ap-northeast-2.amazonaws.com
  S3_BUCKET=lookddak-prod-images-686496667254-ap-northeast-2

  NEXTJS_IMAGE_TAG=
  SPRING_IMAGE_TAG=
  FASTAPI_IMAGE_TAG=

  CERTBOT_EMAIL=
  DOMAIN=lookddak.com
  ```

- env

  ```yaml
  # AWS / deployment
  AWS_REGION=ap-northeast-2
  ECR_REGISTRY=686496667254.dkr.ecr.ap-northeast-2.amazonaws.com
  S3_BUCKET=lookddak-prod-images-686496667254-ap-northeast-2

  # CI/CD deployment state
  NEXTJS_IMAGE_TAG=ca4b8f5
  SPRING_IMAGE_TAG=989de1d
  FASTAPI_IMAGE_TAG=91a9dae

  # Internal application routing
  API_BASE_URL=http://spring:8080
  CORS_ALLOWED_ORIGINS=https://lookddak.com,https://www.lookddak.com

  # Domain / TLS
  DOMAIN=lookddak.com
  PUBLIC_DOMAIN=lookddak.com
  CERTBOT_EMAIL=dudwlsjoo0725@gmail.com
  ```

## 4. 외부 구성 요소 세팅

### 4-1. S3
```makefile
버킷: lookddak-prod-images-686496667254-ap-northeast-2
리전: ap-northeast-2
Object Ownership: BucketOwnerEnforced
퍼블릭 액세스: 전체 차단
기본 암호화: SSE-S3(AES256)
HTTP 접근: 차단, HTTPS만 허용
버전 관리: 비활성화
```

- Spring Boot가 IAM 역할로 파일 읽기·쓰기
- 프론트엔드에 일정 시간만 유효한 presigned URL 제공

### 4-2. ECR


항목 | 결정
-- | --
리전 | ap-northeast-2
공개 범위 | Private
저장소 | lookddak-nextjs, lookddak-spring, lookddak-fastapi, lookddak-crawler
이미지 태그 | Git commit short SHA(latest tag 사용X)
태그 변경 | IMMUTABLE — 한 번 업로드(Push)된 이미지 태그 덮어쓰기 불가
암호화 | 기본 AES-256
이미지 검사 | Basic scan-on-push


<!-- notionvc: 67168fa9-cbb2-4c07-80be-1171181b9fd2 -->

보관 정책

| 저장소                | 정책                 |
| ------------------ | ------------------ |
| `lookddak-nextjs`  | 태그 이미지 최근 35개 보관   |
| `lookddak-spring`  | 태그 이미지 최근 35개 보관   |
| `lookddak-fastapi` | 태그 이미지 최근 35개 보관   |
| `lookddak-crawler` | 태그 이미지 최근 10개 보관   |
| 공통                 | 태그 없는 이미지는 1일 후 삭제 |

- 네 저장소 모두 `Basic scan-on-push` 사용 — push 직후 운영체제 패키지와 라이브러리 취약점을 검사
- 태그가 없는 이미지가 생성된 지 1일이 지나면 삭제 대상으로 지정
- 태그가 있는 이미지는 저장소별 보관 개수를 초과하면 오래된 이미지부터 삭제

### 4-3. RDS

| 항목            | 추천 설정                           | 설명                          |
| ------------- | ------------------------------- | --------------------------- |
| DB 식별자        | `lookddak-prod-mysql`           | AWS에서 RDS 인스턴스를 구분하는 이름     |
| 엔진            | MySQL Community                 | 현재 설계와 Spring Boot 기준       |
| 버전            | `8.4.11`                        | 현재 서울 리전 최신 8.4 LTS         |
| 초기 DB 이름      | `lookddak`                      | Spring이 사용할 논리 DB           |
| DB 클래스        | `db.t4g.micro`                  | 2 vCPU, 1GiB, V1 비용 최소화     |
| 배포 방식         | Single-AZ                       | V1 비용 절약                    |
| 가용 영역         | `ap-northeast-2a`               | EC2와 같은 AZ                  |
| 스토리지          | gp3 20GiB                       | RDS MySQL gp3의 최소 시작 용량이    |
| 자동 확장         | 활성화, 최대 50GiB                   | 저장공간 부족으로 DB가 멈추는 상황 방지     |
| 암호화           | 활성화, AWS 관리형 RDS 키              | 저장 데이터 암호화, 별도 KMS 비용 없음    |
| 포트            | `3306`                          | MySQL 기본 포트                 |
| 네트워크          | IPv4                            |                             |
| Public access | 비활성화                            | 인터넷에서 RDS 접근 차단             |
| 서브넷 그룹        | `lookddak-prod-db-subnet-group` | 기존 Private DB Subnet A/C 사용 |
| 보안 그룹         | `lookddak-prod-db-sg`           | EC2의 `app-sg`에서만 접근         |

#### **i. 시크릿 관리(Parameter Store 구조)**
```swift
/lookddak/prod/rds/host              String
/lookddak/prod/rds/port              String
/lookddak/prod/rds/database          String

/lookddak/prod/rds/admin/username    String
/lookddak/prod/rds/admin/password    SecureString

/lookddak/prod/rds/app/username      String
/lookddak/prod/rds/app/password      SecureString
```

| 계정               | 용도                                 |
| ---------------- | ---------------------------------- |
| `lookddak_admin` | DB·사용자 생성, 권한 부여, 장애 대응            |
| `lookddak_app`   | Spring Boot가 회원·대화·찜 데이터를 읽고 쓰는 계정 |

- Spring Boot에는 `app` 계정만 제공 — \*추후 마이그레이션 도구 도입될 시, `lookddak_app`에 해당 DB의 DDL 권한까지 부여

#### ii. 백업 및 삭제 보호 설정

| 항목                     | 추천 설정            |
| ---------------------- | ---------------- |
| 자동 백업                  | 활성화              |
| 보관 기간                  | 7일               |
| Point-in-time recovery | 자동 백업과 함께 활성화    |
| 백업 시간                  | 매일 KST 03:00 전후  |
| 인스턴스 삭제 방지             | 활성화              |
| 삭제 시 최종 스냅샷            | 반드시 생성           |
| 스냅샷 태그 복사              | 활성화              |
| 자동 Minor 업데이트          | 비활성화             |
| Major 업데이트             | 자동 적용하지 않음       |
| 유지보수 시간                | 월요일 KST 04:00 전후 |

- Minor update — 보안 패치 및 버그 수정
- Major update — SQL 동작, 제거된 기능, 인증 방식, JDBC 드라이버 설정 등

#### iii. 파라미터 그룹

`lookddak-prod-mysql84-pg`
```ini
require_secure_transport = ON
character_set_server     = utf8mb4
collation_server          = utf8mb4_0900_ai_ci
slow_query_log            = 1
long_query_time           = 2
log_output                = FILE
time_zone                 = UTC
```

- `require_secure_transport`: Spring과 RDS 사이 TLS 연결 강제
- `utf8mb4`: 한글과 이모지 저장
- `slow_query_log`: 2초 이상 걸리는 쿼리 확인
- `UTC`: 서버·DB 내부 시간 통일, 화면에서 KST 변환
- `log_output`: 느린 쿼리를 MySQL 내부 테이블이 아니라 RDS 로그 파일에 기록

#### iv. 로그 및 모니터링

- CloudWatch 기본 RDS 지표 활성화
- `error` 로그 내보내기
- `slowquery` 로그 내보내기
- `general` 로그는 비활성화: 모든 쿼리를 기록해 로그량이 너무 많음
- 로그 그룹 보관 기간 30일
- Database Insights는 Standard 수준만 사용
- CPU, 남은 메모리, DB 연결 수, 남은 스토리지, CPU Credit 알람은 RDS 생성 후 추가

#### vi. 애플리케이션 설정

- JDBC(or JPA) 연결에 TLS 사용
- DB 주소는 IP가 아닌 RDS Endpoint 사용
- DB에는 S3 이미지 URL 전체보다 S3 객체 키 저장

미정

- 마이그레이션 도구 사용 여부(Flyway 등으로 스키마 변경 관리)
- ddl-auto
- HikariCP 최대 연결 수(우선 5\~10개)

### 4-4. Cloudwatch Logs

RDS를 제외한 EC2 내부 Docker 컨테이너 로그를 EC2 외부에 보관하고 조회하기 위한 목적
```bash
/lookddak/prod/nginx
/lookddak/prod/nextjs
/lookddak/prod/spring
/lookddak/prod/fastapi
/lookddak/prod/postgresql
```

| 항목     | 결정                                                    | 이유                                         |
| ------ | ----------------------------------------------------- | ------------------------------------------ |
| 로그 클래스 | `Standard`                                            | Live Tail, metric filter, 일반 조회와 알람 확장에 적합 |
| 보관 기간  | 30일                                                   | V1 장애 분석 기간과 비용 균형                         |
| 삭제 보호  | 활성화 권장                                                | 실수로 그룹 전체가 삭제되는 것을 방지                      |
| 암호화    | CloudWatch 기본 암호화                                     | 기본 AES-256 계열 서버 측 암호화                     |
| 태그     | `Project=lookddak`, `Environment=prod`, `Service=...` | 검색, 비용 분류, IAM 관리                          |
| 리전     | `ap-northeast-2`                                      | EC2와 동일 리전                                 |

수집 방식
```lua
컨테이너 stdout/stderr
        ↓
Docker awslogs 드라이버
        ↓ HTTPS 443
서비스별 CloudWatch 로그 그룹
```

- EC2 아웃바운드 443 포트 사용

- EC2에 `lookddak-prod-ec2-cloudwatch-logs-write` 정책 연결

- **Docker Compose 수정**

  - 로그 그룹 이름에 운영환경 추가
  - Docker `awslogs` 드라이버가 지원하는 `tag`로 변경

  ```yaml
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
      volumes:
        - ./nginx/conf.d:/etc/nginx/conf.d:ro
        - certbot-certs:/etc/nginx/ssl:ro
        - certbot-challenge:/var/www/certbot:ro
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
        NODE_OPTIONS: "--max-old-space-size=384"
        NODE_ENV: production
        TZ: KST-9
      healthcheck:
        test: ["CMD", "node", "-e", "require('http').get('http://localhost:3000/health', (r) => process.exit(r.statusCode === 200 ? 0 : 1)).on('error', () => process.exit(1))"]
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
        AWS_REGION: ap-northeast-2
        SPRING_PROFILES_ACTIVE: prod
        JAVA_TOOL_OPTIONS: "-XX:MaxRAMPercentage=75.0 -XX:InitialRAMPercentage=25.0 -XX:MaxMetaspaceSize=192m -XX:+UseContainerSupport -Dnetworkaddress.cache.ttl=10"
        TZ: KST-9
      healthcheck:
        test: ["CMD", "bash", "-c", "exec 3<>/dev/tcp/localhost/8080 && printf 'GET /actuator/health HTTP/1.1\\r\\nHost: localhost\\r\\nConnection: close\\r\\n\\r\\n' >&3 && grep -q '\"status\":\"UP\"' <&3"]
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
        WEB_CONCURRENCY: "1"
        MALLOC_ARENA_MAX: "2"
        UVICORN_TIMEOUT_GRACEFUL_SHUTDOWN: "30"
        TZ: KST-9
        POSTGRES_HOST: postgresql
        POSTGRES_PORT: "5432"
        POSTGRES_DB: "${POSTGRES_DB:?POSTGRES_DB is required}"
        POSTGRES_USER: "${POSTGRES_USER:?POSTGRES_USER is required}"
        POSTGRES_PASSWORD: "${POSTGRES_PASSWORD:?POSTGRES_PASSWORD is required}"
        DATABASE_URL: "postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@postgresql:5432/${POSTGRES_DB}"
      healthcheck:
        test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:8000/health', timeout=3)"]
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
            memory: 512M

    postgresql:
      image: postgres:16-alpine
      container_name: lookddak-postgresql
      restart: always
      expose:
        - "5432"
      networks:
        - db-network
      environment:
        POSTGRES_DB: "${POSTGRES_DB:?POSTGRES_DB is required}"
        POSTGRES_USER: "${POSTGRES_USER:?POSTGRES_USER is required}"
        POSTGRES_PASSWORD: "${POSTGRES_PASSWORD:?POSTGRES_PASSWORD is required}"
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
            memory: 1G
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

### 4-5. Parameter Store

#### i. RDS

| Parameter 이름                        | 타입           | 컨테이너 전달 | 용도          |
| ----------------------------------- | ------------ | ------- | ----------- |
| `/lookddak/prod/rds/host`           | String       | Spring  | RDS 엔드포인트   |
| `/lookddak/prod/rds/port`           | String       | Spring  | `3306`      |
| `/lookddak/prod/rds/database`       | String       | Spring  | DB 이름       |
| `/lookddak/prod/rds/app/username`   | String       | Spring  | 애플리케이션 계정   |
| `/lookddak/prod/rds/app/password`   | SecureString | Spring  | 애플리케이션 비밀번호 |
| `/lookddak/prod/rds/admin/username` | String       | 전달하지 않음 | 관리자 작업용     |
| `/lookddak/prod/rds/admin/password` | SecureString | 전달하지 않음 | 관리자 작업용     |

#### ii. PostgreSQL

| Parameter 이름                         | 타입           | 전달 대상          |
| ------------------------------------ | ------------ | -------------- |
| `/lookddak/prod/postgresql/database` | String       | PostgreSQL, AI |
| `/lookddak/prod/postgresql/username` | String       | PostgreSQL, AI |
| `/lookddak/prod/postgresql/password` | SecureString | PostgreSQL, AI |



#### iii. Spring

| Parameter 이름                       | 타입           | 환경변수         | 필수 시점          |
| ---------------------------------- | ------------ | ------------ | -------------- |
| `/lookddak/prod/spring/jwt-secret` | SecureString | `JWT_SECRET` | Spring 시작 시 필수 |

#### iv. AI(API\_KEY)

**추가완료**

| Parameter 이름                                  | 타입           | 환경변수                   | 필요 여부   |
| --------------------------------------------- | ------------ | ---------------------- | ------- |
| `/lookddak/prod/fastapi/runware-vton-api-key` | SecureString | `RUNWARE_VTON_API_KEY` | 시작 시 필수 |
| `/lookddak/prod/fastapi/runware-llm-api-key`  | SecureString | `RUNWARE_LLM_API_KEY`  | 시작 시 필수 |

\***추가예정**
```makefile
DATABASE_URL=
PRUNA_API_KEY=
OPENAI_API_KEY=
CHECKPOINT_DSN=
```

### 4-6. IAM 및 EC2 권한 설정

**EC2 IAM 최종 구성(****`ec2-ssm`****)**

| 정책                                        | 용도                              |
| ----------------------------------------- | ------------------------------- |
| `lookddak-prod-ec2-ssm-core`              | SSM 접속과 명령 실행                   |
| `lookddak-prod-ec2-ecr-pull`              | Next.js·Spring·FastAPI 이미지 pull |
| `lookddak-prod-ec2-cloudwatch-logs-write` | 이미 완료                           |
| `lookddak-prod-ec2-s3-images-rw`          | 전용 이미지 버킷 읽기·쓰기                 |
| `lookddak-prod-ec2-parameters-read`       | 런타임에 필요한 Parameter만 읽기          |

### 4-7. Route53 및 **Certbot·HTTPS**

#### i. A 레코드 및 CNAME 생성

| 이름             | 유형    | 값              | 라우팅    | TTL |
| -------------- | ----- | -------------- | ------ | --- |
| `lookddak.com` | A     | `3.35.110.140` | Simple | 300 |
| `www`          | CNAME | `lookddak.com` | Simple | 300 |

- A 레코드와 CNAME 생성 및 외부 DNS 전파 완료

#### ii. 인증서 발급

- 현재 nginx 설정이 다른 컨테이너들 헬스체크 기반해서 뜨도록 되어있음
- 임시 컨테이너 띄워서 인증서 발급 후 도커 볼륨 저장해놓고, 후에 활용하는 방식으로 구현
- 추후 nginx 컨테이너 띄운 후 임시 컨테이너 삭제 후 인증서 사용 예정
```yaml
Route 53 DNS
  ↓
lookddak.com → EC2 EIP
  ↓
임시 Nginx로 도메인 소유권 증명
  ↓
Let's Encrypt 인증서 발급
  ↓
Nginx HTTPS 설정 검사
  ↓
검사 성공 시 default.conf 교체
  ↓
외부에서 HTTPS 최종 확인
```

완료된 구성

- Route 53 → EIP 연결 확인
- 보안 그룹 80/443 확인
- Certbot 이메일 반영
- 인증서·challenge named volume 생성
- HTTP-01 사전 검증 성공
- Let’s Encrypt 인증서 발급
- 인증서 Docker 볼륨 저장 확인
- Nginx HTTPS 설정 적용
- 임시 Nginx 80/443 실행
- TLS 1.2·1.3 연결 및 인증서 검증 성공
- HTTP → HTTPS 및 www → apex 리다이렉트 성공

**`인증서 저장 상태`**
```bash
Certificate Name: lookddak.com
Key Type: ECDSA
SAN:
  - lookddak.com
  - www.lookddak.com
Issuer: Let's Encrypt YE2
유효 시작: 2026-09-22 06:34:46 UTC
만료: 2026-12-21 06:34:45 UTC
```

**`임시 컨테이너`**
```bash
이름: lookddak-nginx-bootstrap
이미지: nginx:1.27-alpine
상태: Up
재시작 정책: unless-stopped
포트:
  80  → 80
  443 → 443
```

#### iii. nginx `default.conf`
```bash
server {
    listen 80;
    server_name lookddak.com www.lookddak.com;

    location ^~ /.well-known/acme-challenge/ {
        root /var/www/certbot;
        default_type text/plain;
        try_files $uri =404;
    }

    location / {
        return 301 https://lookddak.com$request_uri;
    }
}

server {
    listen 443 ssl;
    http2 on;
    server_name www.lookddak.com;

    ssl_certificate /etc/nginx/ssl/live/lookddak.com/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/live/lookddak.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 1d;
    ssl_session_tickets off;

    return 301 https://lookddak.com$request_uri;
}

server {
    listen 443 ssl;
    http2 on;
    server_name lookddak.com;

    ssl_certificate /etc/nginx/ssl/live/lookddak.com/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/live/lookddak.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 1d;
    ssl_session_tickets off;

    resolver 127.0.0.11 valid=10s;

    location /api/ {
        set $spring_upstream spring:8080;
        proxy_pass http://$spring_upstream/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        set $nextjs_upstream nextjs:3000;
        proxy_pass http://$nextjs_upstream;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

남은작업

1. 임시 nginx 제거 후 Compose 전환 후 배포
2. deploy.sh 변경
3. CI/CD 파이프라인 확인