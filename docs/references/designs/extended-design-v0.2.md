# Extended System & Service Design — API Contract v0.2.0

- Project: Codyssey Learning Assistant
- Status: Proposed — Team Review
- Baseline: chatbot-api-contracts-v0.2.zip (README 수정본, 기존 팀 역할 유지)
- Scope: B7-1 기본 기능 + 다중 Conversation, Project, Tag, 관리자 설정
- Alternative: baseline-design-v0.1.1.md (7 API, 3 tables)를 기본 구현 및 일정·팀 역량에 따른 fallback으로 유지한다.

## 1. Scope and Requirements

B7-1의 필수 기능을 모두 포함하되, 학습 도메인에 적합한 대화방 분류와 관리 기능을 추가한다. 기존 계약을 개정하는 설계안이며, 팀 합의 전 기존 v0.1.1을 대체하지 않는다.

| 항목 | v0.2 확장 설계 |
|---|---|
| 인증 | 회원가입, 로그인, 로그아웃, 현재 사용자 및 role 확인 |
| Project | 개인별 프로젝트 CRUD, 대화방 그룹화 |
| Conversation | 다중 대화방 CRUD, 프로젝트 이동·소속 해제 |
| Chat | 대화방별 질문·응답 및 기록, 사용자 전체 기록 |
| Tag | 사용자별 태그 CRUD, 다중 연결, AND/OR 필터 |
| Context | 같은 Conversation의 최근 N개 성공 질문·응답 + 현재 질문 |
| Administration | 관리자 전역 context_window_size 설정, 기본 5 |
| Logging | 요청·AI·DB·관리자 변경 추적 |
| Out of scope | 협업 프로젝트, 중첩 Project, 파일/RAG, 코드 실행, 스트리밍, 회원 탈퇴, 비밀번호 변경 |

## 2. High-Level Architecture

```mermaid
flowchart LR
    U["Web Browser"] <-->|"HTTPS · Same Origin"| N["NGINX Web Entry"]
    N -->|"Web Assets"| FE["Frontend"]
    N -->|"/api/*"| B["FastAPI Backend"]
    subgraph MODULES["Application / Domain Modules"]
        M["Auth · Project · Conversation · Chat · Tag · Admin"]
        X["Context Builder · Policy"]
        M --> X
    end
    B --> M
    M --> R["DB Repository"]
    R --> DB[("SQLite")]
    X --> A["AI Adapter"]
    A <-->|"HTTPS"| AI["External AI API"]
    B --> L["Operational Logs"]
```

단일 FastAPI 백엔드로 배포하는 Modular Monolith 및 Layered Architecture를 기본으로 한다. Module 경계를 유지하며 Layer-first 디렉토리 구성을 우선 검토한다. NGINX는 웹 진입점이며 AI Adapter와 DB에 브라우저가 직접 접근하지 않는다.

| Layer | 책임 |
|---|---|
| Presentation | Router, Pydantic, HTTP 상태 및 JSON 응답 |
| Application | Auth, Project, Conversation, Chat, Tag, Administration Service |
| Domain | 소유권, 그룹화, 태그 관계, 삭제, 문맥 및 설정 정책 |
| Infrastructure | Repository, AI Adapter, 구체 보안 기술 연동 |
| Cross-cutting | 요청 ID, 설정, 공통 오류, 운영 로그 |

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

최신 v0.2 계약의 27개 operation을 그대로 사용한다. v0.1.1과 다른 API 및 Schema를 사용하므로 팀이 선택한 계약 버전을 기준으로 구현한다.

