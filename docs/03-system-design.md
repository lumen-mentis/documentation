# Lumen — AI 챗봇 시스템 설계

## Abstract

Lumen Mentis(`lumen-mentis`)의 제품 Lumen과 첫 적용 사례인 Codyssey B7-1의 애플리케이션을 범용 챗봇(Basic), Codyssey 학습 보조(Baseline), 학습 관리 기능 확장(Extension) 순으로 설계한다. Python·FastAPI를 중심으로 인증, AI 연동, 대화 기록, 예외 처리, 로그를 통합하되 논리적 모듈 경계를 분리한다. **Configuration-driven + API-first + Modular Architecture**를 적용한다. 주제 독립 Core Library와 범용 UI Library를 각각 Backend Service 및 Frontend Application과 분리하며, 두 Application은 REST API Contract로 연동한다. 승인된 서비스 주제의 프롬프트·응답 정책·UI 공개 정보를 정적 Profile로 교체한다. Codyssey는 범용 챗봇 플랫폼의 첫 번째 적용 사례이다. 확정 Organization의 5개 목표 Repository(documentation/core/backend/frontend/ui)는 장기 구조이며 초기 1~2주에는 통합 릴리스와 최소 운영 구성을 유지한다. Baseline의 공개·내부 계약은 원본 v0.1.1을 변경하지 않는다. Extension(v0.2)은 팀 합의 후 구현할 별도의 제안이며, 두 버전의 API를 혼용하지 않는다. 본문은 구현 전 설계안이며 서비스 구현과 실행 검증은 별도 작업에 해당한다.

## 목차

