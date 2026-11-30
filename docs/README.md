# Documentation & Evidence Standards

이 저장소의 문서는 학습 일자보다 기술 주제 중심으로 관리합니다. 기존 day-* 문서는 링크와 원문 보존을 위해 경로를 유지합니다.

## 기록 절차

1. 개념을 공부하고 자료 없이 핵심 원리를 설명합니다.
2. 필요한 경우 코드나 명령을 직접 실행하고 정상/실패 결과를 확인합니다.
3. 출처와 실제 결과, 해설 예시를 구분합니다. 이론 문서는 실습이 없는 경우 이를 표시합니다.
4. 주제에 맞는 폴더에 문서를 작성하고 해당 README 색인을 갱신합니다.
5. 비밀번호·토큰·개인 식별자·공인 IP·고객 로그를 검토 후 제거합니다.
6. git diff를 검토한 후 관련 파일만 커밋합니다.

## 검증 표기

- 개념 확인: 스스로 설명 및 질문에 답한 내용.
- 실습 확인: 실제 명령과 관측 결과가 기록된 내용.
- 독립 재현: 도움 없이 재현·실패 분석까지 확인한 내용.
- 미검증: 기존 기록이나 추가 검증이 필요한 항목. 새 실적처럼 표현하지 않음.

초기 진단은 게시하지 않습니다. 기존 기록은 역사적 자료로 보존합니다. Notion은 계획서, GitHub는 기술 결과물, TOEIC는 별도 저장소입니다.

## 파일 이름

- 기술 노트: topic-name.md (예: tcp-udp.md)
- 실습: labs/lab-name/README.md (필요한 설정과 비식별 출력 포함)
- 자동화: scripts/tool-name/README.md + 코드 + 테스트
- 장애 사례: 10-troubleshooting/INC-NNN-description/README.md
- 프로젝트: 11-projects/project-name/README.md

같은 개념을 여러 파일에 반복 작성하기보다 기존 문서를 보완하고 다른 문서에서 링크합니다.

## 양식

[기술 노트](templates/technical-note.md) · [실습](templates/lab.md) · [RCA](templates/rca.md) · [프로젝트](templates/project.md) · [도구 및 Markdown 팁](../Tools-and-Tips.md)
