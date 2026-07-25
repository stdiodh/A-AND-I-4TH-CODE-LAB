# 05. 외부 인증과 SMTP 계정 복구

## 목표

기존 JWT 인증 위에 Google OAuth2 로그인과 SMTP 비밀번호 재설정을 연결합니다.
외부 시스템의 성공을 추측하지 않고, 우리 서비스가 확인한 결과를 HTTP 응답으로 구분하는 데 집중합니다.

## 브랜치

```bash
git checkout 05-implementation
```

- 토픽 레포: `spring-boot-db-access-lab`
- 실습 브랜치: `05-implementation`
- 정답 브랜치: `05-answer`
- 이전 기준: `04-answer`

`05-implementation`에는 다음 7개 핵심 메서드 본문만 `TODO`로 남아 있습니다.

1. `Step01CustomOAuthUserService.normalizePrincipal`
2. `Step02OAuthAccountService.handleOAuthLogin`
3. `Step03OAuthLoginHandlers.onAuthenticationSuccess`
4. `Step04LocalPasswordEnrollmentService.enroll`
5. `Step05AccountRecoveryService.requestPasswordReset`
6. `Step05AccountRecoveryService.confirmPasswordReset`
7. `Step06SmtpRecoveryMailSender.sendPasswordResetMail`

`05-answer`는 이 7개 메서드 본문을 모두 완성한 참고 구현입니다.
7개 본문을 제외한 비-TODO 프로덕션 코드는 두 브랜치에서 동일하게 유지합니다.

```text
05-A Google OAuth2 로그인
05-B OAuth 계정의 LOCAL 비밀번호 등록
05-C SMTP 발송 결과 계약
05-D 비밀번호 재설정
```

## 05-A. Google OAuth2 로그인

### 확인할 흐름

1. `/oauth2/authorization/google`에서 Google 인증을 시작합니다.
2. Google이 등록된 redirect URI로 authorization code를 돌려줍니다.
3. provider와 providerId로 외부 사용자를 식별합니다.
4. 검증된 이메일로 새 OAUTH 사용자를 만들거나 기존 OAUTH 사용자를 찾습니다.
5. 성공 핸들러가 자체 JWT와 가입 영수증을 URL fragment로 프런트엔드에 전달합니다.

### 꼭 구분할 것

- OAuth2 성공은 Google 신원 확인 결과입니다.
- 자체 JWT 발급은 우리 서비스 로그인 결과입니다.
- LOCAL 계정과 같은 이메일이 있어도 자동으로 연결하지 않습니다.
- 외부 사용자는 비밀번호를 전달받거나 저장하지 않습니다.
- providerId가 주 식별자이고, 이메일 변경은 충돌 검사를 거칩니다.

### 로컬 설정

Google Cloud Console의 OAuth 클라이언트에 실제 callback URI를 정확히 등록해야 합니다.

```text
http://localhost:8080/login/oauth2/code/google
```

프런트엔드 복귀 주소는 별도입니다.

```text
APP_FRONTEND_URL=http://localhost:8080/auth-practice/index.html
```

## 05-B. OAuth 계정의 LOCAL 비밀번호 등록

Google 비밀번호는 우리 서버로 전달되지 않습니다. 자체 로그인도 사용하려면 Google 로그인이 끝난 뒤 사용자가 별도의 LOCAL 비밀번호를 선택해 등록합니다.

```text
GET /auth/me
  -> loginMethods=[GOOGLE]
  -> POST /auth/local-password + Bearer JWT
  -> BCrypt password + localPasswordEnabled=true
  -> 204
  -> loginMethods=[GOOGLE, LOCAL]
```

- 요청 body에는 email을 넣지 않고 JWT Principal만 신원 근거로 사용합니다.
- Google 계정의 최초 등록만 허용하며 반복 등록은 `409`입니다.
- `authProvider=GOOGLE`과 `providerId`는 그대로 유지해 Google 재로그인이 계속 같은 계정을 찾게 합니다.
- 신규·기존 Google 계정 모두 `/auth/me.loginMethods`가 `GOOGLE`만 있으면 같은 등록 영수증을 봅니다.
- 건너뛰어도 Google 로그인은 계속 사용할 수 있습니다.
- 실습은 OAuth 직후 메모리 JWT를 사용합니다. 운영에서는 최근 OAuth 재인증이나 짧은 단일 목적 setup grant를 추가해야 합니다.

