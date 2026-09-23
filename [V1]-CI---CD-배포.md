<h1>1. 이전과 변경 사항</h1>
<h2>Dockerfile</h2>

저장소 | 변경 전 | 변경 후 | 설명
-- | -- | -- | --
FE |   |   | 변경 없음
BE | app.jar | bootJar 산출물 이름 lookddak-be.jar (build.gradle의 archiveFileName) | 백엔드에서 빌드 산출물을 lookddak-be.jar로 명시하여 도커파일 변경
AI | 이 줄 없음 | test stage에 COPY pyproject.toml . 있음 (ruff/pytest 설정을 로컬과 동일하게 적용) | pyproject.toml → ai 팀원이 테스트 관련 설정을 추가하여서 해당 파일 도커파일에서 참고하여 테스트 하도록 수정


<h2>IAM — <code>fe-cd-build-role</code></h2>
<p><strong>Trust policy</strong></p>
<pre><code class="language-json">{
  &quot;Version&quot;: &quot;2012-10-17&quot;,
  &quot;Statement&quot;: [{
    &quot;Effect&quot;: &quot;Allow&quot;,
    &quot;Principal&quot;: {
      &quot;Federated&quot;: &quot;arn:aws:iam::686496667254:oidc-provider/token.actions.githubusercontent.com&quot;
    },
    &quot;Action&quot;: &quot;sts:AssumeRoleWithWebIdentity&quot;,
    &quot;Condition&quot;: {
      &quot;StringEquals&quot;: {
        &quot;token.actions.githubusercontent.com:aud&quot;: &quot;sts.amazonaws.com&quot;,
        &quot;token.actions.githubusercontent.com:sub&quot;: [
          &quot;repo:100-hours-a-week@167328634/KTB4-15th-FE@1344806631:environment:production&quot;,
          &quot;repo:100-hours-a-week@167328634/KTB4-15th-FE@1344806631:ref:refs/heads/feature/cd&quot;,
          &quot;repo:100-hours-a-week@167328634/KTB4-15th-FE@1344806631:ref:refs/heads/main&quot;
        ]
      }
    }
  }]
}
</code></pre>
<p><strong>Permissions policy</strong> (ECR push)</p>
<pre><code class="language-json">{
  &quot;Version&quot;: &quot;2012-10-17&quot;,
  &quot;Statement&quot;: [
    {
      &quot;Sid&quot;: &quot;EcrAuth&quot;,
      &quot;Effect&quot;: &quot;Allow&quot;,
      &quot;Action&quot;: &quot;ecr:GetAuthorizationToken&quot;,
      &quot;Resource&quot;: &quot;*&quot;
    },
    {
      &quot;Sid&quot;: &quot;EcrPush&quot;,
      &quot;Effect&quot;: &quot;Allow&quot;,
      &quot;Action&quot;: [
        &quot;ecr:BatchCheckLayerAvailability&quot;,
        &quot;ecr:GetDownloadUrlForLayer&quot;,
        &quot;ecr:BatchGetImage&quot;,
        &quot;ecr:PutImage&quot;,
        &quot;ecr:InitiateLayerUpload&quot;,
        &quot;ecr:UploadLayerPart&quot;,
        &quot;ecr:CompleteLayerUpload&quot;
      ],
      &quot;Resource&quot;: &quot;arn:aws:ecr:ap-northeast-2:686496667254:repository/lookddak-nextjs&quot;
    }
  ]
}
</code></pre>
<h2>IAM — <code>fe-cd-deploy-role</code></h2>
<p><strong>Trust policy</strong>: 위 build-role과 <code>sub</code> 조건 동일.</p>
<p><strong>Permissions policy</strong> (ECR 조회 + SSM 실행)</p>
<pre><code class="language-json">{
  &quot;Version&quot;: &quot;2012-10-17&quot;,
  &quot;Statement&quot;: [
    {
      &quot;Sid&quot;: &quot;EcrDescribe&quot;,
      &quot;Effect&quot;: &quot;Allow&quot;,
      &quot;Action&quot;: &quot;ecr:DescribeImages&quot;,
      &quot;Resource&quot;: &quot;arn:aws:ecr:ap-northeast-2:686496667254:repository/lookddak-nextjs&quot;
    },
    {
      &quot;Sid&quot;: &quot;SsmSendCommand&quot;,
      &quot;Effect&quot;: &quot;Allow&quot;,
      &quot;Action&quot;: &quot;ssm:SendCommand&quot;,
      &quot;Resource&quot;: [
        &quot;arn:aws:ssm:ap-northeast-2::document/AWS-RunShellScript&quot;,
        &quot;arn:aws:ec2:ap-northeast-2:686496667254:instance/&lt;EC2_INSTANCE_ID&gt;&quot;
      ]
    },
    {
      &quot;Sid&quot;: &quot;SsmGetInvocation&quot;,
      &quot;Effect&quot;: &quot;Allow&quot;,
      &quot;Action&quot;: &quot;ssm:GetCommandInvocation&quot;,
      &quot;Resource&quot;: &quot;*&quot;
    }
  ]
}
</code></pre>
<h2>IAM — <code>be-cd-build-role</code></h2>
<p><strong>Trust policy</strong></p>
<pre><code class="language-json">{
  &quot;Version&quot;: &quot;2012-10-17&quot;,
  &quot;Statement&quot;: [{
    &quot;Effect&quot;: &quot;Allow&quot;,
    &quot;Principal&quot;: {
      &quot;Federated&quot;: &quot;arn:aws:iam::686496667254:oidc-provider/token.actions.githubusercontent.com&quot;
    },
    &quot;Action&quot;: &quot;sts:AssumeRoleWithWebIdentity&quot;,
    &quot;Condition&quot;: {
      &quot;StringEquals&quot;: {
        &quot;token.actions.githubusercontent.com:aud&quot;: &quot;sts.amazonaws.com&quot;,
        &quot;token.actions.githubusercontent.com:sub&quot;: [
          &quot;repo:100-hours-a-week@167328634/KTB4-15th-BE@1344807089:environment:production&quot;,
          &quot;repo:100-hours-a-week@167328634/KTB4-15th-BE@1344807089:ref:refs/heads/feature/cd&quot;,
          &quot;repo:100-hours-a-week@167328634/KTB4-15th-BE@1344807089:ref:refs/heads/main&quot;
        ]
      }
    }
  }]
}
</code></pre>
<p><strong>Permissions policy</strong> (ECR push)</p>
<pre><code class="language-json">{
  &quot;Version&quot;: &quot;2012-10-17&quot;,
  &quot;Statement&quot;: [
    {
      &quot;Sid&quot;: &quot;EcrAuth&quot;,
      &quot;Effect&quot;: &quot;Allow&quot;,
      &quot;Action&quot;: &quot;ecr:GetAuthorizationToken&quot;,
      &quot;Resource&quot;: &quot;*&quot;
    },
    {
      &quot;Sid&quot;: &quot;EcrPush&quot;,
      &quot;Effect&quot;: &quot;Allow&quot;,
      &quot;Action&quot;: [
        &quot;ecr:BatchCheckLayerAvailability&quot;,
        &quot;ecr:GetDownloadUrlForLayer&quot;,
        &quot;ecr:BatchGetImage&quot;,
        &quot;ecr:PutImage&quot;,
        &quot;ecr:InitiateLayerUpload&quot;,
        &quot;ecr:UploadLayerPart&quot;,
        &quot;ecr:CompleteLayerUpload&quot;
      ],
      &quot;Resource&quot;: &quot;arn:aws:ecr:ap-northeast-2:686496667254:repository/lookddak-spring&quot;
    }
  ]
}
</code></pre>
<h2>IAM — <code>be-cd-deploy-role</code></h2>
<p><strong>Trust policy</strong>: 위 build-role과 <code>sub</code> 조건 동일.</p>
<p><strong>Permissions policy</strong> (ECR 조회 + SSM 실행)</p>
<pre><code class="language-json">{
  &quot;Version&quot;: &quot;2012-10-17&quot;,
  &quot;Statement&quot;: [
    {
      &quot;Sid&quot;: &quot;EcrDescribe&quot;,
      &quot;Effect&quot;: &quot;Allow&quot;,
      &quot;Action&quot;: &quot;ecr:DescribeImages&quot;,
      &quot;Resource&quot;: &quot;arn:aws:ecr:ap-northeast-2:686496667254:repository/lookddak-spring&quot;
    },
    {
      &quot;Sid&quot;: &quot;SsmSendCommand&quot;,
      &quot;Effect&quot;: &quot;Allow&quot;,
      &quot;Action&quot;: &quot;ssm:SendCommand&quot;,
      &quot;Resource&quot;: [
        &quot;arn:aws:ssm:ap-northeast-2::document/AWS-RunShellScript&quot;,
        &quot;arn:aws:ec2:ap-northeast-2:686496667254:instance/&lt;EC2_INSTANCE_ID&gt;&quot;
      ]
    },
    {
      &quot;Sid&quot;: &quot;SsmGetInvocation&quot;,
      &quot;Effect&quot;: &quot;Allow&quot;,
      &quot;Action&quot;: &quot;ssm:GetCommandInvocation&quot;,
      &quot;Resource&quot;: &quot;*&quot;
    }
  ]
}
</code></pre>
<h2>IAM — <code>ai-cd-build-role</code></h2>
<p><strong>Trust policy</strong></p>
<pre><code class="language-json">{
  &quot;Version&quot;: &quot;2012-10-17&quot;,
  &quot;Statement&quot;: [{
    &quot;Effect&quot;: &quot;Allow&quot;,
    &quot;Principal&quot;: {
      &quot;Federated&quot;: &quot;arn:aws:iam::686496667254:oidc-provider/token.actions.githubusercontent.com&quot;
    },
    &quot;Action&quot;: &quot;sts:AssumeRoleWithWebIdentity&quot;,
    &quot;Condition&quot;: {
      &quot;StringEquals&quot;: {
        &quot;token.actions.githubusercontent.com:aud&quot;: &quot;sts.amazonaws.com&quot;,
        &quot;token.actions.githubusercontent.com:sub&quot;: [
          &quot;repo:100-hours-a-week@167328634/KTB4-15th-AI@1344805395:environment:production&quot;,
          &quot;repo:100-hours-a-week@167328634/KTB4-15th-AI@1344805395:ref:refs/heads/feature/cd&quot;,
          &quot;repo:100-hours-a-week@167328634/KTB4-15th-AI@1344805395:ref:refs/heads/main&quot;
        ]
      }
    }
  }]
}
</code></pre>
<p><strong>Permissions policy</strong> (ECR push)</p>
<pre><code class="language-json">{
  &quot;Version&quot;: &quot;2012-10-17&quot;,
  &quot;Statement&quot;: [
    {
      &quot;Sid&quot;: &quot;EcrAuth&quot;,
      &quot;Effect&quot;: &quot;Allow&quot;,
      &quot;Action&quot;: &quot;ecr:GetAuthorizationToken&quot;,
      &quot;Resource&quot;: &quot;*&quot;
    },
    {
      &quot;Sid&quot;: &quot;EcrPush&quot;,
      &quot;Effect&quot;: &quot;Allow&quot;,
      &quot;Action&quot;: [
        &quot;ecr:BatchCheckLayerAvailability&quot;,
        &quot;ecr:GetDownloadUrlForLayer&quot;,
        &quot;ecr:BatchGetImage&quot;,
        &quot;ecr:PutImage&quot;,
        &quot;ecr:InitiateLayerUpload&quot;,
        &quot;ecr:UploadLayerPart&quot;,
        &quot;ecr:CompleteLayerUpload&quot;
      ],
      &quot;Resource&quot;: &quot;arn:aws:ecr:ap-northeast-2:686496667254:repository/lookddak-fastapi&quot;
    }
  ]
}
</code></pre>
<h2>IAM — <code>ai-cd-deploy-role</code></h2>
<p><strong>Trust policy</strong>: 위 build-role과 <code>sub</code> 조건 동일.</p>
<p><strong>Permissions policy</strong> (ECR 조회 + SSM 실행)</p>
<pre><code class="language-json">{
  &quot;Version&quot;: &quot;2012-10-17&quot;,
  &quot;Statement&quot;: [
    {
      &quot;Sid&quot;: &quot;EcrDescribe&quot;,
      &quot;Effect&quot;: &quot;Allow&quot;,
      &quot;Action&quot;: &quot;ecr:DescribeImages&quot;,
      &quot;Resource&quot;: &quot;arn:aws:ecr:ap-northeast-2:686496667254:repository/lookddak-fastapi&quot;
    },
    {
      &quot;Sid&quot;: &quot;SsmSendCommand&quot;,
      &quot;Effect&quot;: &quot;Allow&quot;,
      &quot;Action&quot;: &quot;ssm:SendCommand&quot;,
      &quot;Resource&quot;: [
        &quot;arn:aws:ssm:ap-northeast-2::document/AWS-RunShellScript&quot;,
        &quot;arn:aws:ec2:ap-northeast-2:686496667254:instance/&lt;EC2_INSTANCE_ID&gt;&quot;
      ]
    },
    {
      &quot;Sid&quot;: &quot;SsmGetInvocation&quot;,
      &quot;Effect&quot;: &quot;Allow&quot;,
      &quot;Action&quot;: &quot;ssm:GetCommandInvocation&quot;,
      &quot;Resource&quot;: &quot;*&quot;
    }
  ]
}
</code></pre>
<!-- notionvc: bc7bbf0e-a188-4971-9119-d5c4092f7d82 --># 1. 이전과 변경 사항