| 영역 | Method | Route | Request Schema | 성공 상태 / Response Schema | 인증 |
|---|---|---|---|---|---|
| auth | POST | `/api/auth/register` | RegisterRequest | 201 / RegisteredUserSuccess | Public |
| auth | POST | `/api/auth/login` | LoginRequest | 200 / UserSuccess | Public |
| auth | POST | `/api/auth/logout` | — | 200 / EmptySuccess | Required |
| auth | GET | `/api/auth/me` | — | 200 / UserSuccess | Required |
| projects | POST | `/api/projects` | ProjectCreate | 201 / ProjectSuccess | Required |
| projects | GET | `/api/projects` | — | 200 / ProjectListSuccess | Required |
| projects | GET | `/api/projects/{project_id}` | — | 200 / ProjectSuccess | Required |
| projects | PATCH | `/api/projects/{project_id}` | ProjectPatch | 200 / ProjectSuccess | Required |
| projects | DELETE | `/api/projects/{project_id}` | — | 200 / EmptySuccess | Required |
| conversations | POST | `/api/conversations` | ConversationCreate | 201 / ConversationSuccess | Required |
| conversations | GET | `/api/conversations` | — | 200 / ConversationListSuccess | Required |
| conversations | GET | `/api/conversations/{conversation_id}` | — | 200 / ConversationSuccess | Required |
| conversations | PATCH | `/api/conversations/{conversation_id}` | ConversationPatch | 200 / ConversationSuccess | Required |
| conversations | DELETE | `/api/conversations/{conversation_id}` | — | 200 / EmptySuccess | Required |
| tags | POST | `/api/tags` | TagCreate | 201 / TagSuccess | Required |
| tags | GET | `/api/tags` | — | 200 / TagListSuccess | Required |
| tags | GET | `/api/tags/{tag_id}` | — | 200 / TagSuccess | Required |
| tags | PATCH | `/api/tags/{tag_id}` | TagPatch | 200 / TagSuccess | Required |
| tags | DELETE | `/api/tags/{tag_id}` | — | 200 / EmptySuccess | Required |
| chat | POST | `/api/conversations/{conversation_id}/chats` | ChatRequest | 200 / ChatSuccess | Required |
| chat | GET | `/api/conversations/{conversation_id}/chats` | — | 200 / ChatListSuccess | Required |
| chat | GET | `/api/me/chats` | — | 200 / ChatListSuccess | Required |
| tagging | PUT | `/api/conversations/{conversation_id}/tags/{tag_id}` | — | 200 / ConversationTagSuccess | Required |
| tagging | DELETE | `/api/conversations/{conversation_id}/tags/{tag_id}` | — | 200 / EmptySuccess | Required |
| admin | GET | `/api/admin/settings` | — | 200 / SystemSettingsSuccess | Admin |
| admin | PATCH | `/api/admin/settings` | SettingsPatch | 200 / SystemSettingsSuccess | Admin |
| ops | GET | `/api/health` | — | 200 / HealthSuccess | Public |

### 3.1 Frontend Route (제안)

| Route | 기능 |
|---|---|
| /register, /login | 회원가입, 로그인 |
| /conversations | 대화방 목록 및 필터 |
| /conversations/{conversation_id} | 개별 대화방 및 AI 요청 |
| /projects/{project_id} | 프로젝트 정보 및 소속 대화방 |
| /tags | 태그 관리 |
| /history | 전체 Chat 기록 |
| /admin/settings | 관리자 설정 |

Frontend Route는 설계 제안이며 공개 HTTP API 동작과 일대일 대응할 필요는 없다.

### 3.2 Common HTTP Contract

- 동일 출처, /api prefix, JSON, snake_case, 양의 정수 ID, UTC ISO 8601(Z).
- 성공: success=true, data=결과 또는 null, error=null. 실패: success=false, data=null, error={code,message}.
- 서버 생성 X-Request-ID UUID를 모든 API 응답에 포함. 성공 Chat DB 레코드 및 운영 로그와 연계. 재시도 멱등키가 아니다.
- 로그인 시 session_id 쿠키 발급: HttpOnly, Secure(운영 HTTPS), SameSite=Lax, Path=/, Max-Age=86400. 로컬 HTTP에서만 Secure 해제. 로그아웃 시 같은 Path로 만료.
- POST/PUT/PATCH/DELETE 요청에서 허용된 Origin을 검사. 미허용 또는 누락 Origin은 403(브라우저 동일 출처 클라이언트 기준). 테스트 요청도 허용 Origin 명시.
- user_id 및 role은 서버의 세션 정보와 사용자 레코드를 사용한다. 일반 가입 입력에 role 허용하지 않는다. 관리자는 일반 사용자 소유권을 우회하지 않는다.
- 미인증/만료 401, 관리자 권한 부족 403, 리소스 미존재나 다른 사용자 소유 404.
- JSON body 없는 요청은 body를 요구하지 않는다. 알 수 없는 body 필드는 422. PATCH는 적어도 하나의 허용 필드 필요. 생략은 유지, nullable 필드의 null은 명시적 해제.
- 프로젝트·대화방·태그의 이름/제목 및 질문은 양끝 공백 제거 후 길이·비공백 검증. username과 password는 기존 계약 유지(비밀번호를 trim하지 않음).
- 목록은 id 내림차순, limit 기본 20 및 1~100, before_id 미만, limit+1, next_cursor는 추가 데이터가 있을 때 마지막 ID. 대화 UI가 시간순 표시해야 하면 가져온 페이지를 정렬.
- Project/Tag 필터에서 미소유 또는 미존재 ID는 일치하지 않는 조건으로 취급. 반복 tag_ids는 중복 불가, 최대 50. tag_match 기본 all, tag_ids 없이 명시하면 422.
- 프로젝트 삭제는 대화방 연결만 해제. Conversation 삭제는 Chat 및 태그 연결 제거. 진행 중 Chat이 있으면 409. Tag 삭제는 연결만 제거.
- 공개 응답에 비밀번호/해시/세션 토큰/AI 키 노출 금지. 원본 내부 오류도 노출 금지.
- 사용자 입력/소유권/연결·문맥 순서 같은 교차 필드 및 동적 규칙은 서버에서 검사한다.