## 05-C. SMTP 발송 결과 계약

### 확인할 흐름

```text
계정·cooldown 확인
  -> reset token hash 저장·commit
  -> request thread에서 SMTP 동기 발송
  -> SMTP 서버 수락: 200
  -> 인증·연결·발송 실패: token 정리 후 424
```

`RecoveryMailSender`가 메일 발송 책임을 추상화하고,
`SmtpRecoveryMailSender`가 `JavaMailSender.send()`의 정상 반환 또는 예외를 결과로 분류합니다.

### 응답 계약

| 상태 | 코드 | 의미 |
| --- | --- | --- |
| `200 OK` | `RECOVERY_MAIL_SENT` | SMTP 서버가 발송 요청을 수락함 |
| `422 Unprocessable Entity` | `RECOVERY_MAIL_NOT_SENT` | reset 가능한 LOCAL 비밀번호 자격이 없음 |
| `429 Too Many Requests` | `RECOVERY_MAIL_COOLDOWN` | 재요청 대기 시간이 남음 |
| `424 Failed Dependency` | `RECOVERY_MAIL_AUTHENTICATION_FAILED` | SMTP 인증 실패 |
| `424 Failed Dependency` | `RECOVERY_MAIL_DELIVERY_FAILED` | SMTP 연결 또는 그 밖의 발송 실패 |

`200`은 SMTP 서버가 요청을 수락했다는 증거입니다.
받은 편지함 도착, 스팸 분류, 최종 배달까지 보장하지는 않습니다.

Gmail SMTP에서는 `SPRING_MAIL_USERNAME`을 From으로 사용합니다. 값이 비어 있으면 실제 주소나 secret을 출력하지 않고 애플리케이션 시작 단계에서 중단하며, `APP_RECOVERY_MAIL_FROM`은 Mailpit 등 Gmail이 아닌 SMTP의 From입니다. `200` 뒤에는 받은편지함·프로모션·스팸함과 Gmail 원본 보기의 SPF·DKIM·DMARC, From·Return-Path·mailed-by·signed-by를 수동 확인합니다.

이 계약은 실패 원인을 눈으로 확인하는 실습용입니다.
공개 서비스에서 `422`와 `429`를 그대로 노출하면 계정 존재 여부를 추측할 수 있으므로,
운영 환경에서는 단일 중립 응답, rate limit, 감사 로그 같은 계정 열거 방어를 다시 설계해야 합니다.

## 05-D. 비밀번호 재설정

### 요청

1. `localPasswordEnabled=true`인 계정을 찾고 cooldown을 검사합니다.
2. 원문 token은 메일 링크에만 넣습니다.
3. DB에는 SHA-256 hash, 만료 시각, 사용 시각을 저장합니다.
4. token 저장 트랜잭션이 commit된 뒤 SMTP를 호출합니다.
5. 발송 실패 시 `id + tokenHash + unused` 조건으로 이번 요청의 token만 정리합니다.

### 확인

1. 전달받은 원문 token을 다시 hash합니다.
2. 저장된 hash와 일치하는지 확인합니다.
3. 만료됐거나 이미 사용된 token은 거절합니다.
4. 비밀번호를 갱신하고 token을 한 번만 사용된 상태로 바꿉니다.

조건부 정리는 이전 요청의 실패가 더 최신 token이나 이미 사용된 token을 지우는 경쟁 상태를 막습니다.

## 필요한 환경변수

실제 secret은 로컬 환경에만 두고 저장소에는 커밋하지 않습니다.

