# 09. 배포와 실행 환경

## 목표

로컬 Spring Boot 앱을 재현 가능한 JAR와 Docker image로 만들고, MySQL·Redis와 함께 EC2의 Docker Compose에서 실행합니다.

## 이 시퀀스에서 배우는 것

- `app.jar`, Dockerfile과 image의 관계
- 운영 profile과 환경변수 주입
- app·MySQL·Redis의 Compose runtime
- commit SHA image와 실행 revision 검증
- main push 자동 배포와 rollback 경계

## 저장소와 브랜치

09는 implementation/answer 브랜치를 사용하지 않는 독립 저장소입니다.

```bash
git clone https://github.com/stdiodh/spring-boot-docker-runtime-lab.git
cd spring-boot-docker-runtime-lab
git switch main
```

- 저장소: `spring-boot-docker-runtime-lab`
- 실행·문서·배포 기준: `main`
- 이전 학습 기준: 시퀀스 08

## 확인할 실행 계약

1. `./gradlew clean test bootJar`가 `build/libs/app.jar`를 만듭니다.
2. Actions가 `main`의 40자리 commit SHA를 image tag와 OCI revision으로 기록합니다.
3. 운영 값은 GitHub `production` Environment에서 권한 `600`의 EC2 `.env`로 전달됩니다.
4. Compose는 app, MySQL과 Redis를 만들고 app의 HTTP `8080`만 공개합니다.
5. 배포 script는 상태 서비스를 보존하고 app만 exact SHA image로 갱신합니다.
6. image reference, revision과 Actuator readiness가 모두 맞아야 성공합니다.

Git tag는 배포 시작점으로 사용하지 않습니다. `main` push가 자동 CD를 시작하고, 최초 fork 배포만 `workflow_dispatch`를 사용합니다.

## 로컬 검증

```bash
./gradlew clean test bootJar
test -f build/libs/app.jar

docker compose \
  --env-file .env.example \
  -f deploy/compose.prod.yaml \
  config --quiet

bash -n scripts/ensure-compose.sh scripts/deploy.sh scripts/check-deploy.sh
```

## fork에서 배포할 때

fork에는 원본 저장소의 Secrets, Variables와 Actions 활성화 상태가 복사되지 않습니다.
반드시 본인의 Docker Hub 저장소, EC2와 GitHub `production` 설정을 사용합니다.
필수 설정과 최초 실행 명령은 토픽 저장소 README를 기준으로 등록합니다.

```bash
gh workflow run deploy.yml \
  --repo <fork-owner>/spring-boot-docker-runtime-lab \
  --ref main
```

이후 본인 fork의 `main`에 merge하거나 push하면 자동 배포됩니다.
여러 fork가 같은 EC2를 공유하면 저장소별 concurrency로 충돌을 막을 수 없으므로 인프라도 분리합니다.

## 실패와 rollback

- test 실패: image를 게시하지 않습니다.
- image 게시 실패: EC2에 연결하지 않습니다.
- deploy 또는 verify 실패: 직전 `.env`와 image snapshot이 있으면 자동 복구합니다.
- 최초 배포: 이전 snapshot이 없어 자동 rollback이 불가능할 수 있습니다.
- 운영 이력 rollback: 잘못된 commit을 `git revert`하고 새 commit을 `main`에 push합니다.

## 완료 기준

- 빌드, shell 문법과 Compose config가 통과합니다.
- Docker Hub에는 배포 event의 40자리 commit SHA image가 존재합니다.
- EC2 app container가 같은 image reference와 OCI revision을 실행합니다.
- MySQL·Redis는 외부 port를 공개하지 않고 healthy입니다.
- `http://<EC2_HOST>:8080/actuator/health/readiness`가 성공합니다.

## 다음 시퀀스

다음은 독립 저장소의 `10. 자동화와 운영 흐름`입니다. Nginx와 Certbot으로 공개 경계를 HTTPS로 전환합니다.