## 4. Database Design

### 4.1 Conceptual Model

```mermaid
erDiagram
    USER ||--o{ SESSION : has
    USER ||--o{ PROJECT : owns
    USER ||--o{ CONVERSATION : owns
    USER ||--o{ TAG : owns
    PROJECT o|--o{ CONVERSATION : groups
    CONVERSATION ||--o{ CHAT : contains
    CONVERSATION ||--o{ CONVERSATION_TAG : has
    TAG ||--o{ CONVERSATION_TAG : classifies
    USER o|--o{ SYSTEM_SETTING : updates
```

### 4.2 Logical Schema

| Table | Column | Type / Constraints |
|---|---|---|
| users | id | Integer PK |
| | username | String(30), UNIQUE, NOT NULL |
| | password_hash | Text, NOT NULL |
| | role | user/admin, NOT NULL, default user |
| | created_at | UTC Timestamp, NOT NULL |
| sessions | token_hash | Text PK |
| | user_id | FK users.id, NOT NULL |
| | created_at | UTC Timestamp, NOT NULL |
| | expires_at | UTC Timestamp, NOT NULL |
| projects | id | Integer PK |
| | user_id | FK users.id, NOT NULL |
| | name | String(100), NOT NULL |
| | description | String(2000), NULLABLE |
| | created_at / updated_at | UTC Timestamp, NOT NULL |
| conversations | id | Integer PK |
| | user_id | FK users.id, NOT NULL |
| | project_id | FK projects.id, NULLABLE |
| | title | String(200), NOT NULL |
| | created_at / updated_at | UTC Timestamp, NOT NULL |
| chats | id | Integer PK |
| | conversation_id | FK conversations.id, NOT NULL |
| | question | Text, 1~2000, NOT NULL |
| | answer | Text, NOT NULL |
| | created_at | UTC Timestamp, NOT NULL |
| | request_id | UUID string, UNIQUE, NOT NULL |
| tags | id | Integer PK |
| | user_id | FK users.id, NOT NULL |
| | name | String(50), NOT NULL, UNIQUE(user_id,name) |
| | created_at / updated_at | UTC Timestamp, NOT NULL |
| conversation_tags | conversation_id / tag_id | Composite PK, FK |
| | user_id | Integer, NOT NULL, 복합 FK 소유권 |
| | created_at | UTC Timestamp, NOT NULL |
| system_settings | id | Integer PK, CHECK id=1 |
| | context_window_size | Integer, default 5, 1~50 |
| | updated_by | FK users.id, NULLABLE |
| | updated_at | UTC Timestamp, NOT NULL |

- 인증 Session과 AI Conversation은 별개 개념이다.
- Chat의 user_id는 Conversation JOIN으로 확인하고 중복 저장하지 않는다.
- Project 소속 및 Tag 연결에 동일 사용자 소유권을 복합 FK로 보장한다.
- 관리자 설정은 전역 1행이며 기본 설정 행은 초기화 단계에서 삽입한다.

### 4.3 SQLite Physical Schema (제안)

