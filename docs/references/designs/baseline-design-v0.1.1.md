# Baseline System & Service Design — API Contract v0.1.1

- Project: Codyssey Learning Assistant
- Status: Proposed — Team Review
- Baseline: [AI 챗봇 공통 API 계약 v0.1.1](https://github.com/bs7703/B7-1/tree/main/chatbot-api-contracts-main/chatbot-api-contracts)
- Scope: 기존 계약을 변경하지 않는 B7-1 기본 구현 설계
- Relationship: v0.2 확장안과 독립된 대안이며 기존 계약 파일을 수정하지 않는다.

## 1. Scope and Requirements

B7-1 과제에 필요한 인증, AI 질문·응답, 문맥 유지, 대화 누적 저장, 사용자별 기록 조회, 오류 처리, 운영 로그, 배포 및 팀 협업을 구현한다.

| 항목 | v0.1.1 기본 설계 |
|---|---|
| 사용자 인증 | 회원가입, 로그인, 로그아웃, 현재 사용자 확인 |
| Chat | 로그인한 사용자만 질문 가능, 사용자별 단일 대화 이력 |
| Context | 같은 사용자의 최근 성공 질문·응답 최대 5쌍 + 현재 질문 |
| History | 사용자별 기록 조회, ID 내림차순 커서 |
| Logging | 요청 및 AI·DB 상태 추적 |
| Deployment | AWS EC2, Docker, NGINX, SQLite |
| Out of scope | 복수 Conversation, Project, Tag, 관리자 설정, 역할 구분, 파일/RAG, 개별 기록 삭제·수정 |

학습 보조에 특화된 응답 프롬프트는 기존 Chat 처리 내부에서 구현할 수 있다. 프롬프트, AI 제공자·모델 및 Frontend 기술은 팀 검토 후 확정하며 공개 API 구조는 변경하지 않는다.

## 2. High-Level Architecture

```mermaid
flowchart LR
    U["Web Browser"] <-->|"HTTPS · Same Origin"| N["NGINX Web Entry"]
    N -->|"Static Assets"| FE["Frontend"]
    N -->|"/api/*"| B["FastAPI Backend"]
    B --> R["DB Repository"]
    R --> DB[("SQLite")]
    B --> A["AI Adapter"]
    A <-->|"HTTPS"| AI["External AI API"]
    B --> L["Operational Logs"]
```

Frontend 자원은 NGINX 또는 선택한 웹 제공 방식으로 전달하고, 브라우저가 동일 출처의 /api 경로를 호출한다. API 키는 Backend에만 존재한다. FastAPI는 단일 배포 단위의 Modular Monolith이며 내부에서는 계층별 책임을 분리한다.

| Layer | 모듈·책임 |
|---|---|
| Presentation | Auth, Chat, History, Health Router 및 요청/응답 검증 |
| Application | Auth Service, Chat Service, History Service의 처리 흐름 |
| Domain | 인증 정책, 고정 문맥 구성, 데이터 저장·조회 정책 |
| Infrastructure | Repository, AI Adapter, 비밀번호 해싱, 환경 설정 |
| Cross-cutting | 요청 ID, 공통 오류, 로깅 |

### 2.1 Infrastructure

```mermaid
flowchart TB
    WEB["Internet / Browser"] <-->|"443"| IGW["Internet Gateway"]
    EXT["External AI API"] <--> IGW
    subgraph VPC["AWS VPC · 10.0.0.0/16"]
        subgraph PUB["Public Subnet A · AZ-A · 10.0.1.0/24"]
            subgraph EC2["EC2 · Public IPv4 · Docker"]
                N["NGINX :443/:80"]
                B["FastAPI · internal port"]
                V[("SQLite persistent volume")]
                N --> B
                B --> V
            end
        end
        subgraph PRI1["Private DB Subnet A · AZ-A · 10.0.11.0/24"]
            PG[("Future PostgreSQL / RDS")]
        end
        subgraph PRI2["Private DB Subnet B · AZ-B · 10.0.12.0/24"]
            RSV["Future RDS subnet group reservation"]
        end
        B -.->|"Future TCP 5432"| PG
    end
    IGW <--> N
    B <-->|"Outbound HTTPS"| IGW
```

- Public 애플리케이션 Subnet은 IGW 기본 경로 및 EC2 Public IPv4로 외부 서비스/AI API 접근을 제공한다.
- 초기 Private DB Subnet에는 인스턴스·NAT Gateway를 생성하지 않는다. RDS는 향후 확장 후보이며 두 AZ 예약은 Multi-AZ 인스턴스 생성 자체를 의미하지 않는다.
- Application SG: HTTPS 443, 필요 시 HTTP 80(리디렉션/인증서), SSH는 관리자 지정 IP만 허용. FastAPI 포트 외부 직접 공개 금지.
- Future Database SG: PostgreSQL 5432은 Application SG만 허용하고 공개 접근을 사용하지 않는다.
- SQLite 파일을 영속 볼륨에 저장하며 백업은 별도 운영 정책으로 확정한다. Repository를 통해 PostgreSQL 이행 범위를 제한하되 스키마/데이터 마이그레이션 및 동시성 검증은 별도 진행한다.

위 CIDR 및 배포 구성은 제안값이다. AWS 리전·실제 AZ·TLS 발급 방식은 팀 합의 후 결정한다.

## 3. API Route Design

기존 v0.1.1의 7개 method/path 조합을 그대로 사용한다. 신규 API 또는 JSON 필드를 추가하지 않는다.

| ID | Method | Endpoint | Request | Success | 인증 |
|---|---|---|---|---|---|
| API-01 | POST | /api/auth/register | username, password | 201 · user_id, username, created_at | Public |
| API-02 | POST | /api/auth/login | username, password | 200 · user_id, username + Set-Cookie | Public |
| API-03 | POST | /api/auth/logout | 없음 | 200 · data=null + 쿠키 만료 | Required |
| API-04 | GET | /api/auth/me | 없음 | 200 · user_id, username | Required |
| API-05 | POST | /api/chat | question | 200 · chat_id, question, answer, created_at | Required |
| API-06 | GET | /api/me/chats | limit, before_id | 200 · items, next_cursor | Required |
| API-07 | GET | /api/health | 없음 | 200 · status=ok | Public |

성공은 success=true, data=결과 또는 null, error=null. 실패는 success=false, data=null, error={code,message}. X-Request-ID는 서버에서 생성하여 응답 헤더 및 운영 로그와 연결한다. 상세 JSON Schema 및 오류 상태는 원본 계약을 기준으로 한다.

### 3.1 Frontend Route (제안)

| Route | 연결 API |
|---|---|
| /register | POST /api/auth/register |
| /login | POST /api/auth/login |
| /chat | POST /api/chat, GET /api/auth/me |
| /history | GET /api/me/chats, GET /api/auth/me |

History 화면은 Chat 화면과 통합할 수 있다. 이 표는 페이지 구조 제안이며 기존 HTTP API에 별도 endpoint를 추가하지 않는다.

## 4. Database Design

### 4.1 Conceptual Model

```mermaid
erDiagram
    USER ||--o{ SESSION : has
    USER ||--o{ CHAT : owns
    USER {
        integer id PK
        text username UK
        text password_hash
        text created_at
    }
    SESSION {
        text token_hash PK
        integer user_id FK
        text created_at
        text expires_at
    }
    CHAT {
        integer id PK
        integer user_id FK
        text question
        text answer
        text created_at
        text request_id UK
    }
```

User는 여러 Session과 Chat을 가질 수 있다. 별도 Conversation ID는 없다. Session은 인증 단위일 뿐이며 문맥이나 데이터 조회의 분리 단위는 아니다. 다른 기기에서 로그인해도 같은 User의 이력을 활용한다.

### 4.2 Logical Schema

| Table | Column | Type | Constraint |
|---|---|---|---|
| users | id | Integer | PK |
| users | username | String(30) | NOT NULL, UNIQUE, 대소문자 구분 |
| users | password_hash | Text | NOT NULL |
| users | created_at | Timestamp | NOT NULL |
| sessions | token_hash | Text | PK, NOT NULL |
| sessions | user_id | Integer | FK users.id, NOT NULL |
| sessions | created_at | Timestamp | NOT NULL |
| sessions | expires_at | Timestamp | NOT NULL |
| chats | id | Integer | PK |
| chats | user_id | Integer | FK users.id, NOT NULL |
| chats | question | Text | NOT NULL |
| chats | answer | Text | NOT NULL |
| chats | created_at | Timestamp | NOT NULL |
| chats | request_id | UUID string | NOT NULL, UNIQUE (설계 제안) |

등록 username은 영문·숫자·밑줄 3~30자, password는 8~128자이다. 질문은 trim 후 1~2000자이다. 원본 password 및 session token은 저장하지 않는다. DB id는 HTTP 응답에서 user_id/chat_id로 매핑한다.

### 4.3 SQLite Physical Schema (제안)

Timestamp는 애플리케이션에서 UTC ISO 8601 Z 형식으로 생성·검증한다. 아래 DDL은 SQLite용이다. 연결별 FK 집행을 활성화하며, 사용자 삭제 API는 범위 밖이므로 RESTRICT 정책을 제안한다.

```sql
PRAGMA foreign_keys = ON;

CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT COLLATE BINARY NOT NULL UNIQUE
        CHECK (length(username) BETWEEN 3 AND 30
               AND username NOT GLOB '*[^A-Za-z0-9_]*'),
    password_hash TEXT NOT NULL,
    created_at TEXT NOT NULL
);

CREATE TABLE sessions (
    token_hash TEXT NOT NULL PRIMARY KEY,
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    created_at TEXT NOT NULL,
    expires_at TEXT NOT NULL
);

CREATE TABLE chats (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    question TEXT NOT NULL CHECK (length(question) BETWEEN 1 AND 2000),
    answer TEXT NOT NULL,
    created_at TEXT NOT NULL,
    request_id TEXT NOT NULL UNIQUE
);

CREATE INDEX idx_sessions_user_id ON sessions(user_id);
CREATE INDEX idx_sessions_expires_at ON sessions(expires_at);
CREATE INDEX idx_chats_user_id_id ON chats(user_id, id);
```

- SQLite의 INTEGER ID는 향후 PostgreSQL BIGINT IDENTITY, TEXT timestamp는 TIMESTAMPTZ 등으로 매핑한다. 공개 timestamp 형식과 Repository 계약은 유지한다.
- API 입력 및 시간·UUID 유효성은 서비스에서 검증한다. request_id UNIQUE는 한 요청의 중복 저장 방지를 위한 제약이지 재시도 멱등성 보장이 아니다.
- 원본 계약대로 Query 결과가 없음을 DB 장애와 구분한다.

### 4.4 Repository Interface (기존 9개 함수 유지)

```python
def create_user(username: str, password_hash: str) -> UserRecord: ...
def get_user_by_username(username: str) -> UserRecord | None: ...
def get_user_by_id(user_id: int) -> UserRecord | None: ...
def create_session(user_id: int, token_hash: str, expires_at: str) -> SessionRecord: ...
def get_session_by_hash(token_hash: str) -> SessionRecord | None: ...
def delete_session(token_hash: str) -> bool: ...
def get_recent_chats(user_id: int, limit: int = 5) -> list[ChatRecord]: ...
def get_user_chats(user_id: int, limit: int = 20, before_id: int | None = None) -> list[ChatRecord]: ...
def save_chat(user_id: int, question: str, answer: str, request_id: str) -> ChatRecord: ...
```

원본 [내부 Repository 계약](https://github.com/bs7703/B7-1/blob/main/chatbot-api-contracts-main/chatbot-api-contracts/internal/repository.md)을 우선한다. 모든 기록 쿼리에 인증된 사용자 ID 필터를 적용한다. 저장 성공은 커밋 후 반환한다.

## 5. Business Logic Design

### 5.1 Authentication Service

| Operation | 처리 절차 | 주된 오류 |
|---|---|---|
| Register | 입력 검증 → 비밀번호 해싱 → 사용자 저장 → 201 | 409 USERNAME_EXISTS, 422 VALIDATION_ERROR |
| Login | 사용자 조회 → 비밀번호 검증 → 토큰 생성 → 해시·만료 시각 저장 → 쿠키 발급 | 401 INVALID_CREDENTIALS |
| Logout | 세션 쿠키 확인 → 해시 조회 및 만료 검사 → 세션 삭제 → 쿠키 만료 | 401 UNAUTHORIZED |
| Me | 세션 조회 → 만료 확인 → 사용자 조회 → 공개 정보 반환 | 401 UNAUTHORIZED |

- 공개 가입에는 role 필드를 추가하지 않는다. 회원가입 후 별도 로그인 필요.
- 세션은 24시간 유효, 복수 세션 허용. 운영 쿠키 HttpOnly, Secure, SameSite=Lax, Path=/, Max-Age=86400.
- POST Origin 검사 및 공통 오류·검증 규칙은 v0.1.1 유지. 토큰 원문/비밀번호/해시는 공개 JSON 또는 로그에 노출하지 않는다.
- 사용자 ID는 클라이언트 JSON이 아닌 서버 세션으로 결정한다.

### 5.2 Chat Service

```mermaid
sequenceDiagram
    participant F as Frontend
    participant C as Chat Service
    participant R as Repository
    participant D as AI Adapter
    F->>C: POST /api/chat
    C->>R: 세션 및 사용자 조회
    C->>C: 인증 및 질문 검증
    C->>R: get_recent_chats(user_id,5)
    R-->>C: 최근 성공 Chat (오래된 순서)
    C->>C: build_context(history, question)
    C->>D: generate_ai_response(messages,request_id,user_id)
    alt AI 성공
        D-->>C: AI 응답
        C->>R: save_chat(user_id,question,answer,request_id)
        alt DB Commit
            R-->>C: ChatRecord
            C-->>F: 200 OK
        else DB 오류
            R-->>C: DB_ERROR
            C-->>F: 500
        end
    else AI 오류
        D-->>C: AI 오류
        C-->>F: 502 / 503 / 504
    end
```

- 동일 사용자의 최근 성공 기록을 최대 5쌍 조회하고 시간순으로 user→assistant 배열 구성. 현재 질문을 마지막 user 메시지로 추가. 최대 11개 메시지.
- 관리자 설정 또는 별도 대화방 필드는 추가하지 않는다. Context 범위는 계약상 고정 5. 모델 입력 예산이 부족할 때의 정책은 팀에서 기존 계약과 양립하도록 확정해야 한다.
- AI 실패/타임아웃 시 성공 Chat 미저장. 저장 실패 시 성공 응답 금지.
- 외부 AI 호출 중 DB 쓰기 트랜잭션 유지하지 않는다.
- 사용자별 동시 Chat 요청의 별도 충돌 응답은 기존 계약에 없다. 초기에는 프론트 입력 중복 방지 및 서버 요청 순서/동기화 정책을 검토하되 공개 API 오류 코드를 임의 추가하지 않는다.
- 동일 요청 ID로 AI 호출과 DB 저장의 로그를 추적한다.

### 5.3 History Service

`GET /api/me/chats`

1. 인증된 user_id 확인.
2. limit(기본 20, 1~100)과 before_id(선택, 양의 정수) 검증.
3. user_id 필터 및 id 내림차순, before_id가 있으면 id < before_id 적용.
4. limit+1 조회로 추가 기록 확인하고 최대 limit 반환.
5. 추가 기록 존재 시 마지막 반환 ID를 next_cursor에 설정, 없으면 null. 조회 결과가 없으면 items=[].
6. DB 오류는 공통 오류 응답으로 변환.

### 5.4 Operations and Logging

`GET /api/health`는 서버 응답 가능 여부만 확인한다. DB/AI의 정상 상태까지 보장하지 않는다.

| Event | 담당 | 핵심 정보 |
|---|---|---|
| request_received | D | request_id, path, method |
| ai_call_start | D | request_id, user_id |
| ai_call_success | D | request_id, latency_ms |
| ai_call_failed / ai_timeout | D | request_id, error_code |
| db_save_success | C | request_id, user_id, chat_id |
| db_save_failed | C | request_id, user_id, error_code |
| request_completed | D | request_id, status, latency_ms |

실행되지 않은 단계의 이벤트를 남기지 않는다. 원본 질문·응답, API 키, 비밀번호 및 세션 토큰 전문을 운영 로그에 포함하지 않는다. B는 DB 오류를 숨기지 않고 전달한다.

### 5.5 Error policy

원본 common/errors.md의 코드만 사용한다.

| HTTP | Code |
|---|---|
| 400 | BAD_REQUEST |
| 401 | INVALID_CREDENTIALS / UNAUTHORIZED |
| 403 | FORBIDDEN |
| 409 | USERNAME_EXISTS |
| 422 | VALIDATION_ERROR |
| 500 | DB_ERROR / INTERNAL_ERROR |
| 502 | AI_API_ERROR |
| 503 | AI_RATE_LIMIT |
| 504 | AI_TIMEOUT |

개별 API의 허용 오류는 원본 Path Item을 우선한다.

## 6. Roles and Responsibilities

| 담당 | 역할 및 책임 |
|---|---|
| A 프론트 | JSON 규격에 맞춘 UI, 요청·응답 및 오류 처리 |
| B 데이터베이스 + 설계 | 시스템 아키텍처, Route, DB, Business Logic 설계 주도; 내부 레코드, Repository 저장·조회, 사용자 필터 구현 |
| C 백엔드 | Router, Pydantic, 인증, 서비스 로직 구현 |
| D 총괄+로그 | 프로젝트 총괄, AI 모듈, 공통 오류, 요청 추적, 로깅, 통합·배포 |

기존 계약의 구현 책임은 변경하지 않는다. B의 추가 설계 책임은 사용자 요청을 반영한 제안으로 C/D의 기존 책임을 대체하지 않는다.

## 7. Validation Plan

| Test | Expected |
|---|---|
| 회원가입 및 사용자 이름 중복 | 정상 201, 중복 409 |
| 로그인 성공 및 실패 | 정상 쿠키 발급 / 401 |
| 비로그인·만료 세션 질문 | 401 |
| 로그인 및 로그아웃 이후 현재 사용자 조회 | 정상 사용자 / 401 |
| AI 질문·응답 | 최근 최대 5쌍과 현재 질문 전달 |
| 서로 다른 사용자의 기록 | 상호 접근 및 문맥 혼합 불가 |
| 이력 페이지네이션 | ID 내림차순, 커서 정확성 및 빈 결과 |
| AI/DB 실패 | 성공 응답 없음, 운영 로그 기록 |
| 운영 접근성 | 외부 URL 및 HTTPS, 서버 상태 확인 |
| 산출물 및 협업 | 구조도, API, ERD/테이블, 실행·배포 및 환경변수, DB 확인용 SQL/스크립트 또는 증빙, 역할, PR 병합 기록 및 팀원별 유의미한 커밋 최소 10회 |

이는 검증 계획이며 실제 서비스 테스트 완료를 뜻하지 않는다.

## 8. Comparison with v0.2

| 항목 | Baseline v0.1.1 | Extended v0.2 |
|---|---|---|
| API operations | 7 | 27 |
| 논리 테이블 | 3 | 8 |
| 대화방 | 사용자별 단일 이력 | 다중 Conversation |
| Project / Tag | 없음 | 지원 |
| Context | 사용자 기준 최근 5쌍 | 대화방 기준 최근 N쌍 |
| 관리자 설정 | 없음 | 전역 설정, 기본 N=5 |
| 구현 및 통합 범위 | 필수 기능 중심 | 관리 및 분류 기능 포함 |

두 설계는 독립적인 선택안이다. v0.1.1을 선택하면 기존 계약 파일을 그대로 사용하고 이 설계의 상세 DDL 및 정책을 팀 검토 후 구현한다. v0.2를 선택하면 API 및 Schema 변경을 합의해야 한다.

## References

- B7-1.pdf — 웹 기반 AI 챗봇 서비스 개발 프로젝트.
- [API Contract v0.1.1](https://github.com/bs7703/B7-1/tree/main/chatbot-api-contracts-main/chatbot-api-contracts) — README, 개별 API, common/rules.md, common/errors.md 및 internal 계약.
- [Amazon RDS VPC and DB subnet groups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html) — 향후 DB 서버 분리 참고.
