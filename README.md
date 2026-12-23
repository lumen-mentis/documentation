# Lumen — Codyssey Term Project Documentation v1.6

## Abstract
Lumen Mentis([lumen-mentis](https://github.com/lumen-mentis))의 범용 AI 챗봇 제품 **Lumen**을 기획·설계하는 개발 전 문서 패키지(v1.6). Codyssey 학습 지원은 Lumen의 첫 적용 사례이다. B7-1 필수 요구사항과 API Contract v0.1.1을 기준으로 최소 제출 가능 제품(Baseline)을 정의하고, 이후 확장(Extension)을 별도로 설계한다. Basic은 주제 독립적인 공통 챗봇 구조를 의미한다. Baseline은 정적 Profile에 의한 Codyssey 특화이며, Extension도 재사용 가능한 범용 기능 중심으로 구성한다. Configuration-driven + API-first + Modular Architecture 및 재사용 가능한 Core/UI Library를 목표로 한다. 제안서 및 WBS·Gantt Chart 일정 관리 워크북을 포함한다. 본 패키지는 팀 합의와 향후 CLI 에이전트 작업의 출발점이며, 구현 완료 또는 실제 배포를 의미하지 않는다.

## 목차
- 브랜드 및 버전 체계
- 프로젝트 설계 방향
- Organization 및 Repository 전략
- 문서 구성 및 읽기 순서
- 프로젝트 일정 관리
- 팀 의사결정 및 범위
- CLI 시작
- 검증 및 제출
- References

## 브랜드 및 버전 체계

<img src="docs/assets/lumen-logo.png" alt="Lumen Mentis 공식 로고" width="144">

**Lumen Mentis** · **Lumen**  
*Illuminate the Mind, Enlighten the World.*  
지성에 빛을 비추고, 세상을 밝히다.

| 구분 | 확정 내용 |
|---|---|
| Organization | [`lumen-mentis`](https://github.com/lumen-mentis) |
| Product | Lumen |
| 첫 적용 사례 | Codyssey 미션 학습 지원 (`codyssey` Profile) |
| 첫 Major Release 코드명 | Australopithecus (계획; 미출시) |
| 문서 패키지 | v1.6 |
| API Contract | v0.1.1 Baseline, v0.2 Extension 제안 |

코드명은 제품 릴리스의 식별자이며 문서 패키지 버전, API Contract 버전, Library 버전과 독립적이다. 제품의 실제 릴리스 및 버전 태그는 검증·사람 승인 전 확정하지 않는다. 확정 브랜드와 로고의 사용 기준: [브랜드 정체성](docs/10-brand-identity.md).

## 프로젝트 설계 방향

범용 AI 챗봇(Basic)에서 Codyssey 미션 수행 지원(Baseline)으로 특화한 후, 팀의 역량과 일정에 따라 학습 관리 기능으로 확장(Extension)하는 단계적 개발 전략.

```mermaid
flowchart TD
    A["<b>Basic</b><br/>범용 AI 챗봇 서비스 · general Profile<br/><br/>회원가입 및 인증<br/>AI 질문·응답 처리<br/>문맥 구성 및 대화 기록<br/>예외 처리 및 로깅"]
    B["<b>Baseline · v0.1.1</b><br/>Codyssey 미션 수행 지원 서비스 · codyssey Profile<br/><br/>Basic의 공통 구현 재사용<br/>미션 수행 매니저 역할<br/>기술 학습 튜터 역할<br/>B7-1 필수 요구사항 충족 목표<br/><br/>HTTP API 7개 · DB 테이블 3개"]
    C["<b>Extension · v0.2 제안</b><br/>범용 대화 관리 기능 확장<br/><br/>Baseline의 공통 구현 재사용<br/>다중 대화방<br/>Project 및 Tag 기반 대화 관리<br/>관리자 문맥 설정<br/><br/>HTTP API operation 27개 · DB 테이블 8개"]
    A --> B
    B -->|"팀 합의 및 개발 여력 확보"| C
    classDef baseline stroke:#3b82f6,stroke-width:2px;
    classDef extension stroke:#8b5cf6,stroke-width:2px;
    class B baseline;
    class C extension;
```

- **Basic:** 주제 독립적인 공통 서비스 및 Core/UI 모듈, 범용 `general` Profile 확보.
- **Baseline:** 같은 Core에 `codyssey` Profile 적용. B7-1 충족, v0.1.1 API Contract 유지.
- **Extension:** 동일한 Core의 범용 대화방·Project·Tag·문맥 관리 기능 확장. v0.2는 제안이며 G3 완료 및 G4 승인 이후 착수.

### Configuration-driven 설계 원칙

```mermaid
flowchart TD
    P["정적 Profile<br/>general / codyssey"] --> L["시작 시 로딩·검증"]
    L --> B["Backend<br/>REST API · 인증 · Service · Repository"]
    L --> U["공개 UI 메타데이터만 반영"]
    B --> C["Core Library<br/>Context · Prompt · Profile · AI Adapter"]
    C --> A["외부 AI API"]
    U --> W["Frontend Application"]
    W -->|"REST / HTTP"| B
    W --> UI["UI Library"]
    classDef config stroke:#8b5cf6,stroke-width:2px;
    classDef core stroke:#3b82f6,stroke-width:2px;
    class P,L,U config;
    class C core;
```

- `CHATBOT_PROFILE=general|codyssey`로 하나의 배포 Profile을 선택. 정적 설정 파일 및 프롬프트를 서버 시작 시 검증·로딩한다.
- 공개 API 및 DB는 Profile에 종속되지 않는다. Manager/Tutor는 AI 응답 정책이며 별도 사용자 권한이 아니다.
- Backend 프롬프트·내부 설정은 공개 정적 웹 경로에 포함하지 않는다. Frontend는 공개 가능 필드만 정적 자원으로 반영한다. 비밀값은 환경 변수 등 승인된 비밀 주입 경로만 사용한다.
- Baseline의 최근 성공 Q/A 최대 5쌍은 계약상 고정이다. Extension에서만 승인된 관리자 문맥 정책을 우선 적용한다.
- 다른 주제의 배포는 별도 DB로 분리하거나 승인된 데이터 이전 절차를 적용한다. 사용자별 Profile 선택, 실시간 변경, RAG/자동 미션 자료 조회 및 새 도메인 업무 기능은 범위 밖이다.

설정 파일의 구체적인 구조 및 검증 규칙은 [시스템 설계](docs/03-system-design.md)를 단일 기준으로 사용한다. 본 패키지는 문서 설계만 포함한다.

세부 설계: [시스템 설계](docs/03-system-design.md) · [프로젝트 기획](docs/01-planning.md).

## Organization 및 Repository 전략

[확정 Organization](https://github.com/lumen-mentis)과 목표 Repository 명칭:

```text
lumen-mentis/
├── documentation
├── core
├── backend
├── frontend
└── ui
```

| Repository | 책임 |
|---|---|
| documentation | 기획·설계·원본 Contract·협업·품질·제안서·인수 기록 |
| core | 주제·웹 프레임워크·특정 DB 독립 Python Library |
| backend | 독립 REST API Service, 인증·Business Logic·DB·Profile 구성 및 승인된 구현 명세 |
| frontend | Page·Routing·상태·API Client·공개 Profile 표시 자원 |
| ui | API 호출 및 특정 주제에 의존하지 않는 UI Component Library |

```mermaid
flowchart LR
    D["documentation"] -. 설계·정본 참조 .-> B
    F["frontend"] -->|HTTP REST| B["backend"]
    F -->|Package| U["ui"]
    B -->|Package| C["core"]
```

- Client와 Backend는 승인된 REST API Contract로만 연동하며 소스 역의존이 없음. Web Client는 NGINX same-origin HTTPS와 기존 Cookie 인증 유지; Mobile/CLI는 향후 검토 대상.
- Backend의 현재 승인 API 명세를 버전·commit으로 고정하고 documentation의 원본 v0.1.1 및 해설, Frontend Mock과 동기화한다.
- 초기에는 `lumen-mentis/documentation`과 임시 통합 Repository(`chatbot-service`, 전환 방식의 예시 명칭) 내 논리 모듈 분리를 권장. 팀 준비에 따라 Frontend/Backend 조기 분리를 승인할 수 있으나, Core/UI 물리적 Library 추출은 G3 및 안정화 이후 검토한다. 최종 5개 Repository 생성·분리는 14일 내 필수 제출 조건이 아니다.
- Repository 분리는 배포 단위의 변경을 의미하지 않는다. 기존 AWS EC2·NGINX·FastAPI·SQLite 아키텍처 유지.
- GitHub Organization 권한, 교차 저장소 협업, 버전·릴리스 및 분리 Gate: [Repository 전략](docs/09-repository-strategy.md).

## 문서 구성 및 읽기 순서

| 순서 | 문서 | 주요 질문 |
|---|---|---|
| 00 | 프로젝트 제안서 ([Markdown](docs/project-management/Codyssey-Term-Project-Proposal.md) / [PDF](docs/project-management/Codyssey-Term-Project-Proposal.pdf)) | 왜 개발하며, 범위·역할·일정·완료 기준에 무엇을 합의해야 하는가? |
| 01 | [프로젝트 기획](docs/01-planning.md) | 무엇을, 누구를 위해, 어디까지 개발하는가? |
| 02 | [통합 API Contract](docs/02-api-contract.md) | 팀 간 인터페이스가 무엇인가? |
| 03 | [시스템 설계](docs/03-system-design.md) | 웹·API·AI·DB의 책임과 처리 흐름은 무엇인가? |
| 04 | [AWS 인프라 설계](docs/04-aws-infrastructure.md) | 서비스가 어디서 실행되며 외부 요청은 어떤 경로를 따르는가? |
| 05 | [협업 규칙](docs/05-collaboration.md) | 네 사람이 어떻게 분담하고 변경을 합의하는가? |
| 06 | [테스트·품질·CI/CD](docs/06-test-quality-cicd.md) | 어떻게 동작과 품질을 증명하고 안전하게 출시하는가? |
| 07 | [미션 학습 개념 반영표](docs/07-mission-traceability.md) | 선행 미션 13개의 학습 요소를 어디에 적용하는가? |
| 08 | [의사결정 및 문서 검수](docs/08-decision-and-audit.md) | 무엇이 확정되었고, 무엇을 승인해야 하는가? |
| 09 | [Organization 및 Repository 전략](docs/09-repository-strategy.md) | Repository, 패키지, 배포 단위의 경계 및 단계적 분리를 어떻게 관리하는가? |
| 10 | [브랜드 정체성](docs/10-brand-identity.md) | Lumen Mentis, 제품 Lumen, 브랜드 및 릴리스 코드명을 어떻게 사용하며 버전과 구분하는가? |
| 일정 | [WBS 및 Gantt Chart (Excel)](docs/project-management/Codyssey-Term-Project-Schedule.xlsx) | 실제 작업·담당·일정·진행 상태를 어떻게 관리하는가? |

- **정본:** [원본 계약](docs/api-contracts/original/README.md), [Git blob SHA 목록](docs/api-contracts/source-manifest.json), [B7-1 미션지](docs/references/missions/B7-1.pdf).
- **참고 설계:** [v0.1.1](docs/references/designs/baseline-design-v0.1.1.md), [v0.2](docs/references/designs/extended-design-v0.2.md). 이전 설계안은 참고자료이며 확장 계약이 이미 승인된 것은 아님.
- 원본 파일은 형식 재편집 대상이 아니며, 원본 상대 경로와 데이터 규격 보존.

## 프로젝트 일정 관리

- [프로젝트 제안서](docs/project-management/Codyssey-Term-Project-Proposal.md)의 5장: 개발 단계, 16개 WBS 작업 패키지, Gantt Chart 및 G0–G5 Milestone의 최대 14일 제안 기준.
- [일정 관리 워크북](docs/project-management/Codyssey-Term-Project-Schedule.xlsx): 팀원별 책임, 작업 일정 및 진행 상태를 관리하는 편집 가능한 Excel 파일. WBS와 연동된 Gantt Chart로 전체 일정을 확인.
- 초기 가정: 최대 14일. D1-D7 Baseline 완료(G3) 목표, D8-D14는 필수 안정화·검증·제출 예비 기간; G3 완료·G4 승인 및 충분한 잔여 일정 확보 시만 Extension 수행. Excel에 입력된 2027-01-04는 착수일 예시이며 실제 시작일·제출일·개인별 공수는 미확정. 또한 미션의 120시간은 학습 기준 시간으로 실제 개발 공수와 동일하지 않음.
- 사용 절차: Excel의 START.HERE 탭을 확인한 후 WBS 탭에서 착수일(C5), 제출일(F6), 팀원(J6:J9), 작업별 시작/종료 일차 및 상태를 설정. Gantt 탭은 14일 일단위로 자동 표시하며 보기일(C7)로 이동. Milestones 탭에서 실제 승인일과 증빙을 관리. WBS 작업과 GitHub Issue/PR을 연결하고, 매일 진행 상태·지연·차단 사항 및 Gantt Chart를 확인.
- Profile 로딩·정책 반영 및 검증은 기존 WBS 1.2·2.4·3.1·3.2·4.1·4.2에 포함. 기존 16개 작업, 14일 일정은 유지하며 추가 개발 단계나 독립 WBS를 생성하지 않는다.
- Repository/모듈·정본 및 CI 합의는 기존 WBS 1.2·1.3에, 계약 및 소비자 검증은 2.3·2.5, 통합·품질 확인은 3.2·4.1, 릴리스 증거는 4.2·4.3 범위에 포함. 물리적 분리는 후속 승인 작업으로 이번 일정에 추가하지 않는다.
- Baseline 제출 목표(G3)를 우선 유지. D7 G3 미달 시 2주 차 전체를 필수 검증·안정화·제출에 우선 사용. G4에서 Extension 착수 여부 승인 후 잔여 기간에 한해 반영하며 일정 지연 시 Extension을 연기 또는 제외.
- 상세 날짜 변경 시 선후행 작업 및 Milestone을 재검토. 결정 사항은 Issue·PR과 handoff에 기록하며, Excel과 GitHub의 자동 동기화를 가정하지 않음.

## 팀 의사결정 및 범위

1. B7-1 필수 요구사항(R01–R07)을 최우선으로 제출 가능 Baseline 확보.
2. v0.1.1 HTTP 계약의 7개 API는 변경 없이 적용. 매니저·튜터 역할은 정적 Profile과 기존 질문 입력을 통해 지원.
3. 팀이 제안 사항 승인 전에는 v0.2를 구현하거나 외부 계약을 변경하지 않음.
4. Organization ID 및 목표 Repository 이름은 확정되었으나 각 Repository의 실제 생성·공개 범위·권한·분리 시점은 팀 승인 사항이다. 사용자 보고상 Organization을 구성하고 팀원에게 초대를 발송했다. 초대 수락, 정확한 사용자 계정과 역할 매핑, 권한, 보호 설정 및 실제 Repository 생성 여부는 미확인이다.
5. 합의 사항은 Issue 및 문서 변경 PR에 기록. 인간 리뷰와 승인 이후 인간만 Merge.
6. 본 ZIP에는 애플리케이션, 실행용 테스트, 배포 워크플로를 구현하지 않음.

## CLI 시작

- [AGENTS.md](AGENTS.md): Codex 진입점.
- [CLAUDE.md](CLAUDE.md): Claude Code 진입점.
- [Quick Start](agent/guides/quick-start.md): 압축 해제, GitHub 연결, 첫 프롬프트.
- [공통 워크플로](agent/guides/workflow.md) · [GitHub 운영](agent/guides/github.md) · [문서 관리](agent/guides/documentation.md) · [Profile 개발](agent/guides/profile-development.md) · [Repository 작업](agent/guides/repository-workflow.md) · [인수인계](agent/guides/handoff.md) · [하위 에이전트](agent/guides/subagents.md).
- 프로젝트 범위의 스킬은 .agents/skills/ 및 .claude/skills/에 제공. 세부 규칙은 공통 가이드에 단일 관리.

## 검증 및 제출

프로젝트 완료 시 서비스 URL, Repository 링크, API 및 ERD, 배포/환경 변수 안내, 팀원별 유의미한 커밋, DB 확인 증빙, PR 및 리뷰 기록, 테스트 결과를 제출 가능한 상태로 정리한다. 현 단계에서는 문서와 원본 명세의 확인만 완료한다. 실제 팀원 계정·초대 수락 및 역할·권한·배포 도메인·AI 모델·운영 예산 등 미결 항목은 [의사결정 목록](docs/08-decision-and-audit.md)에서 검토한다.

## References
- Codyssey, B7-1 「웹 기반 AI 챗봇 서비스 개발 프로젝트」.
- [AI 챗봇 공통 API 계약 v0.1.1](https://github.com/bs7703/B7-1/tree/main/chatbot-api-contracts-main/chatbot-api-contracts) (2026-12-23 열람).
- Codyssey B1-1~B6-3, 팀 참고 설계안 v0.1.1/v0.2 (동봉 참고자료).
- [사용자의 Profile 설계 방향 확정과 v1.4 개정 이력](agent/handoff/20261224-002810-profile-driven-architecture.md).
- [Organization 및 Repository 전략](docs/09-repository-strategy.md), [v1.5 개정 이력](agent/handoff/20261224-004655-organization-repository-architecture.md).
- [브랜드 정체성·확정 로고](docs/10-brand-identity.md), [Lumen Mentis Organization](https://github.com/lumen-mentis) (사용자 제공 주소 및 초대 발송 보고, 2026-12-24; 원격 상태 미검증).
# documentation
# documentation