```sql
PRAGMA foreign_keys = ON;

CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT COLLATE BINARY NOT NULL UNIQUE
        CHECK (length(username) BETWEEN 3 AND 30
            AND username NOT GLOB '*[^A-Za-z0-9_]*'),
    password_hash TEXT NOT NULL,
    role TEXT NOT NULL DEFAULT 'user' CHECK (role IN ('user','admin')),
    created_at TEXT NOT NULL
);
CREATE TABLE sessions (
    token_hash TEXT NOT NULL PRIMARY KEY,
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    created_at TEXT NOT NULL,
    expires_at TEXT NOT NULL
);
CREATE TABLE projects (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    name TEXT NOT NULL CHECK (length(name) BETWEEN 1 AND 100),
    description TEXT CHECK (description IS NULL OR length(description) <= 2000),
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    UNIQUE(user_id, id)
);
CREATE TABLE conversations (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    project_id INTEGER,
    title TEXT NOT NULL CHECK (length(title) BETWEEN 1 AND 200),
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    UNIQUE(user_id, id),
    FOREIGN KEY(user_id, project_id)
        REFERENCES projects(user_id, id) ON DELETE RESTRICT
);
CREATE TABLE chats (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    conversation_id INTEGER NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
    question TEXT NOT NULL CHECK (length(question) BETWEEN 1 AND 2000),
    answer TEXT NOT NULL CHECK (length(answer) > 0),
    created_at TEXT NOT NULL,
    request_id TEXT NOT NULL UNIQUE
);
CREATE TABLE tags (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    name TEXT COLLATE BINARY NOT NULL CHECK (length(name) BETWEEN 1 AND 50),
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    UNIQUE(user_id, id),
    UNIQUE(user_id, name)
);
CREATE TABLE conversation_tags (
    conversation_id INTEGER NOT NULL,
    tag_id INTEGER NOT NULL,
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    created_at TEXT NOT NULL,
    PRIMARY KEY(conversation_id, tag_id),
    FOREIGN KEY(user_id, conversation_id)
        REFERENCES conversations(user_id,id) ON DELETE CASCADE,
    FOREIGN KEY(user_id, tag_id)
        REFERENCES tags(user_id,id) ON DELETE CASCADE
);
CREATE TABLE system_settings (
    id INTEGER PRIMARY KEY CHECK (id=1),
    context_window_size INTEGER NOT NULL DEFAULT 5 CHECK (
        typeof(context_window_size)='integer'
        AND context_window_size BETWEEN 1 AND 50
    ),
    updated_by INTEGER REFERENCES users(id) ON DELETE RESTRICT,
    updated_at TEXT NOT NULL
);
CREATE INDEX idx_sessions_user_id ON sessions(user_id);
CREATE INDEX idx_sessions_expires_at ON sessions(expires_at);
CREATE INDEX idx_conversations_user_project_id ON conversations(user_id,project_id,id);
CREATE INDEX idx_chats_conversation_id_id ON chats(conversation_id,id);
CREATE INDEX idx_conversation_tags_tag_id ON conversation_tags(tag_id,conversation_id);
-- 최초 설정 1행은 애플리케이션 DB 초기화 시 UTC timestamp를 공급해 생성.
```

- UNIQUE(user_id,id) 및 PK 기반 자동 인덱스 활용. 전체 이력 조회는 소유 Conversation JOIN 후 chats.id 내림차순.
- Project 삭제는 연결된 Conversation의 project_id를 NULL로 업데이트한 뒤 삭제해야 한다. 복합 FK에 단순 ON DELETE SET NULL을 사용하면 user_id까지 NULL이 될 수 있으므로 RESTRICT와 트랜잭션으로 처리한다.
- 태그 삭제 및 대화방 삭제의 종속 연결은 CASCADE. 사용자는 삭제 API가 없으므로 RESTRICT.
- timestamp/UUID 형식, 비공백 길이(공백 제거 후), 관리자 변경 권한은 서비스 검증도 필요하다.
- PostgreSQL의 BIGINT IDENTITY, TIMESTAMPTZ 등으로 매핑할 때 SQLite 전용 GLOB/typeof 등의 제약을 해당 DBMS용 표현으로 변환하여 검증한다.

### 4.4 Repository Interface