## Dockerfile

| 저장소 | 변경 전 | 변경 후 | 설명 |
| --- | --- | --- | --- |
| FE |  |  | 변경 없음 |
| BE | `app.jar` | bootJar 산출물 이름 `lookddak-be.jar` (`build.gradle`의 `archiveFileName`) | 백엔드에서 빌드 산출물을 lookddak-be.jar로 명시하여 도커파일 변경 |
| AI | 이 줄 없음 | `test` stage에 `COPY pyproject.toml .` 있음 (ruff/pytest 설정을 로컬과 동일하게 적용) | pyproject.toml → ai 팀원이 테스트 관련 설정을 추가하여서 해당 파일 도커파일에서 참고하여 테스트 하도록 수정 |

## CI Workflow

| 저장소 | 변경 전 | 변경 후 | 설명 |
| --- | --- | --- | --- |
| FE | `ubuntu-24.04` | `ubuntu-24.04-arm` | 실행 인스턴스 변경 |
| BE | `ubuntu-24.04` | `ubuntu-24.04-arm` | 실행 인스턴스 변경 |
| AI | `ubuntu-24.04` | `ubuntu-24.04-arm` | 실행 인스턴스 변경 |
| AI | **`builder`** | **`test`** | `target: builder`는 실제로 CI가 `test` 스테이지(`ruff check` + `pytest`)를 건너뛰어 테스트를 검증하지 못하기 때문에 수정 |