- [1. 설계 기준 및 단계](#1-설계-기준-및-단계)
- [2. Basic — 범용 챗봇](#2-basic--범용-챗봇)
- [3. Baseline — Codyssey 학습 보조](#3-baseline--codyssey-학습-보조)
- [4. Extension — 학습 관리 확장](#4-extension--학습-관리-확장)
- [5. 운영·보안·품질 정책](#5-운영보안품질-정책)
- [6. 통합 및 이행 전략](#6-통합-및-이행-전략)
- [7. 선행 미션 설계 반영](#7-선행-미션-설계-반영)
- [8. 설계 검토 항목](#8-설계-검토-항목)
- [References](#references)

## 1. 설계 기준 및 단계

| 단계 | 목적 | 시스템 범위 | 계약 |
|---|---|---|---|
| Basic | 주제와 무관한 웹 챗봇 | 주제 독립 Backend(Auth, Chat, History, Health, 예외/로그), Core Library, Frontend/UI 경계 + general Profile | v0.1.1의 기능 구조 |
| Baseline | 미션 맥락의 매니저·튜터 응답 | 동일 Backend·Core·Frontend/UI + codyssey Profile의 정적 AI 정책, 공개 UI 정보·질문 예시 | **v0.1.1 고정**, 7 operations / 3 tables |
| Extension | 범용 대화 단위 분리·검색·운영 관리 | Backend의 응용 기능 확장: Conversation, Project, Tag, Admin 문맥 설정 + 교체 가능한 Profile(초기 codyssey) | **v0.2 제안**, 27 operations / 8 tables |

- Basic은 범용 설계의 설명 단계이며 독립 서비스를 하나 더 배포한다는 의미가 아니다. 개발·검증에서는 general Profile을 사용하고 Codyssey 배포에서는 동일 서비스 구현의 codyssey Profile을 선택한다. Core는 중립적인 AI 기능의 Library, Backend는 인증·DB·유스케이스와 API를 제공하는 Application이다. 이전 설계에서 공통 Core로 지칭하던 서비스 기능은 이 두 경계로 명시적으로 구분한다.
- Configuration-driven의 범위는 서비스 소개·응답 역할·정적 프롬프트·UI 안내 등이다. 외부 도메인 데이터 연동·업무 자동화·새로운 엔티티는 정적 설정만으로 제공되지 않으며 별도 계약·구현 승인이 필요하다. 시작 시 하나의 승인 Profile을 선택하는 설계로 제한하며 동적 플러그인, 사용자별 Profile 선택, hot reload를 개발 범위에 추가하지 않는다.
- 매니저와 튜터는 학습 보조 AI의 역할이다. 인증 사용자 권한(role)과는 다르다.
- 확장안의 admin은 운영 설정 변경을 위한 사용자 권한이며 매니저 챗봇과 무관하다.
- B7-1 필수 범위를 우선 충족한다. 사용자가 기록을 실제로 삭제·수정하거나 AI가 저장소를 조작하는 기능은 Baseline의 범위 밖이다.
- 선행 미션의 학습 개념은 적용하되 개별 미션의 기술 선택·테이블 수·보너스 조건을 B7-1 필수 조건으로 간주하지 않는다.

### 1.1 요구사항과 컴포넌트 추적

| B7-1 §4 ID | 요구 | 설계상 책임 | 검증의 핵심 |
|---|---|---|---|
| R01 | 웹 UI | Frontend, NGINX | 한 화면 질문·응답, 로딩·오류 상태 |
| R02 | 인증·접근 제어 | Auth router/service, Session repository | 가입·로그인·로그아웃, 보호 API 및 사용자 격리 |
| R03 | AI 처리 | Chat service, Context builder, AI adapter, 정적 Profile loader | 서버 측 호출, 동일 사용자 최근 최대 5쌍, 구성된 시스템 지시와 공식 AIContext의 분리 |
| R04 | 누적 저장·조회 | Chat repository, History service | 커밋 후 성공, 사용자별 질문·응답·시각·ID |
| R05 | 운영·유지보수 | Middleware, 오류 매퍼, 입력 검증 | timeout·오류, 구조화 로그, 빈 질문 차단 |
| R06 | 배포·접근성 | AWS EC2, Docker, NGINX | 외부 HTTPS URL, 실행·환경설정 문서 |
| R07 | 협업·형상관리 | GitHub workflow, 문서/테스트 | PR 기록, 팀원당 의미 있는 커밋 10개 이상 |

### 1.2 Organization Repository 목표 구조

Organization [`lumen-mentis`](https://github.com/lumen-mentis), 제품 Lumen, 첫 Major Release 코드명 Australopithecus(계획)는 확정된 명칭이다. 이 명칭은 API·패키지·문서 버전과 독립적으로 관리하며 제품 출시나 Repository 생성의 증거는 아니다. [브랜드 정체성](10-brand-identity.md) 참조.

```text
lumen-mentis/
├── documentation
├── core
├── backend
├── frontend
└── ui
```

| Repository | 산출물 | 주요 책임 | 직접 의존성 |
|---|---|---|---|
| documentation | 프로젝트 문서·설계·협업 기준 | 요구사항, 설계 근거, 승인 기록, 계약 원본 스냅샷 및 버전 참조 | 실행 코드 의존 없음 |
| core | Python Library | Chat Engine, AI Provider Adapter, Context/Prompt Builder, 범용 Profile 스키마·Loader, 공개 타입/예외 | 승인된 Python 및 AI 제공자 SDK 등 |
| backend | FastAPI REST API Service | 인증·인가, Application Service, API/DTO/오류 매핑, 소유권·저장소·ORM·마이그레이션, 실제 Profile/환경 설정과 Composition root | core의 고정 릴리스, 승인된 DB/웹 의존성 |
| ui | 재사용 UI Component Library | 주제 독립 Form, Message List, ChatBubble/ChatInput, Loading/Error 등 표현 구성 요소·Design Token·Theme | 승인된 UI 프레임워크 |
| frontend | Web Client Application | Page, Routing, 사용자·요청 상태, REST API Client, 승인된 공개 Profile metadata | ui 고정 릴리스, API 계약 버전 |

```mermaid
flowchart TD
    DOC["documentation — 설계·승인·버전 참조"]
    DOC -.->|"기획 / 설계"| FE["frontend — Web Application"]
    DOC -.->|"기획 / 설계"| BE["backend — REST API Service"]
    FE -->|"package dependency"| UI["ui — UI Library"]
    BE -->|"package dependency"| CORE["core — Python Library"]
    FE <-->|"HTTP / JSON · REST API Contract"| BE
    BE -. "승인 공개 metadata만 빌드/배포 시 전달" .-> FE
```

- 화살표는 호출/자료 흐름 또는 명시된 의존성을 표시한다. Package 의존성은 Application→Library 단방향이다. Core는 FastAPI/Router, 인증 Session, DB ORM, URL, Codyssey Profile 파일, AWS 환경에 의존하지 않는다. Backend가 실제 설정과 의존성 조립을 담당하며 Core에 필요한 입력만 전달한다.
- UI Library의 이벤트는 props/callback으로 전달하며 UI 자체가 REST API 호출, 인증 상태 결정, 특정 주제 문구를 담당하지 않는다. Frontend Application에서 API Client와 공개 정보를 입력으로 조립한다. REST API Client는 Core/UI Package 구현을 공유할 필요가 없다.
- Backend와 Frontend는 API-first 방식으로 직접 소스 코드 의존을 금지한다. 실제 브라우저 실행에서는 NGINX가 같은 출처의 `/api/*` 및 정적 Web 자원을 중계한다. 모바일·CLI 등 다른 Client는 장래 적용 가능성일 뿐이다. v0.1.1은 현재 브라우저 cookie 인증과 Origin 규칙을 보존하므로 다른 Client에 대한 인증 지원이나 새 API를 보장하지 않는다.
- 초기 1~2주 동안은 documentation과 임시 챗봇 통합 Repository(`chatbot-service`) 내 논리적 Package·Application 모듈로 개발한다. 팀이 준비된 경우 Frontend/Backend를 먼저 분리할 수 있으나, 물리적 추출은 §6의 승인 조건을 따르며 Baseline 제출 필수 조건이 아니다. 저장소 수는 배포 단위 수와 동일하지 않다.

## 2. Basic — 범용 챗봇

### 2.1 시스템 경계와 아키텍처

```mermaid
flowchart LR
    U["Browser / Web Client"] <-->|HTTPS| N["NGINX (same origin)"]
    subgraph FE["frontend (실행은 Browser)"]
        F["Page / State / API Client"]
        UI["ui Component Library"]
        F --> UI
    end
    N -->|"정적 Web 자원"| F
    N <-->|"/api/* JSON"| R["FastAPI Router"]
    subgraph BE["backend"]
        R --> A["Application Service"]
        A --> P["Auth / Ownership Policy"]
        A --> B["DB Repository"]
        CP["Versioned Profile Config Pack"] --> PL["Composition root"]
        R --> O["Request / Error / Event Logs"]
        A --> O
    end
    subgraph CO["core (내장 Library)"]
        L["Chat Engine / AI Adapter"]
        C["Context / Prompt Builder"]
        V["Generic Profile Loader"]
        L --> C
    end
    B <--> DB[("SQLite")]
    A --> L
    PL -->|"일반 검증 호출 / 불변 정책 반환"| V
    PL -->|"정책 주입"| L
    CP -.->|"빌드/배포 시 공개 항목 투영"| F
    L <-->|HTTPS| E["External AI API"]
```

| 경계 | 책임 | 금지할 결합 |
|---|---|---|
| Browser | 입력·화면 상태·인증 상태 확인, 승인된 공개 Profile 정보 표시 | AI 키, DB 연결, 서비스의 최종 인가 판단, 서버 프롬프트 전문·Profile 원본 |
| NGINX | TLS, 공개 Web 정적 자원, API reverse proxy | 비즈니스 로직, 공개 FastAPI 포트, 비공개 config/ 프롬프트 제공 |
| FastAPI | 인증·검증·유스케이스·저장 제어, 시작 시 Profile 검증·주입 | 제공자 종속 형식을 HTTP 응답에 직접 전달, 사용자 입력으로 Profile 로드 |
| SQLite | 데이터 무결성, 질의, 트랜잭션 | 비밀번호 원문·세션 토큰 원문 저장 |
| 외부 AI | 문맥에 따른 텍스트 생성 | DB·GitHub 권한, 브라우저 직접 호출 |

초기 Backend 실행 구조는 **Layered Modular Monolith**이다. 마이크로서비스의 독립 배포·통신·운영 비용을 피하면서 책임 분리를 달성하는 선택이다. HTTP/API를 Presentation으로, 유스케이스는 Application으로, 인증·소유권 등 서비스 업무 규칙은 Domain 정책으로 구분한다. DB Repository의 구체 구현은 Backend의 Infrastructure에 둔다. AI 모델·Provider 연동 및 문맥·프롬프트 조립은 독립 Core Library의 공통 기능이며 Backend의 인증·DB·도메인 로직을 역으로 참조하지 않는다. 서비스는 Repository 및 AI 인터페이스에 의존하며 구현 세부는 주입(Depends 또는 조립 계층)으로 연결한다 [5]. Core Loader는 전달받은 경로와 허용 목록으로 일반 스키마 검증만 수행한다. 실제 환경변수·설정 루트·활성 Profile·구체 Adapter 선택은 Backend Composition root에서 조립하며, 시작 시 검증된 불변 정책을 Core Engine/Adapter에 주입한다. Service·Domain·Repository는 특정 서비스명·역할 ID에 직접 의존하거나 Profile에 따라 분기하지 않는다. 위 다이어그램은 최종 논리적 모듈 경계이며 Library를 별도 API 프로세스로 배포한다는 뜻이 아니다. Profile→Frontend 점선은 빌드/배포 시 공개 정보 투영이며 브라우저의 서버 설정 조회 경로가 아니다.

| 모듈 | 책임 및 의존 |
|---|---|
| Auth | 사용자 등록, 자격 검증, 세션 생성·폐기, 현재 사용자 식별 → User/Session repository |
| Chat (Backend) | 인증, 질문 검증, 사용자 소유 최근 기록 조회, Core 호출, 저장 → Auth dependency, Core 공개 인터페이스, Chat repository (주제별 분기 없음) |
| History | 소유 이력 조회·커서 → Auth dependency, Chat repository |
| Health | 서비스 HTTP 응답 여부 확인 |
| Shared | 전역 설정, 예외, request ID, 로그, DB 세션 수명, 공통 응답 스키마 |
| Composition root (Backend) | 시작 시 활성 Profile·환경·Secret 결정, Core Loader를 호출하여 검증, AI Adapter 조립, 배포용 공개 정보 일치 검증 |
| Core Library | Context/Prompt Builder, 범용 Profile Loader, AI Engine/Adapter; 주입된 정적 시스템 정책 + 공식 AIContext를 제공자 전용 형식으로 조합·변환; 단일 호출·오류 정화 |
| UI Library / Frontend | UI는 표현 및 이벤트 전달; Frontend는 Page·Routing·상태·HTTP Client와 공개 정보 조립 |

**초기 임시 통합 Repository의 디렉터리 구조 제안** (향후 구현 단계에서 승인, 아직 코드 없음)

```text
chatbot-service/
├── backend/
│   ├── app/
│   │   ├── routers/         # HTTP, Depends, DTO
│   │   ├── services/        # Auth/Chat/History 유스케이스
│   │   ├── domain/          # 서비스 정책·타입·예외·port
│   │   ├── repositories/    # DB adapter
│   │   ├── models/          # ORM 매핑
│   │   ├── schemas/         # 공개/내부 DTO
│   │   └── bootstrap/       # 조립 계층, 환경변수, 로그, 미들웨어
│   └── contracts/           # 승인된 API 버전/스키마 원본 (구현 단계)
├── frontend/                # Page, Routing, State, REST API Client
├── packages/
│   ├── core/
│   │   └── src/chatbot_core/ # Engine, Adapter, Context/Prompt, Generic Loader
│   └── ui/
│       └── src/             # Component, Theme, Token (API 호출 없음)
├── config/                  # Backend 소유의 서버 전용 설정 (Web root 밖)
│   ├── application.yaml    # 승인 Profile ID, 공통 앱 설정
│   └── profiles/
│       ├── general/
│       │   ├── profile.yaml
│       │   └── system-prompt.md
│       └── codyssey/
│           ├── profile.yaml
│           ├── system-prompt.md
│           ├── manager-prompt.md
│           └── tutor-prompt.md
├── tests/                   # 단위, 통합, 계약, E2E
└── docker/                  # 배포 설정
```

`documentation`은 별도 Repository로 관리하고 통합 작업과 문서를 승인 릴리스에 연결한다. 초기에는 위의 논리적 경계를 사용하고, 최종 구조로 전환할 때 `packages/`의 각 Library를 독립 Repository로 추출하며 `backend/`와 서버 소유의 `config/`, `frontend/`를 각각 `backend`, `frontend`로 이동한다. 배포 설정 소유·공통 릴리스 조정자는 별도 승인한다. 각 Repository에 진입 가이드와 필요한 tests를 유지한다. Repository 이름은 GitHub 원격 저장소의 식별자에 한정한다. 예시 `src/chatbot_core/`는 Python import 경로 제안이며, 실제 Python 배포 패키지명·import 경로 및 UI 패키지명은 구현 시 별도로 승인한다. 대표 제품 버전 또는 tag도 Repository 이름이나 API Contract 버전으로부터 도출하지 않는다.

- SQLAlchemy 2.x ORM(제안) 적용 시 DB session은 요청 또는 짧은 유스케이스 단위로 관리하고 AI 응답 대기 중 쓰기 트랜잭션을 유지하지 않는다.
- 공개 DTO와 ORM 레코드는 별도 타입으로 유지한다. Entity 객체 직접 직렬화를 금지한다.
- DB/AI 포트를 Fake로 주입할 수 있게 설계하여 비용 없는 자동 테스트가 가능하게 한다.
- 프론트 선택은 팀 승인 사항이다. B1-2 경험을 활용한 React + Vite SPA를 우선 제안하되 HTML/CSS/JS 또는 SSR을 팀 역량에 따라 선택 가능하다. 어떠한 선택도 v0.1.1 JSON API의 변경을 강제하지 않는다. 프로필의 화면 명칭·설명·역할 안내·예시 질문은 빌드/배포 시 승인한 공개 정적 자원으로만 제공하며, 서버 Profile 원본을 정적 파일 서버의 루트에 복사하지 않는다.

### 2.2 API·화면 연결

[가독성 개선 Contract](02-api-contract.md)를 HTTP 연동의 진입 문서로 사용하고 Baseline 규격 충돌 시 [원본 계약](api-contracts/original/README.md)을 기준으로 판정한다. 구현 이후 승인된 현재 API 명세의 단일 변경 기준은 Backend 소유의 버전 관리 명세이다(통합 단계 `backend/contracts/`, 물리 분리 후 `backend`의 계약 경로 제안). 원본 v0.1.1 스냅샷은 documentation에서 보존하며 새 구현 명세가 이 원본 계약을 임의로 변경하지 않는다. Frontend의 mock/client/test는 같은 승인 계약 버전·commit을 참조하고 동기화한다. 계약 변경은 팀의 합의 PR, 기존/신규 영향·호환성 검토, 동일 릴리스 테스트 후 승인한다. API URL에 새 버전 경로 또는 API 필드를 추가하는 의미가 아니다.

| API | method/path | 인증 | 성공 | 프론트 사용 |
|---|---|---|---|---|
| API-01 | POST /api/auth/register | 없음 | 201 | 가입 화면 |
| API-02 | POST /api/auth/login | 없음 | 200 | 로그인, Set-Cookie |
| API-03 | POST /api/auth/logout | 필요 | 200 | 로그아웃 |
| API-04 | GET /api/auth/me | 필요 | 200 | 새로고침 시 세션 확인 |
| API-05 | POST /api/chat | 필요 | 200 | 질문·응답 화면 |
| API-06 | GET /api/me/chats | 필요 | 200 | 대화 이력·더 보기 |
| API-07 | GET /api/health | 없음 | 200 | 운영 확인 |

프론트 페이지 URL의 제안: `/`(서비스 소개 또는 /chat 진입), `/register`, `/login`, `/chat`, `/history`(또는 /chat에 이력 통합). SPA를 선택하면 NGINX는 페이지 이동에 index fallback, /api는 proxy만 적용한다. 인증 여부에 따른 UI는 편의 기능이며 서버 보호를 대체할 수 없다. 단일 출처이며 cross-origin 호출을 기본으로 허용하지 않는다.

#### 화면과 상태

| 화면 | 필수 컴포넌트 | 상태 및 동작 |
|---|---|---|
| 가입·로그인 | Form, Field error, Submit button | 필드 검증, 제출 중 중복 방지, 409/401 안내 |
| 챗봇 | Header, Composer, Message list, Request status | 초기 이력·질문 대기·전송 중·성공·오류; 완료 시 커밋된 답변만 표시 |
| 이력 | History list, Load-more, Empty state | 빈 목록, API 오류, 페이지 추가; ID 중복 없이 병합 |
| 공통 | Auth guard, Error banner, Loading indicator | me 확인 중 보호 기능 비노출, 401이면 인증 상태 초기화 및 로그인 유도 |

- 질문 입력 필드와 전송 버튼은 전송 중 비활성화하고 새 요청을 자동 재송신하지 않는다. 브라우저 새로고침은 GET 조회만 수행한다(PRG의 중복 요청 방지 목적을 SPA 방식으로 반영).
- 사용자가 감지할 수 있는 로딩 상태를 표시하며 오류 시 입력을 유지한다. 요청 ID는 오류 지원을 위해 복사 가능하게 한다.
- 답변은 신뢰할 수 없는 일반 텍스트로 처리한다. Markdown 렌더러를 쓰는 경우 HTML을 비활성화하거나 엄격하게 정화한다. 키보드 조작과 모바일 화면을 지원한다.

### 2.3 데이터 설계 — Basic/Baseline 공통 3개 테이블

```mermaid
erDiagram
    USERS ||--o{ SESSIONS : authenticates
    USERS ||--o{ CHATS : owns
    USERS {
        integer id PK
        string username UK
        string password_hash
        string created_at
    }
    SESSIONS {
        string token_hash PK
        integer user_id FK
        string created_at
        string expires_at
    }
    CHATS {
        integer id PK
        integer user_id FK
        string question
        string answer
        string created_at
        string request_id UK
    }
```

| 테이블.필드 | SQLite 타입 | 제약 및 의미 |
|---|---|---|
| users.id | INTEGER | PK, AUTOINCREMENT 제안, 양의 정수 |
| users.username | TEXT | NOT NULL, UNIQUE COLLATE BINARY, 영문·숫자·밑줄 3~30자 |
| users.password_hash | TEXT | NOT NULL, 원문 비밀번호 금지 |
| users.created_at | TEXT | NOT NULL, UTC ISO 8601 Z |
| sessions.token_hash | TEXT | PK NOT NULL, 고엔트로피 원문 토큰의 해시 |
| sessions.user_id | INTEGER | FK users.id NOT NULL, 삭제 RESTRICT |
| sessions.created_at / expires_at | TEXT | NOT NULL, 만료 24h |
| chats.id | INTEGER | PK AUTOINCREMENT 제안 |
| chats.user_id | INTEGER | FK users.id NOT NULL, 삭제 RESTRICT |
| chats.question | TEXT | NOT NULL, trim 후 1~2000자 CHECK |
| chats.answer | TEXT | NOT NULL, 비공백 답변 검증(제안; 원본 Schema는 minLength=1) |
| chats.created_at | TEXT | NOT NULL, UTC ISO 8601 Z |
| chats.request_id | TEXT | NOT NULL, UNIQUE 제안, 서버 UUID |

SQLite 연결별 `PRAGMA foreign_keys=ON`이 필수이며 테스트에서 FK 위반이 실제 거부되는지 확인한다 [6]. 모든 NOT NULL 및 CHECK를 ORM 검증으로만 대신하지 않는다. UTC의 동일 형식 및 UUID는 앱에서도 검증한다. 사용자 삭제 API는 계약에 없으므로 삭제 전파하지 않는다.

| 인덱스 | 목적 |
|---|---|
| users(username), UNIQUE | 사용자 검색, 동시 중복 가입 방지 |
| sessions(token_hash), PK | 현재 세션 조회 |
| sessions(user_id), sessions(expires_at) | 향후 세션 폐기·만료 데이터 정리 |
| chats(user_id,id) | 최근 N쌍 및 페이지 조회 |
| chats(request_id), UNIQUE | 로그와 성공 기록 연결, 같은 요청 중복 저장 방지 |

- Session은 인증 단위이며 AI 대화방 단위가 아니다. 같은 배포의 같은 User가 여러 기기에서 로그인해도 사용자 전체 이력을 공유한다.
- Profile은 배포 단위 설정이며 DB 레코드 속성이 아니다. 다른 주제의 별도 운영 서비스는 별도 배포·DB/영속 볼륨·세션 범위를 사용하는 것을 우선한다. 기존 DB에 다른 Profile을 적용하여 타 주제 문맥으로 재사용하지 않도록 배포 전 확인하고, 기존 기록을 전환할 필요가 있다면 사람 승인과 데이터 영향 검토를 거친 명시적 이전 계획을 별도 합의한다. 같은 Profile의 프롬프트 개정은 기존 대화 기록을 변경하지 않는다. Profile 테이블/컬럼이나 사용자별 설정을 추가하지 않는다.
- History 쿼리는 인증 사용자 ID와 `before_id` 미만, ID 내림차순, limit+1을 결합한다. 추가 행이 있으면 마지막 반환 ID를 커서로 설정한다. 최근 문맥은 최신 N개를 선정한 후 뒤집어 시간 오름차순으로 반환한다.
- `request_id`는 요청 추적 값이다. 네트워크 재전송을 안전하게 보장하는 멱등키는 아니다.
- DB 파일은 컨테이너 쓰기 레이어 대신 영속 저장소에 둔다. WAL 도입 여부와 busy_timeout은 동시 쓰기 테스트를 통해 결정하며 백업 시 WAL까지 고려한다.

### 2.4 서비스와 저장소 연결

원본 B↔C 연동 계약의 9개 함수와 반환 레코드 형태 유지.

| 서비스 | Repository 호출 | 처리 |
|---|---|---|
| register | create_user | 데이터 검증, 해싱, UNIQUE 위반을 409로 매핑 |
| login | get_user_by_username, create_session | 비밀번호 검증, 랜덤 토큰 생성, 해시·만료 저장, 쿠키 발급 |
| logout | get_session_by_hash, delete_session | 유효한 세션 삭제 커밋 후 쿠키 만료 |
| me / 인증 의존성 | get_session_by_hash, get_user_by_id | 세션 만료·사용자 확인 |
| chat | get_recent_chats, save_chat | 최근 성공 기록 읽기 → AI 호출 → 질문·응답 저장 |
| history | get_user_chats | 사용자 필터·limit+1 조회 |

정확한 인자·반환 타입: [원본 Repository](api-contracts/original/internal/repository.md). 실패 시 None/빈 목록으로 덮어쓰지 않고 DB 예외를 서비스에 전달한다. DTO에서 id를 user_id 또는 chat_id로 변환하고 해시, token, 내부 request_id를 공개 응답 객체에 포함하지 않는다(X-Request-ID는 헤더로 전달).

### 2.5 핵심 요청 흐름과 오류

```mermaid
sequenceDiagram
    participant F as Browser
    participant A as API / Auth
    participant S as Chat Service
    participant D as DB Repository
    participant L as Backend AI 계약 Adapter + Core Engine
    participant E as External AI API
    Note over L: 기동 시 검증된 Profile 정책 주입
    F->>A: POST /api/chat {question}, Cookie, Origin
    A->>A: 요청 ID 발급, 출처·인증·입력 확인
    A->>S: authenticated user_id, question
    S->>D: get_recent_chats(user_id,5)
    D-->>S: 같은 사용자 최근 Q/A 시간순
    S->>S: build_context(history, question)
    S->>L: generate_ai_response(messages, request_id, user_id)
    L->>L: 정적 시스템 지시 + 제공자 형식 변환
    L->>E: AI 호출 1회 (역할 판단 포함)
    E-->>L: 답변 또는 제공자 오류
    alt AI 성공
        L-->>S: 비공백 답변 문자열
        S->>D: save_chat(user_id, question, answer, request_id)
        alt DB 커밋 성공
            D-->>S: ChatRecord
            S-->>F: 200 + 응답 스키마
        else DB 오류
            D-->>S: DB_ERROR
            S-->>F: 500 + 오류 JSON
        end
    else AI 실패
        L-->>S: 표준 AI 예외
        S-->>F: 502/503/504 + 오류 JSON
    end
```

| 경계 | 결정/실패 |
|---|---|
| 입력 | question trim 후 1~2000자, 공백·타입 오류 422. 외부 요청 JSON에 user_id와 토큰을 받지 않음 |
| 인증 | 미인증/만료 401, POST 출처 위반 403, 서버 세션에서 결정한 ID만 사용 |
| AI | 서버 timeout, provider 오류/형식 오류 502, 사용량 제한 503, 지연 504 |
| DB | 읽기 실패 또는 저장 커밋 실패 500 DB_ERROR. AI 실패 시 성공 레코드 미생성 |
| 기타 | 예기치 않은 예외 500 INTERNAL_ERROR, 원본 스택·provider 메시지 비공개 |

- v0.1.1의 AIMessage 역할은 user/assistant만 허용하고 배열 길이는 1~11이다. 각 성공 Q/A의 교대 순서 및 마지막 user 메시지를 서비스에서 검증한다. 모델용 system 지시는 공식 내부 AI 메시지 배열에 추가하는 대신 시작 시 주입된 Profile의 정적 정책을 이용하여 D의 Adapter 내부에서 별도 구성한다. 같은 Chat Service, build_context 및 generate_ai_response 인터페이스를 사용하므로 주제 선택은 UI 요청 JSON과 내부 AIContext 계약을 변경하지 않는다. Backend의 내부 AI 계약 Adapter가 기존 함수 서명(generate_ai_response의 request_id, user_id 포함)과 필수 로그를 보존하며 Core에는 중립적 메시지·정적 정책·필요한 추적 정보만 전달한다. Core는 계정/세션 식별·권한 판단·DB 조회를 하지 않으며 Backend 경계에서 Core 오류를 계약 오류로 매핑한다.
- AI 호출 중 쓰기 트랜잭션 없음. 사용자별 동시 요청의 명세는 v0.1.1에 고정되지 않았다. 초기 UI에서 중복 방지, 서버에서는 사용자별 직렬화(단일 프로세스 가정, 잠금 대기 상한) 제안. 계약에 없는 409 CHAT_IN_PROGRESS 코드를 추가하지 않으며 상한·정확한 오류 매핑은 승인 필요.
- 호출 이후 서버 연결이 끊기면 응답 수신 여부와 커밋 여부가 다를 수 있다. 클라이언트는 이력을 다시 조회하여 확인하며 자동 POST 재시도하지 않는다.
- /api/health는 HTTP 응답 가능 여부(liveness 성격)만 보장한다. 실제 DB·AI 연동 확인은 별도 운영 smoke 시험으로 수행한다.

## 3. Baseline — Codyssey 학습 보조

Basic의 공통 Backend·Core 및 Frontend/UI 모듈을 그대로 사용하고 승인된 codyssey 정적 Profile과 해당 공개 화면 정보를 적용한다. Codyssey 미션의 지식·응답 역할은 Core의 하드코딩된 비즈니스 로직이 아니다. 같은 구현을 다른 주제에 재사용할 수 있다는 설계 목표이며, 별도의 도메인 데이터 소스나 도구를 생성한다는 뜻은 아니다.

| 항목 | Basic | Baseline |
|---|---|---|
| 서비스 소개 / Profile | 일반 챗봇 (general) | Codyssey 미션 학습 보조 (codyssey) |
| 응답 역할 | 범용 질문 | 질문 내용에 따라 매니저(계획·진행 판단 보조), 튜터(개념·힌트·검증) |
| 화면 | 질문·응답·이력 | 동일 컴포넌트 + 공개 역할 설명 및 예시 질문 |
| AI 호출 | 동일 Adapter + general 시스템 지시 | 동일 Adapter + codyssey 정적 시스템·역할 지시와 품질 기준 |
| DB/API | 3 테이블/7 operations | 그대로 유지 |

### 3.1 주제별 처리 전략

- 역할 선택 UI를 채택할 경우 승인된 공개 예시 또는 질문 텍스트에 역할 의도를 포함시키는 접두 표현으로 반영한다. 별도의 role·profile 요청 필드, 엔드포인트, DB 컬럼, 인증 권한 분기는 만들지 않는다.
- 역할 선택은 codyssey 시스템 정책에 정의된 기준을 한 번의 AI 응답 생성 호출 안에서 적용한다. 역할 지시 전체를 고정 순서로 Adapter에서 조합하고 현재 질문·문맥에 따라 모델이 매니저/튜터 역할을 선택하도록 지시한다. 추가 분류기 호출, 모델의 권한 획득, 주제별 Service 분기를 도입하지 않는다. 역할 의도와 실제 AI 답변의 일치 여부는 평가 사례로 검토한다.
- 매니저: 요구사항을 사용자가 제공하면 완료 기준·우선순위·작업 단계·확인 항목으로 분해한다. 실제 프로젝트 진행 상태와 모델이 추론한 상태를 구별한다. GitHub·서비스 배포를 자동 수행하지 않는다.
- 튜터: 사용자의 선수지식 확인, 핵심 개념의 짧은 설명, 단계별 힌트, 스스로 검증 가능한 질문을 구성한다. 해결책을 제공할 때 가정과 검증 방법을 명시한다.
- 미션지 원문이나 현재 저장소를 자동 조회한다는 보장을 하지 않는다. 현재 질문과 최근 5개 성공 Q/A 및 서버에 승인된 정적 system prompt가 입력 범위이다. 최신·정확한 외부 정보가 없으면 요구사항 원문을 요청하도록 유도한다.
- 화면에서 AI 답변이 교육 목적의 제안이며 사실 검증이 필요할 수 있음을 알린다. 질문·응답 전문은 대화 기록 표시용 DB에 저장하지만 운영 로그에 남기지 않는다.

### 3.2 정적 Profile 구성 및 프롬프트 경계

Profile은 시작 시 구성되어 요청 처리 중에는 불변인 서비스 설정이다. 아래 경로·필드·값은 **향후 구현용 제안 명세**이며 실제 설정 파일·프롬프트·개발 코드의 생성은 이번 문서 범위가 아니다. 전역 설정은 `config/application.yaml`, 주제 파일은 `config/profiles/<profile_id>/profile.yaml` 및 해당 디렉터리의 프롬프트 파일로 분리한다. 설정은 Backend 소유이고 Core Library에는 범용 검증 로직만 둔다. 물리 분리 시 config는 Backend와 함께 이동한다.

**공통 애플리케이션 설정 예시 — config/application.yaml**

```yaml
profiles:
  root: profiles
  allowed: [general, codyssey]
```

기동 환경에서 `CHATBOT_PROFILE=general` 또는 `CHATBOT_PROFILE=codyssey` 중 하나를 명시한다. 환경값을 파일 경로로 직접 사용하지 않고 등록된 ID를 허용 목록과 대조한 뒤 신뢰된 설정 루트에서 선택한다. 기존 허용 목록에 없는 새 주제는 코드 분기 대신 Profile 구성·허용 목록·공개 UI 자원·테스트 추가 및 배포 승인으로 확장하는 것을 목표로 한다.

**general 예시 — config/profiles/general/profile.yaml**

```yaml
version: "1"
name: General Assistant
description: 일반 질문 및 학습 보조
prompts:
  system: system-prompt.md
roles: []
context:
  default_window: 5
```

**codyssey 예시 — config/profiles/codyssey/profile.yaml**

```yaml
version: "1"
name: Codyssey Learning Assistant
description: Codyssey 미션 수행 및 학습 지원 서비스
prompts:
  system: system-prompt.md
  manager: manager-prompt.md
  tutor: tutor-prompt.md
roles:
  - manager
  - tutor
context:
  default_window: 5
```

| 설정 필드 | 소유/검증 | 공개 여부 |
|---|---|---|
| version | 비어 있지 않은 개정 문자열; Profile 식별자 및 릴리스와 함께 변경 추적 | 공개 필수 아님 |
| name, description | 비어 있지 않은 제한된 길이의 표시 문자열; HTML/외부 실행 콘텐츠 금지 | 승인된 공개 UI 자원으로만 투영 가능 |
| prompts.system | 해당 Profile 디렉터리의 읽기 가능한 비공백 UTF-8 텍스트 파일; 필수 | 서버 전용 |
| prompts.<role_id> | roles에 명시된 ID별 동일 규칙의 프롬프트 파일; 역할과 파일 매핑 일치, 누락·중복 금지 | 서버 전용 |
| roles | 고유한 역할 ID 목록; general은 빈 목록, codyssey는 manager/tutor 순서 | 승인된 역할 목록·표시 문구만 투영 가능 |
| context.default_window | 정수 5(이번 단계의 초기/기본 정책); 3.2의 계약 우선순위 준수 | 서버 내부 정책; 공개 필수 아님 |

**로딩·적용·격리 규칙**

1. Backend Composition root가 전역 설정과 활성 Profile을 결정하고, Core의 범용 Profile Loader에 신뢰된 경로·허용 ID·선택값을 전달하여 읽기 및 스키마 검증을 위임한다. Backend는 계약별 제약을 확인한다. YAML은 안전한 파싱 방식(임의 객체 생성·사용자 태그 해석 금지)을 사용하며 중복 키·정의되지 않은 필드·잘못된 타입/범위 및 미승인 ID를 거부한다. CI에서는 허용 목록 전체 Profile을 검증한다.
2. 프롬프트는 정적 파일 참조만 허용한다. 절대 경로, 상위 경로 이동 및 심볼릭 링크로 인한 Profile 루트 이탈을 막고 정규화한 최종 파일 경로가 선택한 Profile 디렉터리 내에 있음을 확인한다. 파일 누락·빈 내용·읽기 실패·크기 정책 위반은 구성 오류이다.
3. 검증 완료 후 읽기 전용 정책 스냅샷을 Adapter에 주입한다. 누락된 환경값·잘못된 Profile·구성 오류는 시작 실패 처리하며 조용한 general 폴백이나 부분 서비스 개방을 금지한다. HTTP 요청 수락 전에 검증하며 별도의 readiness API는 추가하지 않는다.
4. Adapter는 system 및 roles 순서의 정적 지시를 제공자 전용 시스템 지시로 조합한다. 현재 질문과 Q/A 이력은 원본 내부 AIContext 형식 그대로 유지한다. Profile 지시를 API 응답·공개 AIContext·대화 DB에 별도 필드로 저장하지 않는다. 사용자 질문을 파일 경로나 정책 코드로 해석하지 않고, 외부 명령 실행·도구 호출·동적 플러그인을 허용하지 않는다.
5. Frontend는 빌드/배포 시 Backend 소유 Profile의 공개 허용 항목(name·description·역할 표시 정보와 별도 승인된 예시 질문)만 투영한 정적 Web 자원을 사용한다. UI Library에 서비스 주제 정보나 API Client를 넣지 않으며, Frontend가 공개 자원을 Component 입력으로 주입한다. 백엔드와 동일 Profile ID·개정의 짝인지 릴리스 검수에서 확인한다. 전체 profile.yaml, 프롬프트, 비밀값은 공개하지 않고 새 API를 만들지 않는다.
6. Profile의 프롬프트 개정 및 전환은 검증된 변경을 배포·재시작하여 적용한다. 사용자별 선택·hot reload·런타임 편집 불가. Profile과 개정/릴리스 식별자는 운영 추적용이며 공개 API·DB의 추가 필드가 아니다. 다른 주제의 히스토리는 별도 DB/배포로 격리하는 원칙을 따른다.

`context.default_window`는 계약을 재정의하는 설정이 아니다. Basic/Baseline은 값 5를 계약 준수 확인에 사용하며 최근 성공 Q/A 최대 5쌍을 시간순으로 구성한다. 더 작은/큰 값으로 변경하여 계약을 변경하지 않는다. Extension은 승인된 운영자 설정 `system_settings.context_window_size`를 각 요청 시작 시 조회하여 적용하며 Profile 기본값보다 우선한다. 초기값은 기존 제안대로 5이고 DB 설정 누락 시 Profile 값으로 조용히 대체하지 않는다.

#### 프롬프트와 제공자 정책

| 설정/정책 | 제안 |
|---|---|
| 시스템 지시 | 선택 Profile의 정적 역할 정의, 답변 형식, 불확실성 표시, 비밀정보 요구 회피. 변경 이력은 Profile 개정 및 릴리스 식별자로 기록; 운영 로그에 지시 전문 미포함 |
| 문맥 범위 | v0.1.1 최근 성공 Q/A 최대 5쌍 + 현재 질문, 시간순 |
| 모델·온도·응답 토큰 | D가 후보 모델과 평가 세트로 결정. 서버 설정으로 관리 |
| 토큰 예산 | 실제 모델의 입력 최대량, system prompt 및 응답 여유를 포함; 계약상 문맥과 충돌 시 조용히 변경하지 않고 오류 정책/모델 선택 합의 |
| 오류·취소 | 시간 제한 명시, 무제한 재시도 금지, provider 정보 정화 |
| 결과 검증 | 비공백 문자열, 정책과 입력의 일관성. 교육적 정확성 최종 판정은 사람이 담당 |

### 3.3 단계별 통합 목표

A는 주제 독립 UI Component/Frontend와 승인된 공개 Profile 표시 자원(역할 예시 질문 등)을 구성. B는 DB·Repository 계약·시스템 및 Library 경계·Profile 명세·설계를 책임. C는 Backend Router/Service/인증 및 데이터 경계·고정 API 명세를 구현. D는 정적 프롬프트·범용 Profile Loader/AI Adapter(Core)와 Backend Composition root·로그·통합 배포 담당. 기존 계약 담당 역할을 유지하며 B의 설계 주도와 C/D의 구현 책임을 구분한다.

## 4. Extension — 학습 관리 확장

**팀 검토 대상인 v0.2 제안**. 현재 확인한 GitHub 원본은 v0.1.1이며 v0.2 정식 계약 승인 상태가 아니다. 기존 제안 문서 [2]의 27 operations / 8 tables에 맞춰 설계한다. Conversation, Project, Tag 및 운영 설정은 Codyssey뿐 아니라 다른 승인 Profile에서 재사용 가능한 Backend 일반 업무 기능이며 Profile 로딩·UI 공개 정보·정적 시스템 지시 적용 방식을 유지한다. Core Library는 DB 모델·서비스 분류·관리 권한을 알 필요가 없고, Backend가 검증한 문맥 범위·이력과 정책을 중립적인 인터페이스로 전달한다. Extension 화면·라우팅 및 API Client는 Frontend에 두고 범용 표현 구성 요소만 UI Library에서 확장한다. Profile 전환 기능은 v0.2의 Admin 설정 대상이 아니다.

### 4.1 기능과 서비스 추가

```mermaid
flowchart LR
    A["Auth Service"] --> UR["User / Session Repository"]
    P["Project Service"] --> PR["Project Repository"]
    C["Conversation Service"] --> CR["Conversation Repository"]
    T["Tag Service"] --> TR["Tag / Link Repository"]
    H["Chat / History Service"] --> CR
    H --> HR["Chat Repository"]
    H --> S["Settings Repository (Backend)"]
    H -->|"검증된 이력·N"| CT["Context Builder (Core)"]
    CT --> AI["AI Adapter (Core)"]
    PL["Validated Startup Profile"] --> AI
    AD["Admin Service"] --> S
```

- Project는 사용자 개인의 작업·학습 주제 등 대화 그룹, Conversation은 개별 문맥 단위, Tag는 여러 Conversation을 교차 분류하는 라벨이다. 이 엔티티는 Codyssey 미션 식별자에 종속되지 않으며 미션 자료 조회나 외부 업무 상태 자동 동기화는 포함하지 않는다.
- Project는 선택 소속, 한 대화방은 최대 한 Project에 소속, Tag는 여러 개 연결 가능. 팀원 간 공유·중첩 그룹은 범위 밖이다.
- 운영자 설정 `context_window_size`는 전역 값이며 기본 5, 제안 범위 1~50. 승인된 DB 값이 Profile의 기본값보다 우선하고 설정 레코드 누락 시 오류 처리한다. 모델 입력 한도를 초과할 때 오래된 쌍부터 줄이는 정책을 별도로 승인한다. AIContext의 최대 메시지 수는 2N+1(최대 N=50일 경우 101)이다. 시스템 프롬프트를 포함한 총 토큰 예산을 관리한다. 현재 질문 자체가 허용 모델 예산을 넘는 경우 422 VALIDATION_ERROR 매핑 제안.

### 4.2 API 변경 및 화면 연결 (27 operations)

모든 경로는 /api prefix이다. Auth register/login은 공개, Health 공개, 나머지 일반 기능은 인증 필수, Admin은 관리자 권한 필수.

| 모듈 | method / path | 성공 |
|---|---|---|
| Auth (4) | POST /auth/register; POST /auth/login; POST /auth/logout; GET /auth/me | 201; 200; 200; 200 |
| Project (5) | POST /projects; GET /projects; GET /projects/{project_id}; PATCH /projects/{project_id}; DELETE /projects/{project_id} | 201; 200; 200; 200; 200 |
| Conversation (5) | POST /conversations; GET /conversations; GET /conversations/{conversation_id}; PATCH /conversations/{conversation_id}; DELETE /conversations/{conversation_id} | 201; 200; 200; 200; 200 |
| Tag (5) | POST /tags; GET /tags; GET /tags/{tag_id}; PATCH /tags/{tag_id}; DELETE /tags/{tag_id} | 201; 200; 200; 200; 200 |
| Chat (3) | POST /conversations/{conversation_id}/chats; GET /conversations/{conversation_id}/chats; GET /me/chats | 200; 200; 200 |
| Tagging (2) | PUT /conversations/{conversation_id}/tags/{tag_id}; DELETE /conversations/{conversation_id}/tags/{tag_id} | 200; 200 |
| Admin (2) | GET /admin/settings; PATCH /admin/settings | 200; 200 |
| Ops (1) | GET /health | 200 |

POST /api/chat은 POST /api/conversations/{conversation_id}/chats로 대체하며, 전체 이력 응답에는 conversation_id를 포함하도록 변경 제안한다. Profile 선택을 위한 공개·관리 API, 요청 응답 필드는 추가하지 않는다. 로그인과 me의 사용자 공개 정보에는 role이 추가된다. 공개 가입에서는 role을 받지 않는다. 요청·응답 스키마의 정식 v0.2 개정과 프론트·백엔드 변경을 동일 변경 계획으로 합의할 것.

| 대표 요청 | 입력 규칙(기존 제안) |
|---|---|
| create project | name 1~100자, description 선택/null, 최대 2000자 |
| patch project | name/description 중 1개 이상, 생략은 유지, description null은 제거 |
| create conversation | title 1~200자, project_id 선택/null |
| patch conversation | title/project_id 중 1개 이상, null은 소속 해제 |
| create/patch tag | name 1~50자, 한 사용자 내 대소문자 구분 유일 |
| chats | question trim 후 1~2000자 |
| settings patch | context_window_size 정수 1~50 |
| list | ID 내림차순, limit 기본 20(1~100), before_id 양의 정수, 더 있으면 next_cursor |

프론트 제안: /conversations 목록·필터, /conversations/{id} 채팅·이력, /projects/{id}, /tags, /history, 관리자 /admin/settings. 삭제는 확인 UI 및 범위를 명확히 보여줌(대화방과 기록 삭제 vs 프로젝트만 제거). 화면과 API 경로는 별개이다.

### 4.3 ERD 및 물리 데이터 설계

```mermaid
erDiagram
    USERS ||--o{ SESSIONS : has
    USERS ||--o{ PROJECTS : owns
    USERS ||--o{ CONVERSATIONS : owns
    USERS ||--o{ TAGS : owns
    PROJECTS o|--o{ CONVERSATIONS : groups
    CONVERSATIONS ||--o{ CHATS : contains
    CONVERSATIONS ||--o{ CONVERSATION_TAGS : has
    TAGS ||--o{ CONVERSATION_TAGS : classifies
    USERS o|--o{ SYSTEM_SETTINGS : updates
```

모든 PK를 양의 정수 INTEGER AUTOINCREMENT로 제안하되 sessions.token_hash, conversation_tags 및 settings.id는 아래의 별도 PK 규칙을 따른다. 모든 시각은 TEXT UTC ISO 8601 Z. 변경된 필드를 중심으로 나타냄.

| 테이블(8개) | 필드 / 제약 |
|---|---|
| users | 기존 + role TEXT NOT NULL DEFAULT 'user' CHECK(user 또는 admin) |
| sessions | 기존 token_hash PK; user_id FK; created_at, expires_at |
| projects | id PK, user_id FK, name TEXT NOT NULL 1~100, description TEXT nullable ≤2000, created_at, updated_at; UNIQUE(user_id,id) |
| conversations | id PK, user_id FK, project_id nullable, title TEXT NOT NULL 1~200, created_at, updated_at; UNIQUE(user_id,id); FK(user_id,project_id) → projects(user_id,id) |
| chats | id PK, conversation_id FK NOT NULL, question TEXT NOT NULL 1~2000, answer TEXT NOT NULL, created_at, request_id UNIQUE NOT NULL; 직접 user_id 제거 |
| tags | id PK, user_id FK, name TEXT 1~50 COLLATE BINARY NOT NULL, created_at, updated_at; UNIQUE(user_id,id), UNIQUE(user_id,name) |
| conversation_tags | 복합 PK(conversation_id,tag_id); user_id NOT NULL FK users.id ON DELETE RESTRICT; created_at; 복합 FK(user_id,conversation_id), FK(user_id,tag_id) |
| system_settings | id PK CHECK(id=1), context_window_size INTEGER DEFAULT 5 CHECK(정수 1~50), updated_by nullable FK users.id, updated_at NOT NULL |

- Project·Conversation·Tag 및 연결의 사용자 일관성은 서비스의 소유권 검증과 복합 FK로 이중 보장한다. Chat 소유 조회는 Conversation JOIN을 사용.
- Profile은 기존과 같이 배포 단위 설정이며 8개 테이블 이외에 Profile 테이블·컬럼을 추가하지 않는다. DB의 user/admin 역할과 프롬프트의 manager/tutor 역할을 구분하며, 사용자별 Profile 및 도메인별 특수 속성은 범위 밖이다.
- 명시적 nullable을 제외한 필드는 NOT NULL. FK는 SQLite 연결마다 활성화. 프로젝트 삭제는 RESTRICT, 서비스에서 project_id=NULL 업데이트 후 삭제를 동일 트랜잭션으로 수행한다. 복합 FK의 ON DELETE SET NULL은 user_id까지 NULL로 바뀔 수 있어 사용하지 않는다.
- Conversation 삭제 → chats 및 conversation_tags CASCADE, Tag 삭제 → 연결만 CASCADE. users 삭제는 RESTRICT이며 이번 범위에서 삭제 API 없음.
- 설정 행은 DB 초기화 시 id=1 한 행을 생성한다. 누락 시 초기화/어드민 설정 오류로 간주한다.
- 인덱스: 세션 인덱스 유지, conversations(user_id,project_id,id), conversations(user_id,id) 제안, chats(conversation_id,id), conversation_tags(tag_id,conversation_id). PK/UNIQUE 인덱스를 중복 생성하지 않는다. 전체 이력 JOIN 계획을 EXPLAIN QUERY PLAN으로 검증.

### 4.4 인가·분류 및 저장 로직

| 기능 | 규칙 |
|---|---|
| 목록 | 먼저 인증 사용자 소유 범위 제한. before_id 조건 + limit+1, ID 내림차순 |
| 필터 | project_id와 unassigned=true 중 택1(동시 지정 시 422), Project 조건과 Tag 조건 AND 결합. `tag_ids` 최대 50개의 서로 다른 양의 정수, tag_match=all(교집합, 기본)/any(합집합), tag_ids 없이 tag_match를 명시하면 422. 존재하지 않거나 타 사용자 소유 ID는 해당 조건과 일치하지 않는다. |
| 태그 연결 | 양쪽 소유권 확인 후 PUT 멱등, DELETE는 연결 없어도 성공(리소스 존재·소유 확인 필요) |
| 관리자 | 401/403 분리. 일반 가입 기본 user. 수동 초기 admin 부여 절차는 운영 담당 승인. admin도 일반 소유권 우회 불가 |
| 상세 조회/변경/삭제 | 존재하지 않거나 타인 소유이면 404 RESOURCE_NOT_FOUND |
| 삭제 정책 | 프로젝트 삭제 시 대화방 유지·소속 해제. Conversation 삭제 시 종속 대화 및 태그 링크 삭제. 태그 삭제는 연결 제거만 수행 |

확장 오류: 404 RESOURCE_NOT_FOUND, 409 TAG_EXISTS 및 CHAT_IN_PROGRESS. 기존 오류 구조와 원칙은 유지. Extension에서 POST/PUT/PATCH/DELETE Origin 검사를 적용하며 누락·불허 출처를 403으로 매핑하는 것은 기존 설계 제안의 명시적 정책이다. PATCH는 생략과 null을 구별하고 허용된 필드가 하나 이상 존재해야 한다.

```mermaid
sequenceDiagram
    participant F as Frontend
    participant S as Chat Service
    participant C as Conversation lock
    participant D as Repository
    participant A as AI Adapter
    Note over A: 기동 시 검증된 Profile 정책 주입
    F->>S: POST /api/conversations/{id}/chats
    S->>D: authenticate / check ownership
    S->>C: try acquire conversation lock
    alt 이미 진행 중
        S-->>F: 409 CHAT_IN_PROGRESS
    else 권한 획득
        S->>D: get_settings / recent chats within conversation
        D-->>S: N and ordered pairs
        S->>A: generate (DB N, token budget, Profile policy inside adapter)
        A-->>S: answer or error
        S->>D: 성공인 경우 소유권 재검증 + save + updated_at
        Note over D: 하나의 쓰기 tx에서 commit
        S->>C: finally release (성공/오류/취소)
        S-->>F: 200 또는 표준 오류
    end
```

대화방별 잠금과 삭제가 동일한 직렬화 경계를 공유한다. 단일 프로세스 환경에서 in-process lock을 제안하며 다중 worker/replica 환경에서는 분산 또는 DB 기반 공유 잠금 설계가 선행되어야 한다. 단일 프로세스 내에서도 락 획득은 원자적이고 모든 종료에서 해제되어야 한다. DB 트랜잭션으로 외부 AI 응답 시간을 감싸지 않는다.

| 원자적 작업 | 범위 |
|---|---|
| 프로젝트 삭제 | 소유권 재검증 + 연결 해제 + 삭제 |
| 대화방 삭제 | 진행 중 여부 + 소유권 + 삭제 및 종속 CASCADE |
| 태그 지정/제거 | 동일 사용자 소유권 + 관계 추가/제거 |
| 질문·응답 저장 | 대화방 존재/소유권 재검증 + Chat INSERT + Conversation.updated_at |
| 설정 변경 | 읽기(이전값) + 업데이트(새값) 커밋, 이후 관리자 변경 이벤트 로깅 |

설정값 N은 각 요청 시작 시 조회한 DB 설정 스냅샷을 적용하며 Profile의 default_window보다 우선한다. 변경은 이후 신규 요청부터 적용, 과거 문맥 기록은 수정하지 않는다. Admin은 문맥 범위 변경만 수행하며 Profile·프롬프트 수정/선택 권한을 받지 않는다. 관리자 변경 로그 이벤트는 내구성 있는 감사 테이블을 의미하지 않는다. 감사 보존이 필수라면 별도 범위 및 스키마로 합의한다.

### 4.5 확장 Repository 인터페이스 책임

v0.1.1의 사용자·세션 메서드는 유지하되 UserRecord에 role을 추가하는 제안. 아래는 함수 이름 단위 설계이며 v0.2 정식 JSON 계약을 대체하지 않는다. 구체 함수 서명은 [제공 설계안 §4.4 Repository Interface](references/designs/extended-design-v0.2.md#44-repository-interface) 참조. 모든 list 함수는 전달된 limit만큼 반환하고, 서비스에서 사용자 요청 limit+1을 넘겨 추가 결과와 커서를 계산한다. get_recent_chats는 최신 N개를 선택 후 시간순으로 반환한다.

| Repository | 추가/수정 인터페이스 | 필수 입력/결과 |
|---|---|---|
| Project | create_project, list_projects, get_project, update_project, delete_project | user_id와 대상 ID, 변경된 필드만 전달 |
| Conversation | create_conversation, list_conversations, get_conversation, update_conversation, delete_conversation | user_id, project/tag 필터, 정확한 소유권 및 삭제 처리 |
| Chat | get_recent_chats, get_conversation_chats, get_user_chats, save_chat | 대화방 기반 문맥; get_user_chats는 사용자 JOIN |
| Tag | create_tag, list_tags, get_tag, update_tag, delete_tag, assign_tag, remove_tag | 동일 소유자·관계 검증, 중복 연결 방지 |
| Settings | get_settings, update_settings | admin_user_id, 변경 분만 적용, 이전/새값 반환 |

## 5. 운영·보안·품질 정책

### 5.1 인증

- v0.1.1 계약: username 3~30자 영문·숫자·밑줄, 대소문자 구분; password 8~128자이며 원문의 공백도 비밀번호 일부로 처리하도록 trim하지 않는 정책 제안. 적절한 password hashing(Argon2id 제안)과 무작위 salt 적용. 로그인 결과에 사용자 존재 여부나 비밀번호 상세 구분 표시 금지.
- 세션 토큰은 암호학적으로 안전한 난수로 생성하고 서버는 해시만 저장. 브라우저에는 `session_id; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=86400`. 로컬 HTTP만 Secure 해제. 로그아웃 시 동일 Path로 만료, 서버 세션 삭제.
- 등록은 별도 로그인 필요. 모든 보호 API에서 세션 존재·서버 만료·사용자 검증을 공통 dependency로 적용.
- 세션 쿠키를 JS/localStorage에 복제하지 않으며 POST Origin 검사 필수. 구체 allowlist·누락 Origin 처리 policy는 계약 검토 후 확정한다.
- 요청 바디 크기·호출률·동시성·출력 길이를 제한할 필요가 있으나 v0.1.1 공개 오류 규격을 임의 변경하지 않는다. 별도 429 등의 공개 상태가 필요하면 계약 PR을 요청한다.

### 5.2 데이터 보안과 관측성

| 위험 | 대응 |
|---|---|
| IDOR / 사용자 간 정보 유출 | 모든 DB 접근을 서버 결정 user_id로 제한, Extension 복합 FK, 교차 사용자 테스트 |
| SQL Injection | 바인드 파라미터 또는 ORM 사용, 입력을 SQL 문자열로 조합하지 않음 |
| XSS | 텍스트 이스케이프; 안전한 Markdown; CSP/브라우저 정책 검토 |
| CSRF | SameSite·Origin 검사, 운영 HTTPS |
| AI prompt injection | 입력을 데이터로 취급, 기존 단일 AI 호출에 정적 지시 별도 전달, 외부 툴 권한 없음, 비밀값은 프롬프트에 포함 금지. 시스템 지시만으로 정보 보안이 보장된다고 가정하지 않음 |
| Profile 경로/구성 공격 | 환경 ID allowlist, 안전한 YAML·스키마 검증, 최종 파일 경로 격리, 시작 실패 처리; 사용자 입력에 의한 로딩 금지 |
| 비공개 구성 노출·UI 불일치 | config/는 공개 Web 루트 밖, 공개 필드만 별도 정적 자원으로 투영, 같은 Profile ID/개정 검증 |
| 자원·비용 고갈 | 타임아웃, bounded context, 제안 rate limit 및 비용 알람, 무제한 재시도 없음 |
| DB 장애/삭제 | 트랜잭션, 영속 볼륨, 백업·복구 리허설 |

공개 응답은 공통 성공/실패 envelope와 서버 생성 UUID `X-Request-ID` 헤더를 사용한다. 공통 검증 오류를 표준 JSON으로 매핑하며 최소 이벤트는 아래와 같다.

| 이벤트 | 필드(핵심) | 책임 |
|---|---|---|
| request_received | request_id,path,method (인증 전 user_id 없을 수 있음) | D |
| ai_call_start | request_id,user_id | D |
| ai_call_success | request_id,latency_ms | D |
| ai_call_failed / ai_timeout | request_id,error_code | D |
| db_save_success | request_id,user_id,chat_id | C |
| db_save_failed | request_id,user_id,error_code | C |
| request_completed | request_id,status,latency_ms | D |
| settings_updated | request_id,admin_user_id,old/new 값,timestamp (Extension) | C |

Profile 구성 검증 성공 또는 실패와 적용 Profile ID·개정/릴리스 식별자는 서버 시작 로그에 별도 기록할 수 있다. 원본 계약의 최소 요청별 이벤트 필드나 API를 변경하지 않으며 구성·프롬프트 전문이나 비밀값은 기록하지 않는다.

Extension에서는 ai_call_start와 db_save_success/failed에 가능하면 conversation_id를 추가해 대화방 문맥 단위로 추적한다. 실행되지 않은 단계의 로그는 생성하지 않는다. provider 원본 응답, 질문·답변 전문, 비밀번호, API 키, 세션 토큰·쿠키 전체, 내부 오류 전문을 기록하지 않는다. 운영 접근 권한은 제한하고 retention 정책을 승인한다. DB 확인 가이드는 기본 `GET /api/me/chats` 및 평가용 합성 데이터의 관리자 read-only SQL 확인 방식 제안. 실제 사용자 데이터 출력 및 공개 캡처 금지.

### 5.3 운영 환경변수 설계 (이름 예시, 값 없음)

| 변수 | 범위 |
|---|---|
| APP_ENV, APP_ORIGIN | 로컬/운영 정책 분리; 허용된 출처 |
| DATABASE_URL | SQLite 영속 파일 경로(향후 PostgreSQL); 배포의 Profile별 DB 식별과 운영 일관성 검증 |
| CHATBOT_PROFILE | 시작 시 선택할 승인된 Profile ID: general 또는 codyssey. 백엔드 전용 명시 값; 비밀정보 아님 |
| AI_API_KEY, AI_MODEL, AI_TIMEOUT_SECONDS | 백엔드 전용 |
| AI_MAX_OUTPUT_TOKENS, AI_TEMPERATURE | 제공자별 모델 지원 범위 확인 후 확정 |
| COOKIE_SECURE | 운영 true |
| LOG_LEVEL | 운영 로그 수준 |

정확한 변수 및 기본값은 개발 개시 전에 팀에서 고정한다. .env.example은 키 이름과 자리표시자만 포함하고 .env 및 DB 파일은 Git 제외. 운영 secret은 서버 보호 저장소에 배치하고 브라우저 빌드·로그에 포함하지 않는다. 배포 설계는 [04-aws-infrastructure.md](04-aws-infrastructure.md) 참조.

## 6. 통합 및 이행 전략

1. 원본 v0.1.1 고정 및 팀 계약·API mock 준비. Auth→Chat→History 순서로 최소 통합 완료.
2. 동일 Core와 계약으로 general/codyssey Profile 전환 검증. CI에서 두 Profile의 구성·프롬프트 유효성 검사, Mock AI로 시스템 지시 분리 및 공식 AIContext(최대 5쌍) 동일성 확인; 같은 API·DB 통합 시험은 Profile마다 독립 fixture로 수행. 실패 시 앱 시작 차단, 공개 자원의 Profile 일치/프롬프트 비노출 확인. Baseline은 codyssey로 배포하여 B7-1 사용자 시나리오와 외부 URL 확인.
3. 일정·역량·품질 기준을 충족할 때만 v0.2 정식 개정 PR. 기존 문서/스키마/테스트 및 구현 변경 범위를 승인.
4. 전환 시 백업 생성, users.role default user, 사용자마다 기본 Conversation 생성, 기존 chats.user_id를 conversation_id로 매핑, 새 테이블 생성. 기존 chat ID·시각·request_id·사용자 연결 검증. 세션 보존 여부 명시.
5. 이전/이후 레코드 수·소유권·FK 무결성·문맥 범위 비교. 기존 기록 복구 리허설. API URL·DTO·프론트 및 검증 테스트를 동일 버전으로 전환.
6. 실패 시 새 데이터 유입 중단, 이전 DB+이미지 복구 또는 새로운 migration 계획 승인. 이미 v0.2에서 생성된 데이터를 무조건 v0.1.1로 덮어쓰지 않는다. 같은 주제의 Profile 변경을 롤백할 때는 이전 승인된 서버 설정·프롬프트 및 공개 UI 자원의 짝을 릴리스 단위로 복구하고 재시작·smoke 검증한다. 데이터 스키마가 바뀌지 않은 Profile 개정이면 과거 기록을 삭제하거나 DB를 불필요하게 복원하지 않는다.

### 6.1 Repository 분리 및 통합 릴리스

| 단계 | 운영 구조 및 분리 조건 |
|---|---|
| 초기 Basic → Baseline | lumen-mentis/documentation + 임시 chatbot-service 통합 Repository(전환용 예시 명칭), 논리적 모듈·Package API 공개 경계 및 REST API 고정; 팀 준비가 확인되면 Frontend/Backend 조기 분리 가능. 1~2주 제출·배포 일정 우선 |
| G3 이후 안정화 | 7 operations/3 tables, general/codyssey 전환, 쿠키·Origin·데이터 소유권·보안, 로컬/외부 통합 검증과 롤백 근거 확보. Extension은 G4 승인 및 잔여 일정 확보 시만 수행 |
| 최종 5개 Repository | 안정화 이후 팀 승인으로 Library를 실제 패키지로 추출하고 필요한 Application 분리. 순환 의존 제거·공개 인터페이스·독립 빌드/테스트·버전 고정·동일 계약·통합 승격/복구 검증을 통과해야 함. 기존 임시 저장소는 이력 보존·정리 계획에 따라 관리 |

분리는 제안된 목표이며 신규 WBS, 필수 제출물, 별도 인프라 구축을 요구하지 않는다. 일정 부족·품질 저하 시 합의된 논리적 경계를 유지한 채 물리적 추출을 이연한다.

**버전·통합 기준**

- 독립 Library는 승인 버전 및 commit/tag 또는 아티팩트 식별자로 고정한다. Backend가 사용하는 Python package 잠금/Frontend 의존성 잠금 목록을 릴리스마다 기록하며 부동 main/latest 의존을 금지한다. 인증된 배포 경로와 패키지 접근 정책은 팀에서 결정한다. 초기에는 동일 checkout 내부 경계 모듈을 참조하되 통합 commit으로 함께 고정한다.
- 승인된 API 버전·Backend commit, Frontend commit/빌드 식별자, Core·UI 버전, 서버 Profile ID/개정, 공개 UI 자원의 개정, DB 스키마/migration 식별자, 이미지 digest의 조합을 릴리스 증빙으로 기록한다. 이는 새 API/DB 필드가 아닌 배포·변경관리 메타데이터이다.
- 계약과 독립 모듈 시험을 먼저 수행하고, 해당 조합으로 Mock/Contract Test, 인증·소유권·Chat/History 통합/E2E, 동일 Profile 표시·프롬프트 비노출, HTTPS 외부 smoke를 확인한다. 패키지 또는 API 변경 시 상위 소비 Application의 테스트를 함께 통과해야 한다.
- Backend REST API와 Frontend는 same-origin 기본 배포 조건에서 기능을 보증한다. 새로운 Client, 독립 배포 시점, Cross-origin 인증 등은 개별 설계·계약·보안 검증 없이는 보장하지 않는다.
- 변경의 정본은 해당 소유 Repository이며 documentation에는 승인된 계약·설계의 버전/commit, 변경 Issue/PR, 검증 및 대응 릴리스를 연결한다. 팀 승인 후 인간만 병합·운영 승격한다.

SQLite→PostgreSQL은 별도 운영 규모 결정이다. SQL dialect, collation, auto increment/identity, UTC timestamp(TIMESTAMPTZ), 제약·동시성·트랜잭션 격리·이행 리허설이 필요하다. Repository 인터페이스를 유지하는 것만으로 데이터가 자동 이전되지는 않는다.

## 7. 선행 미션 설계 반영

[4]의 B1~B6 참고 PDF 13종을 이번 요구와 연결한다.

| 미션 | 핵심 학습 | 이번 설계 적용 또는 제외 이유 |
|---|---|---|
| B1-1 | HTML/CSS/JS, DOM·반응형·비동기 상태 | 입력 이벤트→비동기 API→화면 갱신, 반응형/UI 상태 |
| B1-2 | React SPA, state/props, router | React 선택 시 상태와 컴포넌트 설계; Supabase/Firebase는 필수 아님 |
| B2-1 | 역할 분리, 자료 저장·입출력, 예외·타입 | Python type hint, Repository, 설정, 예외 정책; CSV/JSONL storage 대신 DB |
| B2-2 | Git 협업·충돌·리뷰 | Issue/branch/PR, 설계 변경 리뷰, 협업 문서 연동 |
| B3-1 | VPC, SG, IAM, EC2, 접속/문제 해결 | AWS 최소 권한, 외부 URL, 네트워크·비용 진단/정리 |
| B3-2 | AI API, 프롬프트·형식 검증·오류 | Adapter와 context, 모델 설정, 안전한 AI 출력 |
| B4-1 | Linux 접근제어·자동 관제·로그 | SSH 제한, 컨테이너 상태, CPU/RAM/Disk 확인 및 로그 순환 |
| B4-2 | CPU spike·OOM·deadlock 진단 | 자원 지표와 요청 로그 연계, 장애 Issue 및 재현 |
| B5-1 | HashMap·TTL·LRU, 저장소 | 만료 세션, 효율적 인덱스·bounded context, 캐시 필요 시 한도; Redis 불필요 |
| B5-2 | Git DAG·해시·이력 | 릴리스 SHA와 변경 추적, 롤백. Mini Git 자체 구현 제외 |
| B6-1 | PK/FK, JOIN, 제약, Index | ERD, SQLite 제약 및 JOIN·커서. 4테이블 조건은 이 선행 과제의 조건 |
| B6-2 | FastAPI, Router/Service/Repository, ORM, PRG | 계층·ORM, API 분리, 중복 POST 방지. SSR은 팀 선택 |
| B6-3 | 인증·인가, Depends, 관계 모델, 상태 변화 | 서버 세션 인증, 소유 Query, 상태 변환(세션/질문 처리/확장 소속) |

## 8. 설계 검토 항목

| 항목 | 상태 | 결정 기준 |
|---|---|---|
| B7-1 필수 기능 + v0.1.1 API | 기본 기준 | 계약 및 B7-1 테스트 적합 |
| Frontend 기술, ORM 선정 | 제안 | 팀 역량과 통합 기간 |
| 주제 독립 Core + 정적 Profile | 설계 방향 확정, 구현 명세 팀 검토 | 두 Profile에서 동일 Core/API/DB 경계와 공식 AIContext 유지, 구성 검증 실패 차단, 공개 자원·Profile 일치 |
| lumen-mentis 5개 Repository / API-first / Library | 목표 구조·명칭 확정, 실제 권한·생성·물리 분리 시점 별도 승인 | Core·UI 역방향 의존 금지, Frontend↔Backend HTTP 경계, API/패키지/공개 metadata 고정, 초기 통합 릴리스 품질과 14일 일정 우선 |
| Profile·프롬프트 개정 / 배포 데이터 경계 | 구현 전 검토 | 허용 ID·구성 검증·비공개 파일 격리·새 주제 DB/배포 분리, 승인된 릴리스 단위 롤백 |
| AI 제공자/모델, timeout, token 설정 | 팀 승인 필요 | 입력 한도, 비용, 대표 질문 품질 |
| Baseline 동시성/취소와 오류 매핑 | 팀 승인 필요 | 기존 계약 준수, 장애 복구 |
| 운영 출처·rate limit·보존 기간 | 팀 승인 필요 | 안전성·사용량·운영 환경 |
| Extension 27 API/8 table | 별도 승인 | Baseline 완료, 시간/구현·테스트 가능성 |
| AWS 리전·도메인·사양·비용 상한 | 팀 승인 필요 | 인프라 문서와 연동 |

디자인 리뷰 완료 기준: R01~R07 추적 가능, API 공개/내부 계약과 일치, 데이터 소유권 및 예외 경계 설명 가능, Profile을 전환해도 API·DB 계약 및 사용자 권한이 바뀌지 않음, Library와 Application 경계·의존성 및 릴리스 조합 검토, 테스트 근거 존재, 운영자 책임 확인. 실제 테스트 수행은 다음 개발 단계에서 기록한다.

## References

1. Codyssey, B7-1.pdf, 「웹 기반 AI 챗봇 서비스 개발 프로젝트」 §2–6 (제공 미션지).
2. 제공 설계안: baseline-design-v0.1.1.md 및 extended-design-v0.2.md (팀 검토 초안).
3. bs7703/B7-1, [AI 챗봇 공통 API 계약 v0.1.1](https://github.com/bs7703/B7-1/tree/main/chatbot-api-contracts-main/chatbot-api-contracts), 2026-12-23 열람. 패키지 원본 사본: [api-contracts/original](api-contracts/original/README.md).
4. Codyssey, pdf.zip 내 B1-1~B6-3 미션지 13종, 각 §1–4.
5. FastAPI, [Dependencies](https://fastapi.tiangolo.com/tutorial/dependencies/), 2026-12-23 열람.
6. SQLite, [Foreign Key Support](https://sqlite.org/foreignkeys.html), SQLite 외래키 집행 설계 참조.
- [Organization 및 Repository 전략](09-repository-strategy.md), [브랜드 정체성](10-brand-identity.md).