```python
def create_user(username, password_hash) -> UserRecord: ...
def get_user_by_username(username) -> UserRecord | None: ...
def get_user_by_id(user_id) -> UserRecord | None: ...
def create_session(user_id, token_hash, expires_at) -> SessionRecord: ...
def get_session_by_hash(token_hash) -> SessionRecord | None: ...
def delete_session(token_hash) -> bool: ...

def create_project(user_id, name, description=None) -> ProjectRecord: ...
def list_projects(user_id, limit, before_id=None) -> list[ProjectRecord]: ...
def get_project(user_id, project_id) -> ProjectRecord | None: ...
def update_project(user_id, project_id, changes) -> ProjectRecord | None: ...
def delete_project(user_id, project_id) -> bool: ...

def create_conversation(user_id, title, project_id=None) -> ConversationRecord: ...
def list_conversations(user_id, limit, before_id=None, project_id=None,
                       unassigned=False, tag_ids=(), tag_match="all") -> list[ConversationRecord]: ...
def get_conversation(user_id, conversation_id) -> ConversationRecord | None: ...
def update_conversation(user_id, conversation_id, changes) -> ConversationRecord | None: ...
def delete_conversation(user_id, conversation_id) -> bool: ...

def get_recent_chats(user_id, conversation_id, limit) -> list[ChatRecord]: ...
def get_conversation_chats(user_id, conversation_id, limit, before_id=None) -> list[ChatRecord]: ...
def get_user_chats(user_id, limit, before_id=None) -> list[ChatRecord]: ...
def save_chat(user_id, conversation_id, question, answer, request_id) -> ChatRecord: ...

def create_tag(user_id, name) -> TagRecord: ...
def list_tags(user_id, limit, before_id=None) -> list[TagRecord]: ...
def get_tag(user_id, tag_id) -> TagRecord | None: ...
def update_tag(user_id, tag_id, name) -> TagRecord | None: ...
def delete_tag(user_id, tag_id) -> bool: ...
def assign_tag(user_id, conversation_id, tag_id) -> ConversationTagRecord: ...
def remove_tag(user_id, conversation_id, tag_id) -> None: ...

def get_settings() -> SystemSettingRecord: ...
def update_settings(admin_user_id, changes) -> tuple[SystemSettingRecord, SystemSettingRecord]: ...
```

- list 함수는 요청된 limit만 반환; 서비스가 limit+1 전달하여 next_cursor 계산. get_recent_chats는 최신 N개를 선택한 뒤 오래된 순서로 반환.
- changes는 명시된 필드만 포함하여 null과 생략 구분. 대상 Project 및 Tag는 같은 사용자 소유 검증. 교차 소유 방지는 DB 제약과 서비스 검증 병행.
- 프로젝트 삭제 및 소속 연결 해제, Conversation 삭제와 종속 레코드 제거, Tag 삭제와 연결 제거, Chat 저장과 updated_at 변경은 각각 하나의 트랜잭션.
- save_chat은 커밋 후에만 반환하고 저장 직전 대화방 존재/소유권 재검증. AI 호출 중 쓰기 트랜잭션 보유 금지.
- 관계 지정은 멱등, 제거는 리소스 소유권 확인 후 연결 없어도 성공. 소유권/대상 오류는 명시적 예외.
- 설정 갱신은 이전/새 레코드를 원자적으로 반환해 로그 기록. 초기 기본값 5. 설정 행 누락은 초기화 실패로 처리.
- DBMS별 SQL/타입/이행은 Repository 내부. SQLite 외래키 활성화; 복합 FK로 같은 사용자 소유 보장. 상세 DDL은 별도 설계/검증.

## 5. Business Logic Design

### 5.1 API별 Use Cases

| 영역 | 실행 흐름 / 규칙 |
|---|---|
| Auth | 등록은 user 기본 역할, 비밀번호 해싱 저장. 로그인은 세션 해시·만료 저장, 쿠키 발급. 로그아웃은 현재 세션 삭제·쿠키 만료. me는 현재 사용자와 role 반환. |
| Project | 사용자 소유권 확인, 생성/목록/상세/부분 수정. 삭제 시 연결된 대화방 보존 및 project_id=NULL 변경 후 삭제. |
| Conversation | 생성 시 title 필수, project_id 선택. 조회는 사용자 필터 + Project/Tag 조건. 수정은 제목/소속 변경. 삭제하면 Chat 및 Tag 연결 삭제; 처리 중 AI 요청은 409. |
| Tag | 사용자별 이름 중복 검사 후 CRUD. 삭제 시 연결만 제거하고 대화방을 보존. |
| Tagging | 양 리소스 동일 사용자 소유 검증. PUT 반복은 동일 관계를 반환, DELETE는 이미 해제된 경우에도 성공. |
| Chat | 인증→소유권·질문 검증→문맥 설정 조회→최근 N개 조회→문맥 구성→AI 응답→저장 커밋. AI 실패/DB 오류는 성공 기록 미저장. |
| Administration | admin만 설정 조회/변경. context_window_size 기본 5, 제안 범위 1~50. 변경은 신규 요청부터 반영, 이전·새값과 관리자 로깅. |
| Operations | /api/health는 서버 응답 가능 여부만 검사. DB/AI readiness는 별도 기능. |