## CD Workflow

1. 공통
    - 임시 브랜치 `feature/cd` 에 푸시 시 트리거되도록 설정 → [deploy.sh](http://deploy.sh/) 작동 확인 후 최종 변경
2. Backend
    - FE(`frontend-cd.yml`)와 동일한 구조로 작성
    - 원래 있던 초안에서 빠져 있던 부분
        - `SERVICE_KEY`
        - SSM으로 배포 요청 스텝의 `run:` 본문
        - 배포 결과 폴링 스텝 전체

# 2. 새로운 추가 사항

## CD용 AWS/GitHub 설정 (FE, BE, AI)

FE, BE, AI 세 서비스의 CD 파이프라인(OIDC 인증 + ECR + SSM 배포)을 구성하면서 설정한 IAM 리소스와 GitHub 쪽 값을 추가한다. 세 서비스 모두 같은 패턴(build role / deploy role 분리)을 따른다.

## 공통

- **IAM Identity Provider**: `token.actions.githubusercontent.com` 
(Audience `sts.amazonaws.com`)
- **AWS 계정**: `686496667254`, 리전 `ap-northeast-2`.
- **EC2 인스턴스**: FE/BE/AI가 같은 인스턴스에서 Docker Compose로 함께 뜨는 구조라, `EC2_INSTANCE_ID` 값은 세 레포 다 동일.
- **배포 스크립트**: `/opt/lookddak/scripts/deploy.sh <fe|be|ai> <tag>` 하나를 세 서비스가 공유.

## GitHub 저장소별 Environment Variables

**Settings → Environments → `production` → Variables**

| 레포 | 변수명 | 값 |
| --- | --- | --- |
| FE | `FE_BUILD_ROLE_ARN` | `arn:aws:iam::686496667254:role/fe-cd-build-role` |
| FE | `FE_DEPLOY_ROLE_ARN` | `arn:aws:iam::686496667254:role/fe-cd-deploy-role` |
| FE | `EC2_INSTANCE_ID` | i-0b4d0ff11e09efb6a |
| BE | `BE_BUILD_ROLE_ARN` | `arn:aws:iam::686496667254:role/be-cd-build-role` |
| BE | `BE_DEPLOY_ROLE_ARN` | `arn:aws:iam::686496667254:role/be-cd-deploy-role` |
| BE | `EC2_INSTANCE_ID` | i-0b4d0ff11e09efb6a |
| AI | `AI_BUILD_ROLE_ARN` | `arn:aws:iam::686496667254:role/ai-cd-build-role` |
| AI | `AI_DEPLOY_ROLE_ARN` | `arn:aws:iam::686496667254:role/ai-cd-deploy-role` |
| AI | `EC2_INSTANCE_ID` | i-0b4d0ff11e09efb6a |

## GitHub 레포/조직 실제 ID (신뢰 정책 `sub`에 필요)

2026-07-15 이후 생성된 레포는 GitHub의 **Immutable subject claims** 정책 때문에, OIDC 토큰의 `sub`에 이름이 아니라 `이름@불변ID` 형식이 들어간다. FE/BE/AI 세 레포 다 이 날짜 이후 생성이라 이 정책 대상이고, 실제로 FE는 이 형식을 놓쳐서 `AssumeRoleWithWebIdentity` 인증 실패를 겪었던 적이 있다 (CloudTrail로 원인 확인 후 신뢰 정책 수정). 아래 실제 ID를 세 레포 신뢰 정책에 전부 반영해뒀다.

| 대상 | 값 |
| --- | --- |
| 조직(organization) ID | `167328634` (100-hours-a-week, FE/BE/AI 공통) |
| FE 레포 ID | `1344806631` |
| BE 레포 ID | `1344807089` |
| AI 레포 ID | `1344805395` |

## IAM — `fe-cd-build-role`

**Trust policy**

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::686496667254:oidc-provider/token.actions.githubusercontent.com"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
        "token.actions.githubusercontent.com:sub": [
          "repo:100-hours-a-week@167328634/KTB4-15th-FE@1344806631:environment:production",
          "repo:100-hours-a-week@167328634/KTB4-15th-FE@1344806631:ref:refs/heads/feature/cd",
          "repo:100-hours-a-week@167328634/KTB4-15th-FE@1344806631:ref:refs/heads/main"
        ]
      }
    }
  }]
}
```

**Permissions policy** (ECR push)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EcrAuth",
      "Effect": "Allow",
      "Action": "ecr:GetAuthorizationToken",
      "Resource": "*"
    },
    {
      "Sid": "EcrPush",
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage",
        "ecr:PutImage",
        "ecr:InitiateLayerUpload",
        "ecr:UploadLayerPart",
        "ecr:CompleteLayerUpload"
      ],
      "Resource": "arn:aws:ecr:ap-northeast-2:686496667254:repository/lookddak-nextjs"
    }
  ]
}
```

