# 08. 실시간 통신

## 목표

다음 한 흐름을 구현하고 두 독립 session의 수신 결과로 확인합니다.

```text
CONNECT
→ SUBSCRIBE
→ SEND
→ @MessageMapping
→ TOPIC BROADCAST
→ RECEIVE
→ DISCONNECT
```

완성형 채팅, 메시지 저장, 인증, 채팅방, 개인 메시지는 이 시퀀스의 범위가 아닙니다.

## 브랜치

- `main`: 개념 가이드와 정적 Visual Lab
- `08-implementation`: Live Lab과 테스트 기반이 준비된 학생 시작점
- `08-answer`: WebSocket/STOMP 설정과 handler가 완성된 비교 기준

```bash
git checkout 08-implementation
```

## 학생 TODO

1. `WebSocketConfig.registerStompEndpoints(...)`에 native `/ws-chat` endpoint를 등록합니다.
2. `WebSocketConfig.configureMessageBroker(...)`에 application prefix `/app`과 simple broker prefix `/topic`을 설정합니다.
3. `WebSocketController`에 `/chat.send` handler와 `/topic/chat` broadcast를 완성합니다.

`ChatMessage`, 자동 테스트, `realtime-demo.html`은 제공 코드이며 학생 수정 범위가 아닙니다.

## 테스트

macOS/Linux:

```bash
./gradlew test
```

Windows CMD는 `gradlew.bat test`, PowerShell은 `.\gradlew.bat test`를 사용합니다.

테스트는 H2와 임의 포트를 사용하므로 Docker 없이 실행됩니다.

- 정적 Live Lab의 Client A/B와 destination 계약
- native WebSocket session 두 개의 연결
- 서버의 `SessionSubscribeEvent`를 통한 두 topic 구독 등록
- `/app/chat.send` 전송과 handler 실행
- 두 구독 session의 동일 `MESSAGE` 수신

starter에서는 TODO에 직접 연결된 context, STOMP, handler 테스트만 실패합니다.

## 애플리케이션 실행

Spring simple broker는 애플리케이션 프로세스 안에서 동작하며 Redis를 사용하지 않습니다.
다만 현재 기본 애플리케이션은 이전 시퀀스에서 상속된 JPA context 때문에 MySQL이 필요합니다.

07의 `aandi-mysql`이 실행 중이면 재사용합니다. 없다면 MySQL만 시작합니다.

```bash
docker compose up -d mysql
./gradlew bootRun
```

Windows에서는 두 번째 명령을 CMD의 `gradlew.bat bootRun` 또는 PowerShell의 `.\gradlew.bat bootRun`으로 바꿉니다.
구체적인 포트·컨테이너 충돌 복구는 토픽 레포 `README.md`를 따릅니다.

## Live Lab

애플리케이션 실행 후 다음 페이지를 엽니다.

```text
http://localhost:8080/realtime-demo.html
```

페이지의 읽기 전용 계약:

- WebSocket endpoint: `/ws-chat`
- application destination: `/app/chat.send`
- topic destination: `/topic/chat`
- payload: `sender`, `content`

브라우저 native WebSocket으로 STOMP frame을 직접 처리하므로 SockJS, CDN, 별도 프론트엔드 서버가 필요하지 않습니다.

## A/B 실험

1. Client A를 연결합니다.
2. Client B를 연결합니다.
3. A와 B가 같은 topic을 구독합니다.
4. A가 메시지를 보냅니다.
5. A와 B가 모두 수신하는지 확인합니다.
6. B의 구독을 해제합니다.
7. A가 다시 메시지를 보냅니다.
8. A만 수신하는지 확인합니다.
9. A의 연결을 종료합니다.
10. 종료 후 A의 Send가 비활성인지 확인합니다.

Spring simple broker는 `SUBSCRIBE` `RECEIPT`를 지원하지 않습니다.
Live Lab의 구독 표시는 frame 전송 상태이며, 실제 `MESSAGE` 수신이 브라우저에서 확인하는 등록 증거입니다.

## 완료 기준

- `08-answer`의 `./gradlew test`가 모두 통과합니다.
- Live Lab A/B 실험 10단계를 확인했습니다.
- 연결, STOMP session, topic subscription을 서로 다른 상태로 설명할 수 있습니다.
- Redis가 이번 STOMP broker가 아님을 설명할 수 있습니다.

## 정답과 비교

```bash
git diff 08-implementation..08-answer
```

비교 범위는 endpoint, 두 prefix, handler/broadcast의 세 TODO뿐입니다.

## 다음 시퀀스

다음은 `09. 배포와 실행 환경`입니다.
