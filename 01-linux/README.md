# Linux & System Engineering

> Ubuntu Server 기반 Linux 운영 기술 자료. 기존 문서의 내용과 경로를 보존하며 주제별로 탐색할 수 있게 정리했습니다.

## 대표 실습

- [서버 상태 점검과 systemd 장애 복구](1일차-리눅스-서버-상태-점검과-systemd-서비스-장애-복구.md) — 기존 실제 로그·PID를 포함한 기록 (독립 이해도 평가 미완료).
- [RCA 사례 요약](../10-troubleshooting/INC-001-systemd-restart/README.md)

## 주제별 기술 문서

| 영역 | 문서 |
| --- | --- |
| 실습 환경 | [VirtualBox·Ubuntu·SSH](day-00-ubuntu-server-virtualbox-network-ssh.md) |
| CLI·파일시스템 | [기본 명령·리다이렉션](day-01-linux-cli-filesystem-redirection-pipe.md), [검색·텍스트 처리](day-02-01-find-grep-sort-uniq-cut-awk.md), [표준 입출력·FD](day-02-02-stdin-stdout-stderr-fd-pipe.md), [sed·diff](day-02-03-sed-diff-config-editing.md) |
| 사용자·계정 | [UID·GID·sudo](day-03-01-users-groups-uid-gid-sudo-su.md), [계정 잠금·삭제](day-03-02-account-lock-userdel-offboarding.md) |
| 접근 권한 | [파일 권한](day-04-01-file-permissions-rwx-chmod.md), [디렉터리 권한](day-04-02-directory-permissions-traverse-symbolic-chmod.md), [소유권](day-04-03-ownership-chown-chgrp-getent.md), [특수 권한](day-04-04-special-permissions-setuid-setgid-sticky.md) |
| 프로세스 | [PID·시그널](day-05-01-process-pid-ps-pgrep-top-signals-kill.md), [Job control](day-05-02-job-control-jobs-fg-bg-nohup.md) |
| 서비스·로그 | [systemd](day-06-01-systemd-service-systemctl-status-cgroup.md), [journalctl](day-06-02-journalctl-system-logs-filtering.md), [Unit](day-06-03-unit-files-execstart-dependencies-enable-daemon-reload.md), [Override](day-06-04-unit-override-systemctl-cat-show.md), [서비스 생명주기](day-06-05-custom-service-lifecycle-journal-enable.md), [장애 분석 가이드](day-06-06-systemd-service-failure-troubleshooting.md) |
| 패키지 | [apt·dpkg](day-07-01-package-apt-dpkg-repository-basics.md), [저장소·update](day-07-02-apt-repository-structure-and-update-flow.md), [설치·삭제](day-07-03-package-install-remove-purge-dpkg-status.md), [upgrade·hold](day-07-04-package-upgrade-version-hold.md), [의존성·lock](day-07-05-package-troubleshooting-broken-dependency-lock.md) |
| 레퍼런스 | [명령어 및 옵션](reference-linux-commands-options.md), [기존 상세 학습 색인](learning-index.md) |

위 문서들은 기존 기록이며 모두 독립적으로 재검증되었다는 의미는 아닙니다. 새 학습은 주제 중심으로 정리하고 실제 결과와 예시를 구분합니다.

[← 포트폴리오 홈](../README.md)