## IAM — `fe-cd-deploy-role`

**Trust policy**: 위 build-role과 `sub` 조건 동일.

**Permissions policy** (ECR 조회 + SSM 실행)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EcrDescribe",
      "Effect": "Allow",
      "Action": "ecr:DescribeImages",
      "Resource": "arn:aws:ecr:ap-northeast-2:686496667254:repository/lookddak-nextjs"
    },
    {
      "Sid": "SsmSendCommand",
      "Effect": "Allow",
      "Action": "ssm:SendCommand",
      "Resource": [
        "arn:aws:ssm:ap-northeast-2::document/AWS-RunShellScript",
        "arn:aws:ec2:ap-northeast-2:686496667254:instance/<EC2_INSTANCE_ID>"
      ]
    },
    {
      "Sid": "SsmGetInvocation",
      "Effect": "Allow",
      "Action": "ssm:GetCommandInvocation",
      "Resource": "*"
    }
  ]
}
```

## IAM — `be-cd-build-role`

**Trust policy**

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::686496667254:oidc-provider/token.actions.githubusercontent.com"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
        "token.actions.githubusercontent.com:sub": [
          "repo:100-hours-a-week@167328634/KTB4-15th-BE@1344807089:environment:production",
          "repo:100-hours-a-week@167328634/KTB4-15th-BE@1344807089:ref:refs/heads/feature/cd",
          "repo:100-hours-a-week@167328634/KTB4-15th-BE@1344807089:ref:refs/heads/main"
        ]
      }
    }
  }]
}
```

