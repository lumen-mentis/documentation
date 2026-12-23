# 주제 독립 Core 및 정적 Profile 설계 개정

## Abstract
v1.3 문서 패키지에서 Basic/Baseline/Extension의 단계적 구조를 유지하되, 특정 서비스 주제가 Core의 구현에 고정되지 않도록 정적 Profile 기반 특화 설계를 v1.4에 반영한다. 기존 API Contract, 논리 DB 스키마와 최대 14일 일정의 범위를 유지한다.

## 목차
- 사용자 프롬프트
- 작업 내역 및 결과
- 결정 및 제약
- 검증 및 다음 작업
- References

## 사용자 프롬프트

> baseline과 extended에서 특정 주제를 타겟으로 개발이 진행되지만,
> 가능하다면 구현 자체는 주제에 의존성이 없이 static file 설정 등으로 유연하게 수정 할 수 있는
> 범용적으로 사용할 수 있는 방향으로 개발하고싶다.

> 그래. 해당 설계 방향을 기존 기획·설계 문서와 프로젝트 제안서 등에 반영하여 Codyssey-Term-Project-Documentation-v1.4.zip으로 제공하거라.

## 작업 내역 및 결과
- 기록 시각(KST): 2026-12-24 00:28:10
- v1.3 문서 및 원본 자료를 기준으로 README·기획·Contract 해설·시스템/인프라·협업·테스트·추적표·결정 기록·프로젝트 제안서(Markdown/PDF)와 CLI 공통 가이드를 개정.
- 기획/계약, 시스템/AWS 설계, 프로젝트 제안서 담당 하위 에이전트가 문서를 병렬 개정하고 리더가 교차 검수.
- 시스템 설계에 공통 Core, 시작 시 Profile을 선택·검증하는 구성 계층, 공개 UI 자산 및 서버 전용 프롬프트의 경계, 단일 AI API 호출과 DB 격리 규칙을 명세.
- 테스트/품질은 PF01–PF10을 추가. 기존 7 API/3 논리 테이블과 제안 27 operations/8 테이블 유지.
- 기존 WBS 1.2·2.4·3.1·3.2·4.1·4.2에 Profile 작업을 편입. 일정 워크북의 16개 작업, 14일 기간 및 Gate 유지.
- 새로운 [Profile 개발 가이드](../guides/profile-development.md)와 기존 Codex·Claude Code 진입점의 참조를 연결.

## 결정 및 제약
- 사용자 승인: 주제 독립 Core 및 설정 기반 특화의 방향. 세부 구성 스키마·파일 경로·운영 조건은 향후 팀 G1 승인 대상.
- 배포 단위 Profile(general/codyssey), 기동 시 명시 선택, 읽기 전용 정책 스냅샷. 다른 주제 확장은 추가 Profile과 검증·배포로 수행.
- 매니저/튜터는 기존 질문에 적용되는 AI 응답 정책이며 관리자 인증 권한과 구분. Baseline의 성공 Q/A 최대 5쌍 정책은 원본 계약 준수. 승인된 Extension의 DB 관리자 문맥 값에 한해 Profile 기본값보다 우선.
- 다른 주제별 별도 DB/볼륨 또는 승인된 명시적 데이터 이행. 사용자별/실시간 Profile 선택, 핫 리로드, RAG 및 자동 미션 자료 조회는 이번 범위 아님.
- 애플리케이션 코드, 실제 구성 파일·프롬프트 및 테스트 실행 파일 작성, GitHub Issue/PR 작성·Merge 또는 AWS 배포는 수행하지 않음.

## 검증 및 다음 작업
- 문서 수준의 동일 계약·아키텍처·일정·품질 기준 교차 검수. v1.3 대비 15개 수정, 2개 추가, 삭제 없음(총 100개 파일). 원본 Contract·미션·참고 설계·다이어그램·일정 Excel 바이트 동일, 변경 Markdown의 로컬 링크 검사 통과. 제안서 PDF 12페이지 시각 검수 및 텍스트 추출 점검 완료. 최종 ZIP의 CRC와 스테이징 파일 바이트 대조를 수행.
- 실제 CLI, 로더, API, AI 응답, DB, CI/CD, AWS 등의 런타임 검증은 NOT RUN. 문서 작성 작업으로 한정.
- 향후 G0/G1 승인에서 구성 검증 규격과 팀 책임을 확정, Basic Core와 general Profile을 먼저 개발한 뒤 codyssey Profile로 적용. PF01–PF09에 따른 검증 이후 Baseline G3 인수.
- G3 검증과 G4 승인을 완료하고 잔여 기간이 충분할 때만 Extension과 PF10을 수행.

## References
- [README](../../README.md)
- [기획](../../docs/01-planning.md), [Contract](../../docs/02-api-contract.md), [시스템 설계](../../docs/03-system-design.md), [AWS](../../docs/04-aws-infrastructure.md)
- [협업](../../docs/05-collaboration.md), [품질](../../docs/06-test-quality-cicd.md), [의사결정](../../docs/08-decision-and-audit.md)
- [프로젝트 제안서](../../docs/project-management/Codyssey-Term-Project-Proposal.md), [일정 워크북](../../docs/project-management/Codyssey-Term-Project-Schedule.xlsx)
