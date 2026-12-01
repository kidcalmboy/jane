# Linux 운영 점검 가이드

기존 학습 노트에서 익힌 점검 절차를 문제 유형별로 모아 둔 참조 가이드입니다. 아래는 일반적인 점검 순서이며 각 상황을 실제로 독립 해결했다는 의미가 아닙니다.

## 공통 원칙

- 현재 상태 → 대상 식별 → 영향 범위 → 가설과 근거 → 최소 변경 → 실제 기능 검증.
- 명령 실행 성공, 서비스 프로세스 실행 상태, 실제 사용자 기능 정상 여부를 구분합니다.
- 운영 서비스를 중지하거나 강제 종료하기 전에 영향 및 복구 가능성을 검토합니다.

## 계정·권한 문제

`whoami` / `id` → 소유자·그룹 → 파일 권한 → 상위 디렉터리 탐색 권한 → 최소 권한 변경 → 실제 접근 확인.

상세: [권한과 chmod](day-04-01-file-permissions-rwx-chmod.md), [디렉터리 접근](day-04-02-directory-permissions-traverse-symbolic-chmod.md), [명령어 레퍼런스](reference-linux-commands-options.md).

## 프로세스 이상

`pgrep` → `ps`로 PID·USER·PPID·CMD 확인 → 자원과 상태 점검 → 영향 판단 → 정상 종료 요청 → 종료 확인 → 필요한 경우에만 강제 종료 검토.

상세: [PID·시그널·kill](day-05-01-process-pid-ps-pgrep-top-signals-kill.md).

## 서비스 장애

`systemctl status UNIT` → `journalctl -u UNIT` → `systemctl cat UNIT` → `systemctl show UNIT` → 프로세스·포트·설정·권한·의존성 확인 → 원인 확정 → 조치 → 상태·로그·실제 기능 확인.

상세: [systemd 장애 분석](day-06-06-systemd-service-failure-troubleshooting.md), [실제 자동 복구 기록](../10-troubleshooting/INC-001-systemd-restart/).

## Unit 변경 및 신규 서비스

기존 Unit/Drop-in 확인 → 설정 및 ExecStart 경로·스크립트 권한 확인 → 필요한 경우 daemon-reload → 인식된 설정 확인 → 영향 검토 후 start/reload/restart → status·PID·journal·기능 검증.

상세: [Unit 파일](day-06-03-unit-files-execstart-dependencies-enable-daemon-reload.md), [Override](day-06-04-unit-override-systemctl-cat-show.md), [서비스 생성](day-06-05-custom-service-lifecycle-journal-enable.md).

## 패키지 오류

오류 메시지 → Repository/Dependency/configure/Lock/Candidate 분류 → `apt policy`, `dpkg -l`, `dpkg --audit`, 프로세스 확인 → 원인 확정 → 최소 조치 → 상태 및 CLI/서비스 기능 검증.

Lock 파일을 무조건 삭제하거나, 의존성 오류에 복구 명령을 즉시 실행하거나, 무조건 재부팅하지 않습니다.

상세: [패키지 장애 복구](day-07-05-package-troubleshooting-broken-dependency-lock.md).

[Linux 전체 문서 목록](README.md)
