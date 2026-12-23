# 의사결정 백로그 및 문서 패키지 검수

## Abstract
B7-1과 원본 API v0.1.1에서 정해진 사항 및 사용자 확정 브랜드·Organization·저장소 명칭을 구현 전 팀 승인 대상과 구분하고, 문서 수준 검증 범위를 명시한다. 확인되지 않은 환경·인프라·실행 결과를 완료 처리하지 않는다.

## 목차
- 결정 기준
- 팀 승인 백로그
- 원본 검증 및 출처 보존
- 문서 검수
- References

## 1. 결정 기준

**확정된 요구사항:** B7-1 R01~R07, Python/FastAPI, 외부 접속, 인증 사용자 질문/응답, 서버 AI 호출, 사용자별 DB 축적 및 조회, 로그/오류/입력 검증, PR 협업 및 4인 유의미한 커밋 10회. 프로젝트의 현 기준 계약은 v0.1.1의 7 API operation과 공통 형식, cookie session, 최근 5쌍, Repository/AI/Log 연동 규격이다. SQLite는 미션 권장 및 기준 설계 선택이다.

**사용자 확정 설계 방향(2026-12-24, v1.4):** Domain-independent Core와 Configuration-driven Profile 분리. Basic의 `general`에서 Baseline의 `codyssey`로 설정을 교체하며, Extension의 범용 기능도 특정 미션/주제명을 Core에 고정하지 않는다. static Profile 로딩 방식, 파일 배치·검증의 구체 설계는 팀 구현 승인 대상이다. 원본 API/DB 수량, 데이터 격리, 14일 일정 불변. [시스템 설계](03-system-design.md).

**사용자 확정 설계 방향(v1.5, 2026-12-24):** Configuration-driven + API-first + Modular Architecture 및 5개 최종 Repository 분리 방향. 논리적 분리 우선 및 단방향 패키지/HTTP 의존, 물리 분리는 G3·안정화와 승인 후 추진. 기존 계약 및 일정 불변. 구체적 운영·분리 시점은 팀 승인 사항이다. [Repository 전략](09-repository-strategy.md).

**사용자 확정 명칭 및 시작 상태(v1.6, 2026-12-24):** Organization Lumen Mentis(`lumen-mentis`), 제품명 Lumen, 슬로건 *Illuminate the Mind, Enlighten the World.*, 승인 로고, 첫 예정 제품 릴리스 코드명 Australopithecus, 최종 저장소 명칭 `documentation`, `core`, `backend`, `frontend`, `ui`. Codyssey는 첫 적용 사례이다. 조직 구성 및 팀원 초대 진행은 사용자 보고이며 수락, 접근 권한, 실제 저장소 개설·보호 규칙·팀 승인 상태는 미검증이다. 출시 코드명은 API 버전 또는 문서 개정 번호와 별개이며 실제 출시를 의미하지 않는다. [브랜드](10-brand-identity.md), [협업](05-collaboration.md).

**제안:** 아래 항목은 사용자 확정 방향을 구체화한 구현·운영 권고 또는 미결 사항이다. 팀은 G0/G1 단계에서 우선순위를 정하고 승인한다.

## 2. 팀 승인 백로그

