# API-first 및 Organization Repository 설계 개정

## Abstract
v1.4의 주제 독립 Core·정적 Profile 설계에 최종 Organization 5개 Repository 구조, API-first Client/Backend 분리, Core/UI 라이브러리 독립성 및 단계적 물리 분리 전략을 반영한 v1.5 문서 개정 기록이다. 실제 구현 및 GitHub 변경 없이, 기존 B7-1 범위와 14일 초안 일정을 보존한다.

## 목차
- 사용자 프롬프트
- 작업 내역 및 결과
- 결정 및 제약
- 검증 및 다음 작업
- References

## 사용자 프롬프트

> 그리고 organization에서 최종적으로 document,  library와 app service 등의 repository를 적절하게 분리하고싶다.

> UI 관련 Repository는 따로 분리 될 필요 없는가?

> 왜냐하면 backend는 가능한 rest api 형태로 구성 가능할 것으로 보이기 떄문이다.

> 좋다 마음에 든다.

> 그래. 해당 Repository 구성과 설계 방향을 기존 기획·설계 문서 및 프로젝트 제안서 등에 반영하여 Codyssey-Term-Project-Documentation-v1.5.zip으로 제공하거라.

## 작업 내역 및 결과
- 기록 시각(KST): 2026-12-24 00:46:55.
- v1.4 원본 ZIP 및 스테이징의 모든 파일 바이트 대조 후 새 v1.5 사본으로 개정.
- 기획/Contract, 시스템/AWS, 프로젝트 제안서 담당 하위 에이전트가 병렬 개정. 리더가 README·협업·품질/추적·의사결정·하네스 및 Repository 전략 통합 검수.
- 최종 Organization 내 documentation, chatbot-core, chatbot-backend, chatbot-ui, chatbot-frontend. REST/HTTP를 통한 Client 독립성, Library의 Application 역의존 금지, Backend Profile·정본 및 Frontend 공개 표시 정보 경계 명시.
- [Repository 전략](../../docs/09-repository-strategy.md) 및 [CLI Repository 작업 가이드](../guides/repository-workflow.md) 추가. AGENTS.md/CLAUDE.md 간결한 참조, GitHub·Workflow·Quick Start 및 관련 스킬 갱신.
- 교차 Repo Issue/PR, 승인·CI·릴리스 버전 고정, 통합 검수·복구 및 추출 Gate. 품질 기준 RP01–RP07 추가.
- 제안서 개정 4 Markdown/PDF(13페이지), 기존 16개 WBS·Gantt·14일 기간 및 G3/G4 유지. 변경은 기존 WBS 1.2/1.3, 2.3/2.5, 3.2/4.1, 4.2/4.3에 반영. 이전 Profile 작업 및 일정 워크북 유지.

## 결정 및 제약
- 사용자 승인: 목표 5개 Repository 및 Configuration-driven·API-first·Modular Architecture, 재사용 가능한 Core/UI Library 방향. 실제 Organization 이름, 공개 범위, 권한 및 분리 단계는 팀 승인 대상.
- 초기에는 documentation + 임시 chatbot-service의 논리 모듈로 작업. 팀 준비 상태에 따라 Frontend/Backend 조기 분리 가능. G3 완료 및 안정화 후 승인에 따라 물리적 추출; 필수 제출 항목 아님.
- 기존 v0.1.1 7 operations/3 tables, v0.2 제안 27 operations/8 tables 유지. Browser Cookie 인증과 NGINX same-origin, AWS 기존 실행 구성을 유지. Mobile/CLI 등은 후속 가능성으로 인증·API 변경을 가정하지 않음.
- 원본 Contract는 documentation에 고정, 승인된 구현 명세는 Backend가 관리하며 소비자는 동일 버전 참조. 저장소나 라이브러리 버전과 API 버전은 구분.
- 사용자 지시 범위는 문서 및 하네스 개정만. 구현, Repository 생성·권한 설정·GitHub Issue/PR 쓰기·Merge, 패키지 게시, CI/CD 실행 및 AWS 배포는 수행하지 않음.

## 검증 및 다음 작업
- v1.4 대비 23개 수정·3개 추가·삭제 없음(총 103개 파일). 원본 Contract·참고자료·AWS 다이어그램·Excel 바이트 동일, 제안서 WBS/Gantt 두 표 내용 동일, 변경 Markdown의 로컬 링크·목차 앵커·코드펜스 검사 통과, 양 CLI 스킬 쌍의 동일성 확인. 최종 ZIP의 CRC 및 스테이징 바이트 대조 수행.
- 제안서 PDF 13페이지 전체 시각 검수, 핵심 텍스트 추출 및 렌더 결과 확인.
- 소프트웨어 런타임 검증, Library 독립 설치, 실제 REST/AI 테스트, 권한 또는 배포 검증은 NOT RUN.
- 다음 G0/G1에서 실제 GitHub Organization 및 Repo/권한·공개 여부·모듈 경계·명세 버전·팀원 가용 일정 합의. Baseline 완료 이후 안정성 확보와 팀 승인에 따라 분리 진행.

## References
- [README](../../README.md), [기획](../../docs/01-planning.md), [계약](../../docs/02-api-contract.md), [시스템 설계](../../docs/03-system-design.md), [AWS](../../docs/04-aws-infrastructure.md).
- [Repository 전략](../../docs/09-repository-strategy.md), [협업](../../docs/05-collaboration.md), [품질](../../docs/06-test-quality-cicd.md), [결정](../../docs/08-decision-and-audit.md).
- [제안서](../../docs/project-management/Codyssey-Term-Project-Proposal.md), [일정 관리](../../docs/project-management/Codyssey-Term-Project-Schedule.xlsx).