### 5.2 Authorization

```mermaid
flowchart TD
    A[Protected API] --> B{유효한 Session?}
    B -->|No| C[401]
    B -->|Yes| D{관리자 전용?}
    D -->|Yes| E{Admin?}
    E -->|No| F[403]
    E -->|Yes| G[처리]
    D -->|No| H{개별 리소스?}
    H -->|No| G
    H -->|Yes| I{본인 소유?}
    I -->|No| J[404]
    I -->|Yes| G
```

### 5.3 Conversation Filtering

GET /api/conversations는 사용자 소유 범위를 먼저 제한한다.

- project_id: 해당 Project 소속, unassigned=true: 미소속. 둘을 동시에 사용하면 422.
- tag_ids=1&tag_ids=2&tag_match=all: 두 태그 모두 포함(교집합).
- tag_ids=1&tag_ids=2&tag_match=any: 하나 이상 포함(합집합).
- Project 조건과 Tag 조건은 AND 결합. 결과 중복 금지. 미소유 또는 미존재 필터 ID는 일치하지 않는 조건.
- list API는 ID 내림차순, 기본 limit 20/최대 100, before_id 미만, 최대 limit개. next_cursor는 추가 결과가 있을 때 마지막 반환 ID, 없으면 null.

### 5.4 Chat Processing

```mermaid
sequenceDiagram
    participant F as Frontend
    participant S as Chat Service
    participant R as Repository
    participant A as AI Adapter
    F->>S: POST /api/conversations/{id}/chats
    S->>S: 인증 및 소유권·질문 검증
    S->>S: 대화방 단위 처리 권한 획득
    S->>R: get_settings()
    R-->>S: N (default 5)
    S->>R: get_recent_chats(user_id,conversation_id,N)
    R-->>S: 시간순 Chat
    S->>S: build_context + input budget
    S->>A: generate_ai_response
    alt AI 성공
        A-->>S: 답변
        S->>R: save_chat + updated_at
        alt Commit 성공
            R-->>S: ChatRecord
            S-->>F: 200 OK
        else DB 오류
            R-->>S: DB error
            S-->>F: 500
        end
    else AI 오류
        A-->>S: AI error
        S-->>F: 502 / 503 / 504
    end
    Note over S: 모든 종료 경로에서 처리 권한 해제
```

```python
def build_context(history, question, window_size, token_budget) -> list[AIMessage]: ...
def generate_ai_response(messages, request_id, user_id) -> str: ...
```

- 같은 Conversation의 성공 Chat 최대 N쌍만 읽고 시간순 user/assistant 쌍 구성, 마지막은 현재 질문.
- N은 신규 요청 시작 시 읽은 system_settings.context_window_size. 기본 5, 제안 범위 1~50. 스키마 배열 최대 101개. 예시: N=2이면 최대 5개 메시지.
- AI 제공자 입력 한도를 고려해 오래된 쌍부터 제거. 현재 질문 자체가 한도를 넘으면 검증 오류. 모델별 토큰 계산/응답 여유는 D와 C 합의. 범용 Codyssey System Prompt는 Adapter에서 별도 적용 가능하며 토큰 예산에 포함.
- [AIMessage](../schemas/AIMessage.schema.json), [AIContext](../schemas/AIContext.schema.json). 역할 교대와 N 및 토큰 한도는 서버 검증.
- AI 결과는 비공백 문자열; 오류는 AI_API_ERROR, AI_RATE_LIMIT, AI_TIMEOUT으로 매핑. 타임아웃 설정 필수.
- 동일 Conversation은 한 요청만 실행. 시작 전에 원자적 획득, 성공·실패·취소 시 반드시 해제. 진행 중 요청 시 409 CHAT_IN_PROGRESS. 삭제 또한 같은 직렬화 경계를 공유.
- 초기 단일 백엔드 프로세스를 가정할 경우 프로세스 내부 락 허용; 다중 워커/프로세스/인스턴스에서는 공유 락 등 별도 동기화 필요. 구체 구현은 팀 검토.
- AI 성공과 DB 저장 커밋 후에만 성공 반환. 재시도는 신규 요청으로 취급하므로 자동 POST 재시도 금지.


