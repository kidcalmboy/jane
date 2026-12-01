# Infrastructure & Security Engineering Lab

> 보안·인프라 솔루션 엔지니어를 목표로, 기술 원리와 재현 가능한 실습·장애 분석을 축적하는 개인 포트폴리오입니다.

**Focus:** Linux · Network · Database · Security · Automation  
**Environment:** Windows / VirtualBox / Ubuntu Server (기존 개인 실습 환경)

## Selected work | 대표 사례

| 사례 | 핵심 검증 | 근거 |
| --- | --- | --- |
| [systemd 서비스 자동 복구](10-troubleshooting/INC-001-systemd-restart/README.md) | SIGKILL로 실패 재현 → systemd 재시작 → 새 PID 및 반복 로그 확인 | 기존 실습 문서에 기록된 결과; 독립 이해도 평가 미완료 |
| [Ubuntu VM 및 SSH 구성](01-linux/day-00-ubuntu-server-virtualbox-network-ssh.md) | NAT·포트 포워딩·SSH 구성 및 접속 학습 | 기존 실습 기록; 현재 재검증하지 않음 |

개인 격리 실습이며 실제 고객사 운영 경험이 아닙니다. 문서에 있는 기존 관측 기록은 보존하되, 새로 수행하지 않은 실험이나 숙련도를 완료로 표현하지 않습니다.

## Technical library | 분야별 기술 기록

| 분야 | 문서 | 현재 공개 자료 |
| --- | --- | --- |
| CS·인프라 기초 | [00-foundations](00-foundations/) | 준비 중 |
| Linux | [01-linux](01-linux/) | 기존 기술 노트·실습 |
| Network | [02-network](02-network/) | 준비 중 |
| Database | [03-database](03-database/) | 준비 중 |
| Web Infrastructure | [04-web-infrastructure](04-web-infrastructure/) | 준비 중 |
| Containers | [05-container](05-container/) | 준비 중 |
| Monitoring | [06-monitoring](06-monitoring/) | 준비 중 |
| Cloud | [07-cloud](07-cloud/) | 준비 중 |
| Automation | [08-automation](08-automation/) | [Python 출력·문자열 포매팅](08-automation/python/01-output-formatting.md) · [Python 입력·자료형 변환](08-automation/python/02-input-type-conversion.md) |
| Security | [09-security](09-security/) | 준비 중 |
| Troubleshooting / RCA | [10-troubleshooting](10-troubleshooting/) | 기존 실습 기반 사례 1건 |
| Projects | [11-projects](11-projects/) | 완성 프로젝트 미등록 |

## How to read this repository

- **기술 노트:** 정의 → 작동 원리 → 예제 → 실무 적용 → 스스로 설명한 내용.
- **실습:** 환경 → 재현 절차 → 실제 출력 → 해석 → 정상/실패 검증 → 원상 복구.
- **RCA:** 증상과 영향 → 가설 → 증거 → 원인 → 조치 → 복구 검증 → 재발 방지.
- **프로젝트:** 요구사항 → 구성도 → 설치·운영 → 테스트 → 한계 및 개선.

[기록·검증 원칙](docs/README.md) · [기술 노트 양식](docs/templates/technical-note.md) · [실습 양식](docs/templates/lab.md) · [RCA 양식](docs/templates/rca.md) · [프로젝트 양식](docs/templates/project.md)

## Documentation policy

Notion은 개인 계획서로 사용하고, 이 저장소에는 실제로 학습한 기술 지식과 증빙만 정리합니다. 최초 진단 점수·미수행 계획·단순 일일 진도·TOEIC는 포함하지 않습니다. 새로운 문서는 설명 및 직접 풀이/실습 확인 후 추가합니다. 기존 자료는 현재 숙련도와 별도로 보존합니다. 비밀번호·토큰·개인정보·고객 데이터는 저장하지 않습니다.

TOEIC는 별도 저장소에서 관리합니다.