| ID | 결정 제목 | 현재 제안 및 대안 | 책임/검증 | 요구 승인 |
|---|---|---|---|---|
| D01 | 팀 저장소·역할 배정 | 계약 출처와 실제 Organization/저장소 구분. `lumen-mentis`, 최종 5개 명칭 확정. 초기 documentation을 사람 관리자가 구성. 초대 사용자 보고; 수락·실제 계정·역할·권한·공개 범위·보호 규칙·실제 개설 확인 필요. A frontend, B DB+설계, C backend, D 총괄/AI/로그/배포. | D 및 전원, 업무 분담 확인 | G0 |
| D02 | UI 기술과 명칭 | React SPA + Vite 권고, 일정에 따라 단순 UI/SSR; 서비스 이름 Lumen 확정, Codyssey Profile 첫 적용. UI 기술 상세는 미결 | A·C, API-Cookie/공통 상태 | G0/G1 |
| D03 | 애플리케이션 구조 | Layered Modular Monolith, SQLAlchemy 또는 SQLite 표준 모듈. 앱 기능 모듈 및 배포 단위 1개 | B·C·D, 경계/DI/테스트 검증 | G1 |
| D04 | AI 정책 | 매니저·튜터는 Profile의 정적 질문/시스템 정책으로만 구분, RAG/자동 GitHub 미포함. 모델·제공자·토큰·예산 설정 | D 및 전원, 학습 답변 수용 기준 | G1 |
| D05 | 인증·보안 | 쿠키 계약 유지, 비밀번호 해싱·세션 토큰 해시, Origin 누락/불허·CSRF·만료 정리·비밀관리 상세 | B·C·D; 실제 API 스키마·부정 케이스 | G1 |
| D06 | 입력·동시성·오류 | 질문 검증, 답변 공백 정책, 400/422 구분, 자동 POST 재시도 금지, 사용자별 동시 요청 및 잠금 정책 | B·C·D; 오류 코드/로그/저장 일치 | G1 |
| D07 | 인프라 | EC2+NGINX+Docker+EBS SQLite, 비공개 DB subnet 주소 확보. 리전, 사양, 퍼블릭 주소, 도메인/TLS, 운영 예산 결정 | D·B; 외부 접속, DB 지속성, 비용 | G1/G3 |
| D08 | 운영 및 배포 | 로그 보존/접근, 백업/복원, timeout·rate limit, RPO/RTO·부하/SLO 수치·배포 권한을 측정 후 확정 | D 및 전원; 복원·경보·수동 최종 검수 | G1/G3 |
| D09 | 협업 | main 단일 안정 브랜치 기반 GitHub Flow, 독립 인간 승인, merge commit 우선, branch ruleset·권한 검증 | D 및 전원; 실제 설정·PR 기록 | G0 |
| D10 | 테스트 기준 | 자동 테스트·품질 게이트·AI 사람 평가·배포 smoke, 성능 및 비용 한계는 실측 후 제안값 승인 | A~D, QA 검토 | G1/G3 |
| D11 | 데이터 보호 | 메시지 저장 목적·보존·삭제 정책 및 평가용 합성 데이터, 운영자 접근 관리 | B·D; 격리/삭제/백업 복구 | G1 |
| D12 | Extension 승인 | 다중 Conversation·Project·Tag·Admin 여부, 27 API operation/8 tables 및 정식 OpenAPI·마이그레이션 합의 | A~D, Baseline 보존·회귀·복원 검증 | G4 |
| D13 | DB 서버 확대 | Extension과 독립된 결정. SQLite 한계 측정 후 PostgreSQL/RDS 검토; 비용·보안·이행 검토 | B·D; 성능/데이터 정합 및 사전 복구 | G4 이후 |
| D14 | Profile 기반 특화 | 방향 Accepted(사용자). 상세 제안: `config/application.yaml` 및 `config/profiles/`, 시작 시 allowlist 기반 단일 Profile, 공개 UI만 분리 투영, 내부 prompt 비공개, 배포 Profile별 DB 분리, 프롬프트 정책 변경 검증/롤백. 동적 선택·실시간 변경은 제외 | B/C/D/A; PF01–PF09 및 승인 후 PF10, 원본 계약 불변, Profile 간 격리 검토 | 사용자 방향 확정, 상세 G1 팀 승인; G3 검증 |
| D15 | Repository 및 API-first | 방향 Accepted(사용자). 확정 명칭은 `lumen-mentis/documentation` 및 `core`, `backend`, `frontend`, `ui`. documentation 우선 구성; 구현 단계에서 필요 시 임시 chatbot-service 내 논리 모듈 작업 선택. 조기 Frontend/Backend 분리는 팀 준비 확인, G3·안정화 후 Core/UI 추출 승인. API/Package 버전 고정, Consumer 검증, Release manifest. | A/B/C/D; RP01–RP07 및 승인된 저장소 권한 검증 | 상세 G0/G1; 물리 추출 별도 승인 |
| D16 | 브랜드 및 릴리스 식별 | 명칭·로고·슬로건·첫 예정 제품 릴리스 코드명 Accepted(사용자). [브랜드](10-brand-identity.md)를 정본으로 사용. 실제 릴리스 날짜/제품 버전 및 태그는 승인 후 결정; API v0.1.1/v0.2·문서 v1.6과 별개. | D 및 전원, 실제 문서 정합성과 출시 승인 검증 | 명칭 확정; 실제 제품 릴리스는 별도 승인 |

결정 기록 형식: Decision ID, 상태(Proposed/Accepted/Rejected/Superseded), 날짜, 결정자, 관련 Issue/PR, 대안 및 근거, 영향 문서/테스트, 후속 작업. 승인된 결정은 관련 모든 문서에 반영한다.

## 3. 원본 검증 및 출처 보존

