# Instructor Checklist

## 수업 전

- [ ] 오늘 시퀀스 번호를 확인했습니다.
- [ ] [manifest](../manifest/sequences.yml)의 repo, branch, run/test command를 확인했습니다.
- [ ] 중앙 레포에서 `python3 scripts/verify-sequences.py`를 실행했습니다.
- [ ] 테스트까지 확인해야 하는 날에는 `python3 scripts/verify-sequences.py --run-tests`를 실행했습니다.
- [ ] manifest의 브랜치 모드를 확인했습니다. 기본 시퀀스는 `NN-implementation`, 09는 `09-answer`, 10은 `10-answer`입니다.
- [ ] default branch가 `main`인지 확인했습니다.
- [ ] 기본 시퀀스의 starter에는 학생이 직접 작성할 TODO 뼈대가 남아 있고 정답 코드가 노출되지 않았는지 확인했습니다. 09·10은 이 항목 대신 실행·배포 계약을 확인했습니다.
- [ ] 토픽 레포 `docs/visual-lab/index.html` 허브와 `docs/visual-lab/sequences/NN/index.html` 상세 페이지가 열리는지 확인했습니다.
- [ ] 필요한 Docker 서비스가 무엇인지 확인했습니다.

## 수업 중

- [ ] 학생이 중앙 레포가 아니라 토픽 레포에서 명령을 실행하는지 확인합니다.
- [ ] 기본 시퀀스의 TODO가 오늘 목표와 직접 연결되는지 확인합니다. 09·10은 실행·배포 확인 항목이 목표와 연결되는지 확인합니다.
- [ ] 실행 명령과 테스트 명령을 수업 중 한 번 이상 직접 확인합니다.
- [ ] 기본 시퀀스에서는 answer 브랜치를 먼저 열지 않도록 안내합니다. 09·10은 각각 `09-answer`, `10-answer`를 바로 사용합니다.

## 수업 후

- [ ] 기본 시퀀스에서는 자신의 구현을 `NN-answer`와 비교하게 안내합니다. 09는 `09-answer`의 HTTP 배포 결과, 10은 `10-answer`의 Nginx·HTTPS와 tag 배포 결과를 확인하게 안내합니다.
- [ ] 과도하게 어려운 TODO나 누락된 힌트를 기록합니다.
- [ ] 다음 수업 전에 README와 checklist 보완이 필요한지 확인합니다.
