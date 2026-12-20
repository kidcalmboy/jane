# jane | Infrastructure & Security Engineering

> 보안·인프라 솔루션 엔지니어를 목표로 컴퓨터공학 전공 지식과 시스템 운영 기술을 학습하고, 실제 개인 실습 환경에서 검증한 결과를 정리하는 기술 학습 저장소입니다.

**핵심 역량:** Linux · Network · Database · Security · Cloud · Python Automation  
**실습 환경:** Windows / VirtualBox / Ubuntu Server / Cisco Packet Tracer

[Python 학습](https://github.com/kidcalmboy/python) · [영어 학습 (TOEIC)](https://github.com/kidcalmboy/TOEIC) · [문서 작성 기준](docs/README.md)

## 학습 자료

| 분야 | 기술 문서 | 등록 상태 |
| --- | --- | --- |
| CS·인프라 기초 | [00-foundations](00-foundations/) | 자료 추가 예정 |
| Linux·시스템 운영 | [01-linux](01-linux/) | 환경 구축, CLI, 권한, 프로세스, systemd, 패키지 |
| 네트워크 | [02-network](02-network/) | [계층·링크·캡슐화](02-network/01-프로토콜과-계층-구조.md), [IP·서브넷·라우팅](02-network/02-IP와-서브넷-라우팅.md), [Ethernet·ARP·VLAN](02-network/03-Ethernet과-ARP-L2스위치-VLAN.md) — 개념·동작·예제 정리, 6장(6.1~6.9) 학습 완료 보고 |
| 데이터베이스 | [03-database](03-database/) | 자료 추가 예정 |
| 웹 인프라 | [04-web-infrastructure](04-web-infrastructure/) | 자료 추가 예정 |
| 컨테이너 | [05-container](05-container/) | 자료 추가 예정 |
| 모니터링 | [06-monitoring](06-monitoring/) | 자료 추가 예정 |
| 클라우드 | [07-cloud](07-cloud/) | 자료 추가 예정 |
| 자동화 | [08-automation](08-automation/) | [Python 기초 학습 저장소](https://github.com/kidcalmboy/python) |
| 보안 | [09-security](09-security/) | 자료 추가 예정 |

## 실습 및 프로젝트

| 구분 | 자료 | 내용 |
| --- | --- | --- |
| 환경 구축 | [Ubuntu Server와 SSH](01-linux/day-00-ubuntu-server-virtualbox-network-ssh.md) | 가상 서버, NAT, SSH 접속 학습 기록 |
| 네트워크 | [Packet Tracer ARP·ICMP 실습](02-network/04-Packet-Tracer-ARP-ICMP-실습.md) | 두 PC의 ping, ARP 캐시와 MAC 테이블 비교, Simulation PDU 확인 |
| 장애 대응 | [systemd 자동 복구 실습](10-troubleshooting/INC-001-systemd-restart/) | 기존 실습의 실패 감지·재시작·PID/로그 확인 |
| 통합 프로젝트 | [프로젝트 목록](11-projects/) | 구축·운영·보안 솔루션 검증 결과를 완료 후 등록 |

## 학습 방법

기술 학습은 교재 및 코드트리로 개념을 익히고, 실습은 명령어·설정·관측 결과를 남깁니다. 개인 실습 환경에서 수행한 기록으로 실제 고객사 업무 경험과 구분합니다. 프로젝트의 현재 상태와 검증 한계는 각 문서에서 확인할 수 있습니다.

[문서 작성 및 검증 기준](docs/) · [장애 대응 사례집](10-troubleshooting/)