- [원본 Contract 파일](api-contracts/original/README.md) 40개: GitHub connector에서 2026-12-23 main ref로 조회. 원본 바이트는 수정하지 않음.
- [Git blob SHA manifest](api-contracts/source-manifest.json)의 40개 blob SHA와 저장된 파일 내용의 Git blob hash 비교.
- OpenAPI 인덱스와 7개 Path Item 및 19개 JSON Schema: 전체 27 JSON 파싱, Draft 2020-12 메타스키마 검사 19건, 상대 참조와 JSON Pointer 대상 71건 검사.
- 사람이 읽는 [통합 계약](02-api-contract.md)의 JSON 예시 15개를 원본 스키마로 검증. 7개 API 상태 코드 목록 원본 Path Item과 대조.
- 단일 Git commit으로 pin된 스냅샷은 아님. 각 blob SHA를 기록하였으며 재확인 시 변경된 계약은 별도 버전으로 검토할 것.
- [미션지](references/missions/) 14개(선행 13개 + B7-1), [기존 기획 설계안](references/designs/) 2개를 원문 기준으로 동봉. [입력 자료 SHA-256 목록](references/source-manifest.json) 참조.
- AWS 아이콘 원본 PPTX 2개는 사용자 제공 자료로 직접 검토·사용. 용량 및 중복을 줄이기 위해 전체 덱은 ZIP에 재복제하지 않고 자체 완결적인 PNG/SVG 결과와 원본 출처만 포함.

## 4. 문서 검수

| 구분 | 검수 항목 | 결과 |
|---|---|---|
| 요구사항 | 기획/시스템/품질/학습 반영표 R01–R07 매핑 | 문서 검토 |
| 범위 | Basic/Baseline/Extension의 정의 및 계약 버전, 7/27 operations, 3/8 tables | 교차 검토 |
| 정본 | 40개 Git blob 해시 일치 | PASS |
| 스키마 | 27개 JSON 구문, 19개 Draft 2020-12, 71개의 상대 ref 대상 | PASS |
| 예시 | 통합 계약 JSON 예시 15개 및 7개 API별 HTTP 코드 집합 | PASS |
| 운영/품질 | 실패 경로, 보안, QA/QC와 인간 승인, CI/CD 설계 | 설계 검토; 실제 실행 별도 |
| 문서 가독성 | 신규 Markdown의 제목·Abstract·목차·References, 로컬 링크 및 목차 앵커 | PASS (초기 패키지의 26개 신규 Markdown에 대한 이력; 원본 스냅샷의 형식 예외) |
| AWS | 두 아이콘 덱 기반 SQLite 및 RDS 선택안 Light/Dark 도식 4종 | 시각 검토; AWS 미생성 |
| 하네스 | Codex/Claude Code 진입점, 공통 가이드, 4개 스킬 각 2개 동일 사본, handoff | 구성 및 YAML frontmatter 검증; CLI 실제 실행 NOT RUN |
| Profile 설계(v1.4) | 기획·계약 해설·HLD/Business Logic·AWS·QA/CICD·협업·제안서·하네스의 일관성, 원본 계약 및 요건 보존 | 문서 수준 교차 검토. 실제 Profile 로더/AI/배포 검증 NOT RUN |
| Repository 설계(v1.5) | 5개 목표/초기 논리 모듈·Package/REST 경계·교차 PR·승인된 명세 고정 참조·호환 릴리스 | 문서 교차 검토 및 변경 Markdown 링크·목차 앵커·코드펜스 검사 PASS; 원본·Excel 동일. 실제 Repo·Library·소비자 CI·릴리스/분리는 NOT RUN |
| 브랜드·Organization 개정(v1.6) | Lumen Mentis/Lumen/슬로건/로고, 첫 예정 코드명, repository 명칭과 가이드/제안서·WBS 정합성, 원본 스냅샷 보존 | 문서 수준 검수 범위. 최종 패키지 검증 증거는 이번 handoff 기록 참조. 실제 가입·개설·권한·릴리스는 NOT RUN |
| 실행 검증 | FastAPI, DB, 외부 AI, GitHub 변경, CI/CD/배포 | NOT RUN — 구현 없음 |

원본에 없거나 모호한 계약 해석은 [통합 계약 §12](02-api-contract.md) 및 위 결정 백로그에 표시. 독립 OpenAPI 전용 유효성 도구/실제 FastAPI는 사용하지 않았으며, 사용자 팀의 승인·역할 확정·실제 리소스 생성·공개 URL 검증은 수행하지 않았다. 사용자가 승인한 v1.4 및 v1.5의 아키텍처 방향, v1.6 Organization/브랜드/저장소 명칭 및 팀 승인 전 상세 구현 설계를 구분한다. 사용자 방향 외 신규 상세 설계는 문서 초안/팀 리뷰용이며 실제 구현·배포 완료가 아니다.

## References
- [B7-1 미션지](references/missions/B7-1.pdf).
- [원본 API 계약 v0.1.1](https://github.com/bs7703/B7-1/tree/main/chatbot-api-contracts-main/chatbot-api-contracts) (2026-12-23 확인).
- [기존 Baseline 설계](references/designs/baseline-design-v0.1.1.md), [기존 Extension 설계](references/designs/extended-design-v0.2.md).
- [시스템 설계](03-system-design.md), [AWS 설계](04-aws-infrastructure.md), [협업](05-collaboration.md), [품질](06-test-quality-cicd.md).
- [Repository 전략](09-repository-strategy.md), [브랜드](10-brand-identity.md).