**Permissions policy** (ECR push)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EcrAuth",
      "Effect": "Allow",
      "Action": "ecr:GetAuthorizationToken",
      "Resource": "*"
    },
    {
      "Sid": "EcrPush",
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage",
        "ecr:PutImage",
        "ecr:InitiateLayerUpload",
        "ecr:UploadLayerPart",
        "ecr:CompleteLayerUpload"
      ],
      "Resource": "arn:aws:ecr:ap-northeast-2:686496667254:repository/lookddak-spring"
    }
  ]
}
```

## IAM — `be-cd-deploy-role`

**Trust policy**: 위 build-role과 `sub` 조건 동일.

**Permissions policy** (ECR 조회 + SSM 실행)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EcrDescribe",
      "Effect": "Allow",
      "Action": "ecr:DescribeImages",
      "Resource": "arn:aws:ecr:ap-northeast-2:686496667254:repository/lookddak-spring"
    },
    {
      "Sid": "SsmSendCommand",
      "Effect": "Allow",
      "Action": "ssm:SendCommand",
      "Resource": [
        "arn:aws:ssm:ap-northeast-2::document/AWS-RunShellScript",
        "arn:aws:ec2:ap-northeast-2:686496667254:instance/<EC2_INSTANCE_ID>"
      ]
    },
    {
      "Sid": "SsmGetInvocation",
      "Effect": "Allow",
      "Action": "ssm:GetCommandInvocation",
      "Resource": "*"
    }
  ]
}
```

