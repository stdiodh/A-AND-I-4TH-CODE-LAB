# 09. 배포와 실행 환경

## 목표

로컬에서 실행하던 Spring Boot 앱을 Docker와 운영 설정으로 실행 가능한 배포 단위로 묶습니다.
로컬 실행과 컨테이너 실행의 차이를 확인합니다.

## 이 시퀀스에서 배우는 것

- Spring Boot jar와 Docker image의 관계
- Dockerfile 역할
- 운영 profile과 환경변수
- Docker Compose 운영 실행
- GitHub Secrets로 민감한 값 분리
- 배포 후 로그 확인

## 사용 브랜치

```bash
git checkout 09-answer
```

09는 별도 starter 브랜치를 두지 않습니다. 이 시퀀스에서는 `09-answer`에 완성된 Docker Runtime과 HTTP 배포 계약을 실행하고 분석합니다.

## 실습 전 확인

- 토픽 레포: `spring-boot-deployment-runtime-lab`
- 가이드 브랜치: `main`
- 실행·분석 브랜치: `09-answer`
- 이전 기준: `08-answer`
- Docker가 실행 가능해야 합니다.
- 실제 운영 비밀번호, JWT secret, OAuth secret, SMTP password는 코드에 쓰지 않습니다.
- 운영 환경변수 이름은 토픽 레포의 `.env.example`을 기준으로 확인합니다.

## 확인할 실행 계약

1. `Dockerfile`에서 jar 실행 단위를 확인합니다.
2. `application-prod.yaml`에서 운영 설정 자리를 확인합니다.
3. 환경변수 예시값을 안전하게 정리합니다.
4. 운영용 compose 파일을 확인합니다.
5. jar를 빌드합니다.
6. 컨테이너로 앱을 실행합니다.
7. 로그와 컨테이너 상태를 확인합니다.

## 실행 방법

로컬 MySQL과 Redis 실행:

```bash
docker compose up -d
./gradlew bootRun
```

컨테이너 배포 단위 확인:

```bash
./gradlew bootJar
```

운영 Compose 계약 확인:

```bash
docker compose \
  --env-file .env.example \
  -f deploy/compose.prod.yaml \
  config --quiet
```

EC2에서는 `app`, `mysql`, `redis`만 Docker Compose로 실행합니다.
외부에는 app의 `8080`만 노출하고 MySQL `3306`과 Redis `6379`는 공개하지 않습니다.
이 구성이 09의 배포된 HTTP 기준입니다. Nginx, 도메인, 인증서와 HTTPS는 다음 `10-answer`에서 추가합니다.

## 테스트 방법

```bash
./gradlew test
```

컨테이너 실행 단위는 아래 명령으로 함께 확인합니다.

```bash
./gradlew clean test bootJar
docker build \
  --build-arg APP_VERSION="$(git rev-parse HEAD)" \
  -t aandi-runtime-lab:local \
  .
docker compose \
  --env-file .env.example \
  -f deploy/compose.prod.yaml \
  config --quiet
```

테스트가 확인하는 것:

- `./gradlew test`로 배포 전 애플리케이션 기본 동작을 확인합니다.
- `docker build`로 jar가 컨테이너 이미지에 들어가는지 확인합니다.
- 루트 `compose.yaml`은 로컬 MySQL과 Redis를 실행합니다.
- `deploy/compose.prod.yaml`의 config 검사로 EC2의 app, MySQL, Redis 계약과 필수 환경변수를 확인합니다.
- 실제 컨테이너 앱은 배포 tag workflow의 readiness 결과로 확인합니다.

실패하면 먼저 볼 것:

- test 실패와 Dockerfile 실패를 분리해서 읽습니다.
- jar 파일 경로와 Dockerfile의 `COPY` 경로가 맞는지 확인합니다.
- 로컬 compose 실행 후에는 MySQL과 Redis의 `docker compose ps`와 로그를 먼저 봅니다.
- 운영 Compose config 실패 시 `.env.example`의 누락된 변수부터 확인합니다.

완료 기준:

- `./gradlew test`가 통과합니다.
- `docker build`가 성공합니다.
- 운영 Compose config 검사가 통과합니다.

## 확인할 API 또는 화면

- `docker compose ps`
- 로컬 MySQL·Redis 로그
- 로컬 `bootRun` 실행 결과
- Docker image 또는 jar 빌드 결과
- 운영 profile에서 환경변수가 주입되는지 확인
- `http://<EC2_HOST>:8080/actuator/health/readiness`
- `http://<EC2_HOST>:8080/swagger-ui/index.html`

## 자주 발생하는 문제

- 로컬 실행과 컨테이너 실행을 같은 것으로 봅니다. 컨테이너는 실행 환경까지 묶습니다.
- 운영 비밀값을 설정 파일에 직접 적습니다. 실제 값은 환경변수나 Secrets로 주입합니다.
- 로컬 `docker compose up -d`가 운영 app까지 실행한다고 오해합니다. 루트 Compose는 로컬 MySQL과 Redis만 실행합니다.
- jar 빌드 실패를 배포 문제로 오해합니다. 먼저 `./gradlew test`와 `bootJar`를 확인합니다.

## 완료 기준

- jar가 빌드됩니다.
- Dockerfile이 jar 실행 단위를 설명합니다.
- 운영 설정이 환경변수 기반으로 분리됩니다.
- `.env.example`과 운영 Compose가 같은 필수 환경변수 계약을 사용합니다.
- EC2 Compose에서 MySQL과 Redis의 host port가 열리지 않습니다.
- 컨테이너 상태와 로그를 확인했습니다.
- `./gradlew test`가 통과합니다.

## 브랜치 확인 방법

별도 implementation 브랜치와 diff하지 않습니다. `09-answer`가 09 Docker Runtime과 HTTP 배포의 완성 기준입니다.

```bash
git branch --show-current
```

## 다음 시퀀스

다음은 `10. 자동화와 운영 흐름`입니다.
수동 배포 흐름을 CI/CD workflow로 고정합니다.