### 5.5 Transaction Boundaries

| 작업 | 원자적 처리 범위 |
|---|---|
| Project 삭제 | 연결 해제 + 삭제 |
| Conversation 삭제 | 소속 Chat 및 태그 연결 삭제(공유 직렬화 경계) |
| Tag 삭제 | 연결 제거 + Tag 삭제 |
| Chat 저장 | 소유권 재확인 + 질문/응답 INSERT + Conversation.updated_at 갱신 |
| 설정 변경 | 이전 값 읽기 + 설정 업데이트; 커밋 이후 관리자 변경 로그 |

AI 네트워크 호출 동안 DB 쓰기 트랜잭션을 보유하지 않는다. 동기화 잠금 구현은 단일 프로세스 가정부터 검토하고 다중 워커 도입 시 공유된 직렬화 수단으로 교체한다.

### 5.6 Logging

```python
def log_event(event: str, *, level: str = "INFO", request_id: str | None = None, user_id: int | None = None, **details) -> None: ...
```

| 이벤트 | 담당 | 주요 필드 |
|---|---|---|
| request_received | D | request_id, path, method |
| ai_call_start | D | request_id, user_id, conversation_id |
| ai_call_success | D | request_id, latency_ms |
| ai_call_failed / ai_timeout | D | request_id, error_code |
| db_save_success | C | request_id, user_id, conversation_id, chat_id |
| db_save_failed | C | request_id, user_id, error_code |
| settings_updated | C | request_id, admin_user_id, old_value, new_value, timestamp |
| request_completed | D | request_id, status, latency_ms |

동일 요청 UUID 사용. 실제 실행된 단계만 기록. DB 오류는 B가 호출 계층에 전달. 설정 변경 이벤트는 커밋 이후 기록; 운영 로그의 보존 및 감사 내구성은 추후 확정. 원본 비밀번호, API 키, 토큰, 질문/답변 전문과 스택 등 민감정보를 기록하지 않는다. 공개 로그 API는 추가하지 않는다.

### 5.7 Error policy

| HTTP | 코드 |
|---|---|
| 400 | BAD_REQUEST |
| 401 | UNAUTHORIZED, INVALID_CREDENTIALS |
| 403 | FORBIDDEN |
| 404 | RESOURCE_NOT_FOUND |
| 409 | USERNAME_EXISTS, TAG_EXISTS, CHAT_IN_PROGRESS |
| 422 | VALIDATION_ERROR |
| 500 | DB_ERROR, INTERNAL_ERROR |
| 502 | AI_API_ERROR |
| 503 | AI_RATE_LIMIT |
| 504 | AI_TIMEOUT |


정확한 허용 오류는 각 operation의 명세에 따른다. FastAPI 기본 validation 오류도 envelope로 변환한다. 409 CHAT_IN_PROGRESS는 해당 Conversation에서 AI 요청 처리 중임을 나타낸다. 404는 상세 리소스의 소유권 불일치에도 동일하게 적용한다. 오류 메시지는 공개 가능한 일반 안내만 반환한다.


## 6. Roles and Responsibilities

| 담당 | 역할 및 책임 |
|---|---|
| A 프론트 | JSON 규격에 맞춘 UI, 요청·응답 및 오류 처리(관리자 설정 포함) |
| B 데이터베이스 + 설계 | 시스템 아키텍처, Route, Database, Business Logic 설계 주도; 내부 레코드, Repository 저장·조회, 사용자 필터 구현 및 검증 |
| C 백엔드 | Router, Pydantic, 인증·권한 검증, 서비스 로직 구현 |
| D 총괄+로그 | 프로젝트 총괄, AI 모듈, 공통 오류, 로깅 및 요청 추적, 통합·배포 |

기존 v0.1.1의 구현 역할 유지. B의 설계 주도 역할 확대는 C의 구현 및 D의 총괄 책임을 대체하지 않는다.

## 7. Validation Plan

| Test | Expected |
|---|---|
| 기본 인증·질문·기록·예외·배포 | B7-1 필수 검증 모두 통과 |
| Project CRUD/삭제 | 소속 대화방 유지 |
| Conversation 생성/이동/삭제 | 소유권 유지, 기존 기록 보존 또는 명시적 삭제 |
| 교차 사용자 Project/Tag 연결 | DB 및 서비스에서 차단 |
| 중복 태그 지정 | 연결 1개만 존재 |
| AND/OR 검색 | 중복 없는 정확한 조회 |
| 대화방별 문맥 | 타 대화방 문맥 미포함 |
| Admin 설정 변경 | 권한 검증, 신규 요청부터 변경값 적용 |
| 동일 대화방 동시 요청/삭제 | 409 및 데이터 일관성 유지 |
| AI·DB 오류 | 성공 기록 미저장 및 오류 로깅 |
| 산출물·협업·서비스 URL | B7-1 필수 제출 및 팀원별 커밋/PR 충족 |