## IAM — `ai-cd-build-role`

**Trust policy**

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::686496667254:oidc-provider/token.actions.githubusercontent.com"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
        "token.actions.githubusercontent.com:sub": [
          "repo:100-hours-a-week@167328634/KTB4-15th-AI@1344805395:environment:production",
          "repo:100-hours-a-week@167328634/KTB4-15th-AI@1344805395:ref:refs/heads/feature/cd",
          "repo:100-hours-a-week@167328634/KTB4-15th-AI@1344805395:ref:refs/heads/main"
        ]
      }
    }
  }]
}
```

**Permissions policy** (ECR push)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EcrAuth",
      "Effect": "Allow",
      "Action": "ecr:GetAuthorizationToken",
      "Resource": "*"
    },
    {
      "Sid": "EcrPush",
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage",
        "ecr:PutImage",
        "ecr:InitiateLayerUpload",
        "ecr:UploadLayerPart",
        "ecr:CompleteLayerUpload"
      ],
      "Resource": "arn:aws:ecr:ap-northeast-2:686496667254:repository/lookddak-fastapi"
    }
  ]
}
```

## IAM — `ai-cd-deploy-role`

**Trust policy**: 위 build-role과 `sub` 조건 동일.

**Permissions policy** (ECR 조회 + SSM 실행)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EcrDescribe",
      "Effect": "Allow",
      "Action": "ecr:DescribeImages",
      "Resource": "arn:aws:ecr:ap-northeast-2:686496667254:repository/lookddak-fastapi"
    },
    {
      "Sid": "SsmSendCommand",
      "Effect": "Allow",
      "Action": "ssm:SendCommand",
      "Resource": [
        "arn:aws:ssm:ap-northeast-2::document/AWS-RunShellScript",
        "arn:aws:ec2:ap-northeast-2:686496667254:instance/<EC2_INSTANCE_ID>"
      ]
    },
    {
      "Sid": "SsmGetInvocation",
      "Effect": "Allow",
      "Action": "ssm:GetCommandInvocation",
      "Resource": "*"
    }
  ]
}
```