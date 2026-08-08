# 10. 자동화와 운영 흐름

## 목표

검증된 Spring Boot image를 GitHub Actions로 EC2에 배포하고, Nginx·Certbot으로 실제 도메인의 HTTPS 진입점을 구성합니다.

## 이 시퀀스에서 배우는 것

- PR CI와 `main` CD의 책임 차이
- commit SHA image와 실행 revision 고정
- DNS·HTTP-01·TLS bootstrap 순서
- Nginx reverse proxy와 내부 app `8080`
- staging bundle, runtime verify와 자동 rollback

## 저장소와 브랜치

10은 implementation/answer 브랜치를 사용하지 않는 독립 저장소입니다.

```bash
git clone https://github.com/stdiodh/spring-boot-cicd-deployment-lab.git
cd spring-boot-cicd-deployment-lab
git switch main
```

- 저장소: `spring-boot-cicd-deployment-lab`
- 실행·문서·배포 기준: `main`
- prerequisite: 시퀀스 09의 Docker runtime 개념

## 확인할 자동화 계약

```text
PR -> test + bootJar
main push -> test + exact SHA image -> DNS -> EC2 staging -> certificate -> HTTPS runtime -> verify
```

1. PR은 운영 Secret을 사용하지 않고 CI만 실행합니다.
2. `main` push와 `main` 대상 `workflow_dispatch`만 CD를 시작합니다.
3. Docker Hub에는 event의 40자리 commit SHA image 하나만 게시합니다.
4. DNS의 모든 A record는 배포 EC2 IPv4와 같고 AAAA record는 없어야 합니다.
5. 인증서가 없으면 Nginx HTTP challenge와 Certbot을 먼저 실행합니다.
6. 외부 `80`은 HTTPS로 이동하고 `443`은 Docker network의 `app:8080`으로 proxy합니다.
7. service health, image, revision, redirect와 외부 HTTPS readiness가 모두 맞아야 성공합니다.

Git tag와 사람이 붙이는 release alias는 이 배포 계약에 사용하지 않습니다.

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

fork에는 원본 저장소의 Secrets, Variables, `production` Environment와 Actions 활성화 상태가 복사되지 않습니다.
본인의 Docker Hub, EC2, 도메인과 인증서 연락 이메일을 토픽 저장소 README에 따라 등록합니다.
도메인의 DNS와 Security Group `80`, `443`도 본인 인프라를 향해야 합니다.

```bash
gh workflow run deploy.yml \
  --repo <fork-owner>/spring-boot-cicd-deployment-lab \
  --ref main
```

최초 수동 실행 뒤에는 본인 fork의 `main` merge/push가 자동 배포를 시작합니다.
원본 운영 자격 증명이나 EC2를 fork에 복사하지 않습니다.

## 실패와 rollback

- DNS 실패: SSH와 EC2 변경 전에 멈춥니다.
- HTTP-01 실패: 새 app 교체 전에 이전 bundle을 복구합니다.
- HTTPS readiness 실패: 직전 env, bundle과 image가 있으면 자동 복구하지만 workflow는 실패로 남습니다.
- 최초 배포: 이전 snapshot이 없어 자동 rollback이 불가능할 수 있습니다.
- 운영 이력 rollback: 잘못된 commit을 `git revert`하고 새 commit을 `main`에 push합니다.

## 완료 기준

- test, shell 문법, Compose config와 Nginx template 검증이 통과합니다.
- EC2 app이 event의 exact SHA image와 revision을 실행합니다.
- MySQL, Redis와 Nginx가 healthy이고 Certbot이 실행 중입니다.
- `https://<PROD_DOMAIN>/actuator/health/readiness`가 성공합니다.
- `http://<PROD_DOMAIN>/`이 같은 도메인의 HTTPS로 이동합니다.

## 다음 시퀀스

다음은 `11. 리팩토링과 기초 보강`입니다. 배포 gate가 고정한 검증 기준을 유지하며 내부 구조를 다듬습니다.