OpenAPI/JSON Schema의 기존 계약 자체 검증은 별도 zip 참고. 실제 서버, AI, 동시성, 배포 테스트 미수행.

## 8. Delivery Strategy and Open Decisions

v0.1.1 기본안은 B7-1 필수 기능을 우선 확보하는 선택지이다. v0.2는 팀이 기능 확장 뒤 설계/구현/검증까지 수행할 수 있을 때 선택한다. 두 버전을 동시에 무조건 구현할 필요는 없다.

- v0.1.1 → v0.2 전환 시 users.role 추가(default user), 사용자별 기본 Conversation 생성, chats.user_id를 Conversation으로 매핑, 신규 Project/Tag/관계/설정 테이블 생성.
- 기존 7개 API 중 POST /api/chat은 새 Conversation Chat 경로로 교체. 프론트 API 호출과 JSON Schema를 함께 수정. 전체 기록 /api/me/chats는 유지하되 conversation_id 추가.
- 기존 세션/Chat 및 요청 ID를 보존할지 명시적으로 확인하고, 스키마 이행 전 백업 및 검증. 이행 스크립트는 별도 작성한다.
- 버전별 계약을 혼합하지 않는다. v0.2 진행 중 기본안으로 전환해야 하는 경우 변경분의 저장/백업 및 데이터 호환성을 별도로 검토한다.
- 팀원이 예상 공수·의존성·검증 가능성을 확인한 뒤 버전 확정. 미확정 값은 아래 표준 계약의 제안/결정 항목 참조.

## 반영한 요구

- 다중 Conversation, Project 그룹화(선택 소속), Tag N:M 및 교집합/합집합 검색.
- 관리자 전역 문맥 범위 변경, 기본 5. 대화 기록은 설정 변경과 독립적으로 유지.
- 기존 API 인증/로그/응답/최근 기록 규칙 유지(대화방 단위로 확장).

## 개정 초안에서 추가로 결정한 값 — 팀 승인 필요

- context_window_size 1~50, 태그 목록 필터 최대 50, 기본 all. AI 모델 토큰 예산 및 타임아웃은 모델 확정 뒤 설정.
- Project name 100자, description 2000자/null, Conversation title 200자(생성 시 필수), Tag name 50자. 사용자명/비밀번호/질문은 기존 계약. 태그 이름 trim 후 대소문자 구분 중복 검사.
- 프로젝트 삭제는 대화방 유지, 대화방 삭제는 종속 Chat/연결 삭제, 태그 삭제는 연결만 제거.
- 모든 목록 ID 내림차순 커서; 전체 이력 /api/me/chats 유지.
- Chat POST 기존 성공 200 유지. 일반 생성 201, DELETE/관계 PUT 200. 빈 성공 data=null.
- 같은 대화방 동시 AI 요청 및 삭제 충돌 409. 단일 프로세스 락 가정은 스케일아웃 시 변경.
- 공개 회원가입은 user 고정, admin 초기 부여는 운영 절차로 처리(별도 API 미정). 사용자 삭제/비밀번호 변경 미포함.
- 기존 AI 서비스 함수 유지, 문맥 설정 및 이동에 맞춰 Repository 서명 변경.
- 프로젝트별 프롬프트/파일, RAG, 코드 실행, 스트리밍 응답은 이 버전 범위 밖.
- 사용자별 전체 기록은 Conversation JOIN으로 조회; Chat에 user_id 중복 저장하지 않는다.
- 초기 환경은 HLD의 AWS/EC2/Docker/NGINX/SQLite. PostgreSQL 이행은 상세 DB 설계 범위.


## References

- B7-1.pdf — 웹 기반 AI 챗봇 서비스 개발 프로젝트.
- [기존 API Contract v0.1.1](https://github.com/bs7703/B7-1/tree/main/chatbot-api-contracts-main/chatbot-api-contracts)
- chatbot-api-contracts-v0.2.zip — 최신 계약 및 내부 연동 명세.