```text
JWT_SECRET
JWT_EXPIRATION_MS
DB_URL
DB_USERNAME
DB_PASSWORD
GOOGLE_CLIENT_ID
GOOGLE_CLIENT_SECRET
APP_FRONTEND_URL
APP_PASSWORD_RESET_URL
APP_PASSWORD_RESET_TOKEN_TTL
APP_PASSWORD_RESET_RESEND_COOLDOWN
APP_RECOVERY_MAIL_FROM
SPRING_MAIL_HOST
SPRING_MAIL_PORT
SPRING_MAIL_USERNAME
SPRING_MAIL_PASSWORD
SPRING_MAIL_PROPERTIES_MAIL_SMTP_AUTH
SPRING_MAIL_PROPERTIES_MAIL_SMTP_STARTTLS_ENABLE
SPRING_MAIL_PROPERTIES_MAIL_SMTP_STARTTLS_REQUIRED
```

Gmail SMTP를 사용한다면 Google 계정의 2단계 인증과 앱 비밀번호가 필요합니다.
앱 비밀번호 16자리는 공백 없이 `SPRING_MAIL_PASSWORD`에 넣습니다.
`SPRING_MAIL_USERNAME`에 넣은 Gmail 주소가 From으로 사용됩니다. `APP_RECOVERY_MAIL_FROM`은 Gmail이 아닌 SMTP에서만 설정합니다.

## 실행

```bash
docker compose up -d
./gradlew bootRun
```

브라우저에서 다음 화면을 확인합니다.

- 허브: `http://localhost:8080/auth-practice/index.html`
- OAuth2: `http://localhost:8080/auth-practice/oauth.html`
- 비밀번호 재설정: `http://localhost:8080/auth-practice/recovery.html`
- Visual Lab: `docs/visual-lab/sequences/05/index.html`

## 검증

```bash
./gradlew test
```

자동 테스트는 다음을 확인합니다.

- OAuth 신규 가입과 기존 사용자 로그인 영수증
- OAuth 계정 LOCAL 비밀번호 최초 등록, 반복 409와 Google identity 보존
- `/auth/me.loginMethods`, 등록 전·후 자체 로그인과 복구 자격
- providerId 식별과 이메일 충돌
- token hash, TTL, 일회성 사용, cooldown
- token commit 이후 SMTP 호출
- SMTP 성공 시 `200`
- Gmail 인증 계정의 From 적용과 빈 username fail-fast
- 계정, cooldown, SMTP 실패별 `422/429/424`
- 발송 실패 시 이번 요청의 미사용 token만 정리
- 실제 외부 Google/SMTP 없이도 동작하는 단위·통합 테스트

실제 Google redirect와 Gmail 받은 편지함 도착은 로컬 자격 증명으로 별도 수동 확인합니다.

## 브랜치 동기화 확인

두 브랜치의 전체 파일 트리는 같지 않습니다.
diff는 위 7개 메서드 본문에만 있어야 하며, 그 밖의 비-TODO 프로덕션 코드는 같아야 합니다.

```bash
git diff --check 05-implementation..05-answer
git diff 05-implementation..05-answer -- src/main
```

diff에서 7개 메서드 본문 밖의 프로덕션 코드 변경이 없고,
`05-answer`에 `TODO`가 남아 있지 않은지 확인합니다.

## 완료 기준

- Google redirect URI와 프런트엔드 복귀 URL의 차이를 설명할 수 있습니다.
- OAuth2 신원 확인과 자체 JWT 로그인을 구분할 수 있습니다.
- Google identity와 LOCAL 비밀번호 자격을 함께 유지하는 이유를 설명할 수 있습니다.
- reset token의 원문과 hash 저장 위치를 구분할 수 있습니다.
- `200/422/429/424`가 어느 경계의 결과인지 설명할 수 있습니다.
- `200`이 최종 메일 배달 보장은 아니라는 점을 설명할 수 있습니다.
- SMTP `200`과 Gmail 원본 헤더·스팸 분류의 증거 범위를 구분할 수 있습니다.
- `05-implementation`에는 정확히 7개 메서드 본문 TODO만 있고, `05-answer`에는 TODO가 없습니다.
- 7개 메서드 본문을 제외한 비-TODO 프로덕션 코드는 두 브랜치에서 같습니다.
- TODO를 모두 구현한 뒤 `./gradlew test`가 통과합니다.

## 다음 시퀀스

다음은 `06. 테스트와 검증`입니다.
