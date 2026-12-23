# Lumen API Contract — 가독성 개선 통합 명세 v0.1.1

## Abstract

Lumen Mentis(`lumen-mentis`)의 제품 Lumen에서 처음 적용할 Codyssey 학습 지원을 위해 4인 팀의 프론트엔드, FastAPI 백엔드, 데이터베이스, AI·운영 모듈 연동을 위한 기존 API 계약 v0.1.1 [1]을 기능 및 사용 흐름 중심으로 재구성한다. 7개 HTTP API, 세션 쿠키 인증, 공통 응답 및 오류, 최근 최대 5쌍의 대화 문맥, 내부 DB Repository·AI·로깅 연동을 한 문서에서 확인할 수 있도록 정리한다. 본 문서는 가독성 개선본이며 기존 계약의 기능이나 데이터 규격을 변경하지 않는다. 정적 Profile로 주제를 특화하는 설계는 기존 계약의 외부·내부 데이터 규격을 유지하는 구현 방침이다. API별 OpenAPI Path Item 및 JSON Schema 원본은 별도 스냅샷으로 제공한다. API-first의 구현 경계와 장기 Organization Repository 분리 전략은 Contract의 사용·버전 관리 방침이며, v0.1.1의 공개 HTTP 기능·세션 쿠키·동일 출처 및 내부 규격을 바꾸지 않는다.

## 목차

- [1. 문서 적용 기준](#1-문서-적용-기준)
- [2. API 전체 지도](#2-api-전체-지도)
- [3. 공통 HTTP 규칙](#3-공통-http-규칙)
- [4. 인증 API](#4-인증-api)
- [5. Chat API](#5-chat-api)
- [6. 대화 이력 API](#6-대화-이력-api)
- [7. 운영 API](#7-운영-api)
- [8. 공통 오류 처리](#8-공통-오류-처리)
- [9. 내부 연동 Contract](#9-내부-연동-contract)
- [10. 스키마 및 검증 인덱스](#10-스키마-및-검증-인덱스)
- [11. 팀별 구현 경계](#11-팀별-구현-경계)
- [12. 확인 사항 및 변경 절차](#12-확인-사항-및-변경-절차)
- [References](#references)

## 1. 문서 적용 기준

| 항목 | 기준 |
|---|---|
| 규격 버전 | v0.1.1 |
| Organization·제품 | [lumen-mentis](https://github.com/lumen-mentis) · Lumen |
| 버전 경계 | 문서 패키지 v1.6 및 첫 제품 Major Release 코드명 Australopithecus(계획)는 API Contract 버전과 별개 |
| 원본 | [원본 README](api-contracts/original/README.md), [GitHub 팀 계약](https://github.com/bs7703/B7-1/tree/main/chatbot-api-contracts-main/chatbot-api-contracts) |
| 기계 검증 진입점 | [OpenAPI 3.1 인덱스](api-contracts/original/openapi.json) |
| 주요 기술 | FastAPI + SQLite, 동일 출처 웹 API, 서버 발급 세션 |
| 계약 변경 | 없음; 기존 규격을 사람이 쉽게 읽도록 재구성 |
| Extension v0.2 | 별도 팀 합의가 필요한 제안; 이 문서의 규격 아님 |

- 본문에 나오는 ID, 날짜, 질문, 비밀번호는 요청·응답 구조를 나타내는 예시값.
- 재구성된 설명과 원본이 충돌할 경우 임의로 해석을 확정하지 않음. 원본 규격을 기준으로 담당 팀원의 검토 및 수정 PR을 요청.
- 실제 구현 및 배포 검증은 이 문서의 범위에 포함되지 않음.
- 아래 링크는 수정하지 않은 원본 파일을 참조하며, 원본의 상대 경로 참조를 유지하기 위해 스냅샷 전체 디렉토리를 보존.
- Basic의 General Profile과 Baseline의 Codyssey Profile은 같은 7개 API, 기존 요청·응답 스키마 및 3개 논리 DB 테이블을 사용. Profile에 따른 endpoint·인증/인가 규칙·필드·저장 레코드 분기를 신설하지 않음.
- v1.6의 확정 목표 운영 구조는 API-first. 서버 인터페이스를 먼저 합의하고 서로 독립적인 Web Client와 REST Backend가 같은 계약 버전으로 연동하도록 설계. 라이브러리/서비스 모듈 분리는 신규 API를 요구하지 않음.

### 1.1 명세의 기준 및 버전 고정

| 구분 | 위치/책임 | 사용 규칙 |
|---|---|---|
| 원본 v0.1.1 근거 | `lumen-mentis/documentation`의 `docs/api-contracts/original/` | 변경 금지; 출처·상대 참조·원본 스냅샷 그대로 보존 |
| 승인된 구현 계약 | 초기 임시 `chatbot-service`(전환용 예시 명칭)의 Backend 논리 영역; 분리 후 `lumen-mentis/backend` | 구현 시 원본 v0.1.1과 일치하는 승인 명세를 지정한 버전·커밋으로 관리. 승인 전 변경 금지 |
| 계약 소비자 | Frontend 논리 영역; 분리 후 `lumen-mentis/frontend` | 승인 명세 버전·커밋을 고정하여 API Client, Mock, 계약 테스트에 사용 |
| 계약 해설·추적 | `lumen-mentis/documentation`의 본 문서·관련 설계·결정 이력 | 원본 기준과 승인 명세 버전·커밋/링크 및 변경 근거 기록. 별도 경쟁 명세를 만들지 않음 |
| 구현 Library | Core, UI 논리 모듈(물리 분리 후 `lumen-mentis/core`, `lumen-mentis/ui`) | Core의 내부 함수 입력·출력과 Backend adapter, UI의 props·callback 등 각 소비자 경계 검증. 공개 HTTP 계약의 소유권은 Backend에 유지 |

Organization과 목표 Repository 명칭은 확정된 상태이나 구현용 명세 경로·커밋 값·API 개정은 미래 팀 합의 사항이다. 실제 구현 Repository의 생성 및 승인 릴리스는 확인하지 않았으며 제공된 v0.1.1 원본이 현 기준이다. 별도 물리 Repo가 아니더라도 논리적 책임은 동일하다.

## 2. API 전체 지도

API ID는 문서 내 참조를 위한 번호로, OpenAPI의 operationId 값이 아니다.

| ID | 기능 | Method | Endpoint | 인증 | 성공 | 관련 원본 |
|---|---|---|---|---|---|---|
| API-01 | 회원가입 | POST | `/api/auth/register` | 불필요 | 201 | [register](api-contracts/original/api/auth/register.md) |
| API-02 | 로그인 | POST | `/api/auth/login` | 불필요 | 200 | [login](api-contracts/original/api/auth/login.md) |
| API-03 | 로그아웃 | POST | `/api/auth/logout` | 필요 | 200 | [logout](api-contracts/original/api/auth/logout.md) |
| API-04 | 현재 사용자 | GET | `/api/auth/me` | 필요 | 200 | [me](api-contracts/original/api/auth/me.md) |
| API-05 | 질문·응답 | POST | `/api/chat` | 필요 | 200 | [send-question](api-contracts/original/api/chat/send-question.md) |
| API-06 | 내 대화 이력 | GET | `/api/me/chats` | 필요 | 200 | [list-chats](api-contracts/original/api/history/list-chats.md) |
| API-07 | 서버 응답 상태 | GET | `/api/health` | 불필요 | 200 | [health](api-contracts/original/api/ops/health.md) |

```mermaid
flowchart TD
    Visitor["비로그인"] --> Register["API-01 회원가입"]
    Register --> Login["API-02 로그인"]
    Visitor --> Login
    Login -->|"Set-Cookie"| Session["인증 세션"]
    Session --> Me["API-04 현재 사용자"]
    Session --> Chat["API-05 질문·응답"]
    Session --> History["API-06 대화 이력"]
    Session --> Logout["API-03 로그아웃"]
    Logout --> Visitor
    Visitor -.-> Health["API-07 서버 상태"]
    Session -.-> Health
```

회원가입은 세션을 발급하는 기능이 아니다. 등록 완료 이후 로그인해야 한다. `/api/health`는 인증 흐름의 필수 단계를 구성하지 않는 독립 운영 API이다.

## 3. 공통 HTTP 규칙

### 3.1 전송 규격

| 속성 | 규칙 |
|---|---|
| Origin | 프론트와 API는 동일 출처 |
| 기본 경로 | `/api` |
| Content-Type | 요청 본문 및 응답은 `application/json`; 본문 없는 요청에는 빈 JSON 객체를 요구하지 않음 |
| JSON 필드 | `snake_case` |
| 사용자 및 대화 ID | 양의 정수 |
| 생성 시각 | UTC ISO 8601 문자열, 예: `2026-12-13T06:00:00Z` |
| 인증 | 서버 발급 `session_id` 쿠키 |
| 추적 | 서버에서 생성한 UUID 형식 `X-Request-ID` 응답 헤더 |
| 요청 필드 | API별 스키마에서 지정하는 항목만 사용; `user_id`·API 키·세션 토큰을 요청 JSON에 포함하지 않음 |

실패 응답을 포함한 문서화된 모든 API 응답은 `X-Request-ID`를 갖는다. 이 값은 서버 로그와 성공 대화의 저장 레코드를 연결하기 위한 추적 ID이지, 클라이언트가 부여하는 요청 멱등키가 아니다.

### 3.2 인증 및 쿠키

| 항목 | 값 |
|---|---|
| 이름 | `session_id` |
| 발급 | 로그인 성공 응답 `Set-Cookie` |
| 저장 | 서버에는 토큰 해시와 만료 시각 저장; 토큰 원문은 쿠키로 전달 |
| HTTP 전송 | 브라우저가 쿠키를 사용; JSON 본문에 포함하지 않음 |
| 보안 속성 | `HttpOnly`, `Secure`, `SameSite=Lax` |
| 범위 | `Path=/` |
| 유효 시간 | `Max-Age=86400` (24시간) |
| 만료 | 로그아웃 시 동일 Path로 만료 및 서버 세션 삭제 |
| 로컬 예외 | HTTP 로컬 개발 환경에서만 `Secure` 해제 가능 |
| POST 요청 출처 | 서버가 Origin이 허용된 출처인지 검사 |

프론트엔드는 `session_id`를 직접 읽거나 별도 토큰 저장소에 복사할 필요가 없다. 동일 출처 HTTP 요청에 브라우저가 해당 쿠키를 전송한다. API 서버에서 인증된 사용자 ID를 결정하고 요청 처리에 활용한다. POST Origin 누락 시 정책 등 원본에 구체값이 없는 부분은 §12 확인 사항에 따름.

API-first와 Repository 분리는 운영 Origin 분리와 동일하지 않다. HTTPS 단일 공개 Origin에서 동일 경로의 Frontend 정적 자산과 `/api/*`를 제공하도록 기존 NGINX 경계를 유지할 수 있다. Frontend/Backend 로컬 개발에서도 동일 출처 프록시·경로로 통합 검증한다. Mobile/CLI/다른 Origin Client는 향후 가능성으로만 고려하며, 이 Contract가 해당 인증·배포를 보장하지 않는다. CORS 허용 범위 확대, JWT 발급 및 Origin 검사 제거 등을 현재 범위에 추가하지 않는다.

예시 헤더(운영 환경의 형식 설명용, 실제 토큰 아님):

```http
Set-Cookie: session_id=EXAMPLE_TOKEN; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=86400
X-Request-ID: 550e8400-e29b-41d4-a716-446655440000
```

### 3.3 성공·실패 응답 구조

**성공 envelope**

```json
{
  "success": true,
  "data": {
    "user_id": 1,
    "username": "hong"
  },
  "error": null
}
```

**실패 envelope**

```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "UNAUTHORIZED",
    "message": "로그인이 필요합니다."
  }
}
```

| 공통 필드 | 성공 | 실패 | 클라이언트 사용 |
|---|---|---|---|
| `success` | true | false | 성공/실패 구분 |
| `data` | API별 결과 또는 null | null | 업무 데이터 |
| `error` | null | `{code,message}` | 오류 분기 및 안내 |
| HTTP status | 200 또는 201 | 4xx 또는 5xx | HTTP 처리 결과 |

JSON Schema의 각 객체는 정의된 속성만 허용(`additionalProperties: false`). 요청 본문, 성공·오류 envelope, 공개 레코드와 내부 메시지 모두 해당 스키마를 적용한다. HTTP 상태와 JSON envelope를 일관되게 반환한다.

## 4. 인증 API

### API-01 — 회원가입

`POST /api/auth/register` · 공개 · 성공 201 Created  
협업: A ↔ C, B 사용자 저장

**Request body**

| 필드 | 타입 | 필수 | 제약 |
|---|---|---|---|
| `username` | string | 예 | 영문·숫자·밑줄, 3~30자, 대소문자 구분 |
| `password` | string | 예 | 8~128자, write-only, 비밀번호에 대한 자동 trim 금지 권장 |

```json
{
  "username": "hong",
  "password": "ExamplePassword123!"
}
```

**Response — 201**

```json
{
  "success": true,
  "data": {
    "user_id": 1,
    "username": "hong",
    "created_at": "2026-12-13T06:00:00Z"
  },
  "error": null
}
```

`data`: RegisteredUser — 양의 정수 user_id, username, UTC created_at 모두 필수. 비밀번호 또는 해시 제외.

**처리 규칙**

1. 입력 형식 및 길이 검증.
2. 비밀번호 해싱.
3. 사용자 레코드 저장.
4. 저장 성공 후 공개 사용자 정보 및 201 반환.
5. 동시 가입에서도 DB UNIQUE 제약 등으로 사용자명 중복을 차단하고 409 반환.

이 API는 로그인 세션을 발급하지 않는다.

| 가능한 실패 상태 | 코드 |
|---|---|
| 400 | BAD_REQUEST |
| 403 | FORBIDDEN |
| 409 | USERNAME_EXISTS |
| 422 | VALIDATION_ERROR |
| 500 | DB_ERROR / INTERNAL_ERROR |

원본: [API 문서](api-contracts/original/api/auth/register.md) · [Path Item](api-contracts/original/api/auth/register.openapi.json) · [RegisterRequest](api-contracts/original/schemas/auth/register-request.schema.json) · [RegisterSuccess](api-contracts/original/schemas/auth/register-success.schema.json)

### API-02 — 로그인

`POST /api/auth/login` · 공개 · 성공 200 OK  
협업: A ↔ C, B 사용자·세션

**Request body**

회원가입과 동일한 사용자명 및 비밀번호 입력 규격. 두 필드 모두 필수.

```json
{
  "username": "hong",
  "password": "ExamplePassword123!"
}
```

**Response — 200**

```json
{
  "success": true,
  "data": {
    "user_id": 1,
    "username": "hong"
  },
  "error": null
}
```

- 성공 응답 헤더에 `Set-Cookie`로 세션 쿠키 발급.
- `data`: User — user_id 및 username만 포함.

**처리 규칙**

사용자 조회 → 비밀번호 검증 → 랜덤 세션 토큰 생성 → 해시 및 만료 시각 저장 → 쿠키 발급. 아이디 또는 비밀번호 불일치 시 동일한 401 `INVALID_CREDENTIALS` 제공. 본문에 토큰·비밀번호·해시를 포함하지 않음.

| 가능한 실패 상태 | 코드 |
|---|---|
| 400 | BAD_REQUEST |
| 401 | INVALID_CREDENTIALS |
| 403 | FORBIDDEN |
| 422 | VALIDATION_ERROR |
| 500 | DB_ERROR / INTERNAL_ERROR |

원본: [API 문서](api-contracts/original/api/auth/login.md) · [Path Item](api-contracts/original/api/auth/login.openapi.json) · [LoginRequest](api-contracts/original/schemas/auth/login-request.schema.json) · [UserSuccess](api-contracts/original/schemas/auth/user-success.schema.json)

### API-03 — 로그아웃

`POST /api/auth/logout` · 인증 필요 · 성공 200 OK  
협업: A ↔ C, B 세션 삭제

**Request:** 본문 없음. 인증 쿠키 사용. POST Origin 검사 적용.

**Response — 200**

```json
{
  "success": true,
  "data": null,
  "error": null
}
```

인증 세션 확인 → DB 세션 삭제 → 동일 Path의 세션 쿠키 만료(`Set-Cookie`) → 성공 반환.

| 가능한 실패 상태 | 코드 |
|---|---|
| 401 | UNAUTHORIZED |
| 403 | FORBIDDEN |
| 500 | DB_ERROR / INTERNAL_ERROR |

원본: [API 문서](api-contracts/original/api/auth/logout.md) · [Path Item](api-contracts/original/api/auth/logout.openapi.json) · [LogoutSuccess](api-contracts/original/schemas/auth/logout-success.schema.json)

### API-04 — 현재 사용자 확인

`GET /api/auth/me` · 인증 필요 · 성공 200 OK  
협업: A ↔ C, B 세션·사용자

**Request:** 본문 없음, 인증 쿠키 사용.

**Response — 200**

```json
{
  "success": true,
  "data": {
    "user_id": 1,
    "username": "hong"
  },
  "error": null
}
```

새로고침 또는 페이지 접근 시 로그인 상태 확인용. 쿠키 확인 → 토큰 해시 조회 → 만료 검증 → 사용자 정보 조회. 미인증 또는 만료된 세션은 401.

| 가능한 실패 상태 | 코드 |
|---|---|
| 401 | UNAUTHORIZED |
| 500 | DB_ERROR / INTERNAL_ERROR |

원본: [API 문서](api-contracts/original/api/auth/me.md) · [Path Item](api-contracts/original/api/auth/me.openapi.json) · [UserSuccess](api-contracts/original/schemas/auth/user-success.schema.json)

## 5. Chat API

### API-05 — AI 질문 및 응답

`POST /api/chat` · 인증 필요 · 성공 200 OK  
협업: A ↔ C, B 대화 저장·조회, D AI·로그

**Request body**

| 필드 | 타입 | 필수 | 제약 |
|---|---|---|---|
| `question` | string | 예 | 양끝 공백 제거 후 1~2000자, 공백만 있으면 422 |

Codyssey 매니저·튜터는 AI의 응답 방식이다. 역할 안내 UI를 제공하더라도 관점 지정은 사용자 질문 문자열에 포함하며 별도의 `role`, `profile`, `system_prompt` 필드나 endpoint를 추가하지 않는다.

```json
{
  "question": "FastAPI가 무엇인가요?"
}
```

**Response — 200**

```json
{
  "success": true,
  "data": {
    "chat_id": 101,
    "question": "FastAPI가 무엇인가요?",
    "answer": "Python 기반 웹 API 프레임워크입니다.",
    "created_at": "2026-12-13T06:30:00Z"
  },
  "error": null
}
```

| `data` 필드 | 타입 | 필수 및 제약 |
|---|---|---|
| `chat_id` | integer | 필수, 양의 정수 |
| `question` | string | 필수, 1~2000자 |
| `answer` | string | 필수, 길이 1 이상 |
| `created_at` | string | 필수, UTC ISO 8601 날짜·시각 |

**처리 흐름**

```mermaid
sequenceDiagram
    participant F as Frontend (A)
    participant C as Backend (C)
    participant B as Repository (B)
    participant D as AI Module (D)
    F->>C: POST /api/chat + 세션 쿠키
    C->>C: 인증 + trim 및 유효성 검사
    C->>B: get_recent_chats(user_id,5)
    B-->>C: 성공 대화 (오래된 순)
    C->>C: build_context(history,question)
    C->>D: generate_ai_response(messages,request_id,user_id)
    alt AI 응답 성공
        D-->>C: answer
        C->>B: save_chat(user_id,question,answer,request_id)
        alt DB 커밋 성공
            B-->>C: ChatRecord
            C-->>F: 200, 성공 envelope
        else DB 저장 실패
            B-->>C: DB 오류
            C-->>F: 500, 실패 envelope
        end
    else AI 호출 실패
        D-->>C: AI 예외
        C-->>F: 502 / 503 / 504, 실패 envelope
    end
```

- 서버가 인증된 사용자 ID를 이용해 최근 성공 대화 최대 5쌍 조회.
- 최근 대화는 오래된 순서부터 user/assistant의 쌍으로 구성하고 현재 질문을 마지막에 추가.
- AI 결과와 질문을 동일 대화 레코드로 DB에 커밋한 후에만 200 반환.
- AI 실패는 성공 대화 레코드로 저장하지 않으며, DB 저장 실패 시에도 성공을 반환하지 않음.
- 요청 로그와 저장된 대화를 연결하는 동일 request_id 기록.

| 가능한 실패 상태 | 코드 |
|---|---|
| 400 | BAD_REQUEST |
| 401 | UNAUTHORIZED |
| 403 | FORBIDDEN |
| 422 | VALIDATION_ERROR |
| 500 | DB_ERROR / INTERNAL_ERROR |
| 502 | AI_API_ERROR |
| 503 | AI_RATE_LIMIT |
| 504 | AI_TIMEOUT |

원본: [API 문서](api-contracts/original/api/chat/send-question.md) · [Path Item](api-contracts/original/api/chat/send-question.openapi.json) · [ChatRequest](api-contracts/original/schemas/chat/chat-request.schema.json) · [ChatSuccess](api-contracts/original/schemas/chat/chat-success.schema.json)

## 6. 대화 이력 API

### API-06 — 내 대화 기록 조회

`GET /api/me/chats` · 인증 필요 · 성공 200 OK  
협업: A ↔ C, B 사용자별 조회

**Request:** 본문 없음. 쿼리 파라미터 사용.

| 파라미터 | 타입 | 필수 | 의미 |
|---|---|---|---|
| `limit` | integer | 아니오 | 1~100, 기본 20 |
| `before_id` | integer | 아니오 | 양의 정수, 이 ID 미만의 대화 검색 |

```http
GET /api/me/chats?limit=20&before_id=101
```

**Response — 200 (초기 조회의 예)**

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "chat_id": 101,
        "question": "FastAPI가 무엇인가요?",
        "answer": "Python 기반 웹 API 프레임워크입니다.",
        "created_at": "2026-12-13T06:30:00Z"
      }
    ],
    "next_cursor": null
  },
  "error": null
}
```

| `data` 필드 | 타입 | 필수 | 의미 |
|---|---|---|---|
| `items` | array of Chat | 예 | 인증된 사용자 이력, 최대 100개 (요청 limit 이내) |
| `next_cursor` | integer 또는 null | 예 | 추가 결과 존재 시 현재 페이지 마지막 ID; 더 없으면 null |

**커서 사용 예시(가상 데이터)**

| 요청 | 반환 chat_id | next_cursor |
|---|---|---|
| `GET /api/me/chats?limit=2` | 105, 103 | 103 |
| `GET /api/me/chats?limit=2&before_id=103` | 101, 97 | null |

서버 내부적으로 인증된 user_id를 먼저 필터링하고 ID 내림차순 정렬 및 `id < before_id` 조건을 적용한다. limit+1 조회 등으로 추가 기록 존재 여부를 판단하되 최대 limit개만 반환한다. `before_id`는 페이지 경계이며 다른 사용자에게 소유권을 부여하지 않는다.

기록이 없는 경우에도 성공 응답이다.

```json
{
  "success": true,
  "data": {
    "items": [],
    "next_cursor": null
  },
  "error": null
}
```

| 가능한 실패 상태 | 코드 |
|---|---|
| 401 | UNAUTHORIZED |
| 422 | VALIDATION_ERROR |
| 500 | DB_ERROR / INTERNAL_ERROR |

원본: [API 문서](api-contracts/original/api/history/list-chats.md) · [Path Item](api-contracts/original/api/history/list-chats.openapi.json) · [ChatHistoryQuery](api-contracts/original/schemas/history/chat-history-query.schema.json) · [ChatHistorySuccess](api-contracts/original/schemas/history/chat-history-success.schema.json).

ChatHistoryQuery는 HTTP 쿼리를 정수로 파싱한 이후의 내부 검증 표현이며 GET 요청 JSON 본문 규격이 아니다.

## 7. 운영 API

### API-07 — 서버 상태 확인

`GET /api/health` · 공개 · 성공 200 OK  
협업: D 운영, C 라우터

**Request:** 본문 없음.

**Response — 200**

```json
{
  "success": true,
  "data": {
    "status": "ok"
  },
  "error": null
}
```

`status`는 문자열 `ok`로 고정. 서버가 응답할 수 있음을 확인하며 AI API와 DB까지 정상임을 보장하는 readiness 검사 아님.

| 가능한 실패 상태 | 코드 |
|---|---|
| 500 | DB_ERROR / INTERNAL_ERROR |

원본: [API 문서](api-contracts/original/api/ops/health.md) · [Path Item](api-contracts/original/api/ops/health.openapi.json) · [HealthSuccess](api-contracts/original/schemas/ops/health-success.schema.json)

## 8. 공통 오류 처리

### 8.1 오류 코드 목록

| HTTP 상태 | code | 발생 조건 | UI 안내 방향(제안) |
|---|---|---|---|
| 400 Bad Request | BAD_REQUEST | 기타 잘못된 요청 | 요청 내용 확인 |
| 401 Unauthorized | INVALID_CREDENTIALS | 로그인 정보 불일치 | 사용자명·비밀번호 확인 |
| 401 Unauthorized | UNAUTHORIZED | 미인증·만료 세션 | 로그인 요청 |
| 403 Forbidden | FORBIDDEN | 요청 출처 또는 권한 불허 | 새로고침·접근 출처 확인 |
| 409 Conflict | USERNAME_EXISTS | 사용자명 중복 | 다른 사용자명 입력 |
| 422 Unprocessable Content | VALIDATION_ERROR | 필수 필드·형식·길이 검증 실패 | 입력 규격 안내 |
| 500 Internal Server Error | DB_ERROR | DB 저장·조회 실패 | 데이터 처리 오류 안내 |
| 500 Internal Server Error | INTERNAL_ERROR | 예상하지 못한 서버 오류 | 오류 및 추적 ID 안내 |
| 502 Bad Gateway | AI_API_ERROR | 외부 AI 호출 또는 응답 형식 오류 | AI 오류 안내 |
| 503 Service Unavailable | AI_RATE_LIMIT | 외부 AI 사용량 제한 | 잠시 후 수동 재시도 |
| 504 Gateway Timeout | AI_TIMEOUT | AI 응답 시간 초과 | 타임아웃 안내 및 수동 재시도 |

**공통 계약**

- FastAPI 기본 검증 오류는 공통 오류 JSON 형식으로 변환.
- `error.code`는 UI 분기용, `error.message`는 사용자 안내용. 메시지 문구 자체의 완전 일치를 가정하지 않음.
- 외부 API 원본 오류, 스택 트레이스, 비밀번호, 해시 또는 키 노출 금지.
- 개별 API가 반환할 수 있는 상태와 오류 코드는 위 목록 전부가 아님. 해당 API Path Item 우선.

**AI 타임아웃 응답 예시**

```http
HTTP/1.1 504 Gateway Timeout
Content-Type: application/json
X-Request-ID: 550e8400-e29b-41d4-a716-446655440000
```

```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "AI_TIMEOUT",
    "message": "AI 응답 시간이 초과되었습니다."
  }
}
```

### 8.2 API별 상태 요약

| ID | 성공 | 허용 실패 상태 |
|---|---|---|
| API-01 | 201 | 400, 403, 409, 422, 500 |
| API-02 | 200 | 400, 401, 403, 422, 500 |
| API-03 | 200 | 401, 403, 500 |
| API-04 | 200 | 401, 500 |
| API-05 | 200 | 400, 401, 403, 422, 500, 502, 503, 504 |
| API-06 | 200 | 401, 422, 500 |
| API-07 | 200 | 500 |

같은 HTTP 401이라도 로그인 실패(INVALID_CREDENTIALS)와 보호 API 미인증(UNAUTHORIZED)은 다른 원인이다. 모든 원본 Path Item은 500 응답에 DB_ERROR와 INTERNAL_ERROR를 정의하고 있으나 health는 DB 상태를 보증하지 않는다.

원본: [공통 오류](api-contracts/original/common/errors.md) · [Error](api-contracts/original/schemas/common/error.schema.json) · [ErrorResponse](api-contracts/original/schemas/common/error-response.schema.json)

## 9. 내부 연동 Contract

내부 연동은 HTTP 엔드포인트가 아니다. Python 함수의 입력·출력과 처리 책임을 정의한다. `backend` 내부 Service가 인증·DB Repository·상태와 오류 처리를 소유하며 범용 AI·문맥 처리를 Core 모듈/Library를 통해 실행한다. 기존 내부 호출 규격과 데이터 형식은 Backend adapter 경계에서 보존하며, Library 추출을 이유로 새 HTTP endpoint, 내부 프로세스 간 네트워크 호출, 추가 DB 스키마 또는 민감정보 노출을 요구하지 않는다. UI Library는 내부 AI/DB 계약의 소비자가 아니며 Frontend App이 승인 공개 HTTP 계약을 사용한다.

### 9.1 DB Repository (B ↔ C)

| Record | 내부 필드 | 공개 응답 변환 |
|---|---|---|
| UserRecord | `id, username, password_hash, created_at` | id → user_id; 해시 제외; 등록 성공만 created_at 포함 |
| SessionRecord | `token_hash, user_id, created_at, expires_at` | 공개 JSON으로 반환하지 않음 |
| ChatRecord | `id, user_id, question, answer, created_at, request_id` | id → chat_id, 공개 응답에는 내부 추적 ID 및 user_id 미포함 |

**사용자**

```python
def create_user(username: str, password_hash: str) -> UserRecord: ...
def get_user_by_username(username: str) -> UserRecord | None: ...
def get_user_by_id(user_id: int) -> UserRecord | None: ...
```

**세션**

```python
def create_session(user_id: int, token_hash: str, expires_at: str) -> SessionRecord: ...
def get_session_by_hash(token_hash: str) -> SessionRecord | None: ...
def delete_session(token_hash: str) -> bool: ...
```

**대화**

```python
def get_recent_chats(user_id: int, limit: int = 5) -> list[ChatRecord]: ...
def get_user_chats(user_id: int, limit: int = 20, before_id: int | None = None) -> list[ChatRecord]: ...
def save_chat(user_id: int, question: str, answer: str, request_id: str) -> ChatRecord: ...
```

| 함수 그룹 | 서버 규칙 |
|---|---|
| create_user | DB 저장 커밋 후 성공; 중복 사용자명 오류 전달 |
| get_user_by_* | 사용자 없음과 DB 장애 구분 |
| create/get/delete_session | 토큰 해시 기준; 세션 만료 검증은 C 인증 처리 |
| get_recent_chats | 같은 사용자 최근 성공 기록을 오래된 순서로 반환 |
| get_user_chats | 같은 사용자 기록 최신순; 커서 및 limit 처리에 사용 |
| save_chat | 대화 저장 커밋 이후 레코드 반환, request_id 유지 |

SQL 및 DB 연결은 B 담당; 인증·공개 응답 변환은 C 담당. 가독성 개선본에는 신규 Repository 함수나 구현체를 추가하지 않는다.

원본: [Repository 연동 계약](api-contracts/original/internal/repository.md)

### 9.2 AI 문맥 (C ↔ D)

활성 대화방별 문맥이 아니라 인증된 사용자별 단일 문맥을 사용한다.

| 담당 | 함수·책임 |
|---|---|
| C 백엔드 | `build_context(history, question)` → AI 메시지 배열 생성 |
| D AI 모듈 | `generate_ai_response(messages, request_id, user_id) -> str` → 제공자 API 호출·응답 변환, 실패 시 공통 AI 예외 |
| B DB | `get_recent_chats(user_id, 5)` 및 `save_chat(...)` 호출에 필요한 레코드 계약 제공 |

**내부 AIContext 예시 (성공 기록 1쌍)**

```json
[
  {
    "role": "user",
    "content": "FastAPI가 뭐야?"
  },
  {
    "role": "assistant",
    "content": "Python 웹 API 프레임워크야."
  },
  {
    "role": "user",
    "content": "내가 방금 뭘 물어봤지?"
  }
]
```

| 확인 사항 | 제약 |
|---|---|
| 메시지 역할 | `user` 또는 `assistant` |
| 메시지 내용 | 길이 1 이상의 문자열 |
| 성공 대화 수 | 최대 5 Q/A쌍 |
| 배열 크기 | 1~11; 업무 규칙상 1, 3, 5, 7, 9, 11 |
| 순서 | 오래된 성공 대화부터 user → assistant 쌍 교대, 마지막은 현재 user 질문 |
| 데이터 범위 | 서버 인증 사용자 기준 |

교대 순서, 마지막 역할, 현재 질문 일치 및 소유권은 JSON Schema의 배열 구조 검증 외에 서비스가 확인한다. 실제 제공자 API의 전용 요청 형식은 D가 변환한다.

**설정 기반 특화 — 구현 방침(Contract 외부)**

- `build_context(history, question)` 및 `generate_ai_response(messages, request_id, user_id)`의 기존 호출 규격과 내부 AIContext 배열을 변경하지 않음.
- Backend composition root는 시작 시 허용된 `CHATBOT_PROFILE=general|codyssey`에 해당하는 배포당 하나의 정적 Profile을 선택하고 Core의 일반 로더로 검증·로드한 정책을 주입. 구체적인 파일 구조는 [기획서 §3.4](01-planning.md#34-제품-단계-및-설정-기반-특화) 및 [시스템 설계](03-system-design.md)를 참조.
- D AI Adapter가 제공자 요청을 구성할 때 로드된 System Prompt 및 응답 지침을 제공자 형식에 맞춰 신뢰된 시스템 지시 영역으로 별도 적용. 원본 내부 AIContext에 새로운 `system` role이나 Manager/Tutor용 role을 추가하지 않음. 사용자 질문·기존 이력을 시스템 지침으로 승격하지 않음.
- Codyssey의 매니저/튜터 지침은 동일한 기존 AI 호출 내에서 적용되는 응답 정책으로서, 의도 분석용 추가 분류기 호출이나 추가 요청 필드를 요구하지 않음. 역할 관련 프롬프트의 서버 전용 파일 및 구성 주입은 Backend, 일반 로딩·정책 조립 및 제공자용 변환은 Core와 Adapter 구현 책임에 해당하며 계약을 수정하지 않음.
- 어느 Profile에서나 Baseline의 최근 성공 최대 5쌍·현재 질문 순서·인증 사용자 격리를 그대로 준수. `default_window` 같은 정적 파일 값으로 계약의 최대 5쌍을 변경하지 않음; 승인된 Extension에서만 관리자 전역 N 정책이 기본값을 재정의.
- Profile 파일 및 프롬프트 원문을 클라이언트에 제공하지 않음. 표시 명칭·설명·예시 질문 등 허용된 공개 UI 필드는 빌드·배포 정적 자산으로 분리하며 새로운 API를 만들지 않음. 시작 시 설정 오류·필수 파일 누락 또는 허용 범위 밖 선택은 서버 기동 실패로 처리하며 새로운 공개 오류 응답이나 상태 코드를 정의하지 않음.

원본: [AI 문맥 계약](api-contracts/original/internal/ai-context.md) · [AIMessage](api-contracts/original/schemas/internal/ai/ai-message.schema.json) · [AIContext](api-contracts/original/schemas/internal/ai/ai-context.schema.json)

### 9.3 운영 로깅 (C ↔ D, B 협력)

```python
def log_event(
    event: str,
    *,
    level: str = "INFO",
    request_id: str | None = None,
    user_id: int | None = None,
    **details
) -> None: ...
```

| 이벤트 이름 | 담당 | 주요 필드 |
|---|---|---|
| request_received | D | request_id, path, method |
| ai_call_start | D | request_id, user_id |
| ai_call_success | D | request_id, latency_ms |
| ai_call_failed / ai_timeout | D | request_id, error_code |
| db_save_success | C | request_id, user_id, chat_id |
| db_save_failed | C | request_id, user_id, error_code |
| request_completed | D | request_id, status, latency_ms |

정상 요청의 로그 흐름:

```text
request_received → ai_call_start → ai_call_success → db_save_success → request_completed
```

AI 타임아웃 시(저장 단계 미실행):

```text
request_received → ai_call_start → ai_timeout → request_completed
```

- 같은 요청에서 동일 UUID 사용. 성공 ChatRecord에도 request_id 저장.
- 인증 전 request_received에 user_id가 없을 수 있음.
- 실행하지 않은 단계의 성공·실패 이벤트를 생성하지 않음.
- 비밀번호, API 키, 원본 세션 토큰, 질문·답변 전문, 내부 오류 응답 전문, 서버 Profile 및 프롬프트 원문 제외.
- 로깅 형식은 팀 선택. 별도 공개 로그 API 신설 금지.

원본: [로깅 계약](api-contracts/original/internal/logging.md)

## 10. 스키마 및 검증 인덱스

| 목적 | 원본 JSON Schema (Draft 2020-12) |
|---|---|
| 회원가입 요청 | [RegisterRequest](api-contracts/original/schemas/auth/register-request.schema.json) |
| 로그인 요청 | [LoginRequest](api-contracts/original/schemas/auth/login-request.schema.json) |
| 사용자 공개 데이터 | [User](api-contracts/original/schemas/auth/user.schema.json) |
| 등록 사용자 공개 데이터 | [RegisteredUser](api-contracts/original/schemas/auth/registered-user.schema.json) |
| 등록 성공 | [RegisterSuccess](api-contracts/original/schemas/auth/register-success.schema.json) |
| 로그인·현재 사용자 성공 | [UserSuccess](api-contracts/original/schemas/auth/user-success.schema.json) |
| 로그아웃 성공 | [LogoutSuccess](api-contracts/original/schemas/auth/logout-success.schema.json) |
| 질문 요청 | [ChatRequest](api-contracts/original/schemas/chat/chat-request.schema.json) |
| 대화 공개 데이터 | [Chat](api-contracts/original/schemas/chat/chat.schema.json) |
| 질문 성공 | [ChatSuccess](api-contracts/original/schemas/chat/chat-success.schema.json) |
| 이력 데이터 | [ChatHistory](api-contracts/original/schemas/history/chat-history.schema.json) |
| 이력 조회 성공 | [ChatHistorySuccess](api-contracts/original/schemas/history/chat-history-success.schema.json) |
| 이력 쿼리 파싱 이후 검증 | [ChatHistoryQuery](api-contracts/original/schemas/history/chat-history-query.schema.json) |
| Health 데이터 | [Health](api-contracts/original/schemas/ops/health.schema.json) |
| Health 성공 | [HealthSuccess](api-contracts/original/schemas/ops/health-success.schema.json) |
| 오류 정보 | [Error](api-contracts/original/schemas/common/error.schema.json) |
| 공통 실패 | [ErrorResponse](api-contracts/original/schemas/common/error-response.schema.json) |
| 내부 AI 개별 메시지 | [AIMessage](api-contracts/original/schemas/internal/ai/ai-message.schema.json) |
| 내부 AI 전체 배열 | [AIContext](api-contracts/original/schemas/internal/ai/ai-context.schema.json) |

[OpenAPI 인덱스](api-contracts/original/openapi.json)는 7개 HTTP API Path Item을 상대 경로 `$ref`로 연결하며 각 Path Item은 요청·응답 스키마 및 예시를 참조한다. OpenAPI 3.1과 외부 `$ref`를 지원하는 도구에서 전체 폴더를 함께 사용한다. 단일 파일만 허용하는 도구는 별도 bundling 필요.

| 검증 기준 | JSON Schema | 서버/통합 테스트 |
|---|---|---|
| 필드 타입·범위·필수 여부 | 확인 | 확인 |
| 정확한 상태별 오류 code | Path Item 확인 | 확인 |
| 인증 세션 만료 여부 | 불가 | 필수 |
| 사용자 데이터 격리 | 불가 | 필수 |
| DB UNIQUE/FK 및 커밋 | 불가 | 필수 |
| AI 문맥 교대·순서 및 현재 질문 | 일부(배열 및 항목) | 필수 |
| Profile 교체 후 API 규격·인증/소유권·최대 5쌍 유지 | 기존 스키마 동일 | General·Codyssey에서 동일 계약 테스트 실행 |
| Provider 전용 System Prompt 적용·설정 실패 시작·서버 파일 미노출 | 불가(계약 외부) | 필수 |
| Frontend Mock·실 API의 승인된 같은 명세 버전 사용 | OpenAPI/Schema 고정 참조 | 계약 테스트 및 E2E 필수 |
| Core/UI Library 분리 전후 API·인증·Profile 동작 유지 | 공개 스키마 동일 | 해당 분리 승인 시 의존성·통합·릴리스 조합 검증 |
| 커서 및 limit의 의미·정렬 | 일부(형식) | 필수 |
| 타임아웃·로깅·배포 | 불가 | 필수 |

원본 README는 19개 스키마의 메타스키마 검사, 44개 요청·응답 예시 검증, 8개 주요 입력/문맥 사례 확인을 기록하고 있다. 이는 원본 저자의 검증 기록이며 실제 FastAPI 서버·DB·배포 검증을 의미하지 않는다.

## 11. 팀별 구현 경계

| 담당 | 계약에 따른 작업 | 연결되는 주요 API/내부 명세 |
|---|---|---|
| A 프론트 | Frontend API Client의 JSON 규격 반영, 계약 Mock, 인증 상태 및 공개 Profile 자산, 범용 UI Component 분리 | auth/chat/history |
| B DB | 내부 레코드, 사용자·세션·대화 저장 및 조회, 사용자 필터 | Repository 및 관련 공개 스키마 |
| C 백엔드 | Router, Pydantic, 인증, Service 및 응답 변환, 승인된 구현 명세·버전 소유 | 전 API, 공통 HTTP·오류, 내부 DB/AI |
| D 총괄+로그 | Core AI 모듈·일반 Profile 로딩, Backend 공통 오류 및 요청 ID·로깅·Profile 구성 주입, 통합·배포 및 릴리스 조합 | health, AIContext, logging; 구현 방침(§9.2) |

B의 프로젝트 설계 주도는 별도 기획·설계 제안 책임이며 원본의 구현 분담을 대체하지 않는다.

## 12. 확인 사항 및 변경 절차

### 12.1 세부 해석 또는 보완이 필요한 사항

원본에서 직접 확정되지 않은 세부 정책은 합의 전 규범적인 동작으로 선언하지 않는다.

| 확인 사항 | 원본의 상태 | 제안(승인 필요) |
|---|---|---|
| Origin 누락 | POST의 허용 Origin 검사만 명시 | 동일 출처 허용 목록 및 누락 시 403 여부 명시. 브라우저 외 테스트의 Origin 포함 규칙 문서화 |
| 오류 분기 | 400/422 정의, 모든 구체적 파싱 실패 기준은 미정 | 문법 불량 JSON/잘못된 요청과 필드 검증 실패의 분류 테스트 합의 |
| 공백과 답변 검증 | 질문 trim 명시, password는 길이 조건, answer는 minLength=1 | 비밀번호 문자열 원형 검사, 공백뿐인 AI 응답은 사용 불가 처리할지 결정 |
| 미확인 쿼리 파라미터 | ChatHistoryQuery는 내부 표현에 추가 필드 불허 | 알려지지 않은 HTTP query key 거부 여부 및 중복 query 값 처리 정책 결정 |
| 문맥 제한 | 최근 성공 최대 5쌍 | 모델 토큰 예산 부족 시 처리 방식, 현재 질문 제한 및 System Prompt 토큰 비용 합의 |
| 동시 Chat 요청 | v0.1.1에 충돌 오류·락 규격 없음 | 중복 전송 방지 및 서버 동시 요청 순서의 일관성을 설계. 임의의 공개 오류 추가 금지 |
| 자동 재시도 | 요청 UUID는 추적용, 별도 멱등키 없음 | 클라이언트의 자동 POST 재시도 금지 제안. 전송 장애 시 저장 여부 확인 후 수동 재시도 |
| health 500 | Path Item에 DB_ERROR 허용, 본문 문서상 DB 확인이 목적 아님 | readiness로 오인하지 않도록 구분; 필요하면 추후 운영 점검 계약 별도 검토 |
| 보안·프라이버시 | 쿠키·Origin·민감정보 관리 원칙 정의 | 해싱 알고리즘, 토큰 엔트로피, 세션 정리, 로그 보존, AI 제공자 데이터 정책 등 세부 운영안 합의 |

### 12.2 규격 변경 절차

1. 변경 Issue에 현 버전, 변경 배경·대상 API, 예시, 데이터·보안·호환성 영향과 수용 테스트 및 관련 Repository 기록.
2. A/B/C/D 담당자 4인 합의 후 계약 개정 PR 준비. 원본 v0.1.1 스냅샷은 변경하지 않으며 승인 전 구현에 가정한 변경 적용 금지.
3. Backend 계약 PR의 Path Item·JSON Schema·예시·테스트를 함께 갱신. 초기 Monorepo라면 소비자와 관련 설계를 동일 PR 또는 연결 PR로 반영하고, 분리된 이후에는 Frontend API Client·Mock/계약 테스트 PR, documentation 설계/참조 PR, 필요시 Core/UI PR을 계약 PR에 연결.
4. 상대 참조, 성공·실패 예시, 명세 변경 diff 및 기존 버전/신규 버전의 구현 호환성 검증. Frontend와 Backend가 실제 통합 검증한 명세·구성 버전 및 커밋을 고정하고 연결 PR 상태·CI·배포 및 롤백 순서를 확인. 물리 Repo 분리는 API 버전 변경 사유가 아님.
5. 사람이 검토·승인 후 병합하며 버전 및 변경 이력과 문서의 명세 참조를 갱신. 호환 불가 조합의 배포 금지. AI 에이전트가 직접 Merge하지 않음.

### 12.3 Extension v0.2 안내 (비규범)

첨부된 확장 설계안에는 27개 operation, 8개 논리 DB 테이블, 복수 Conversation, Project, Tag, 관리자 컨텍스트 설정이 제안되어 있다 [3]. Conversation·Project·Tag와 관리자 설정은 주제 독립적인 기능으로 구현하며, 기존 정적 Profile 운영을 그대로 적용하는 것이 기획 방침이다. 기존 사용자별 `POST /api/chat`을 대화방별 경로로 교체하고 인증 응답과 Chat 응답 구조를 확장하므로 v0.1.1의 단순 추가 변경으로 처리할 수 없다.

현재 GitHub 원본 v0.1.1 계약과 별도 버전으로 관리한다. 팀 합의 전 신규 endpoint, role 필드 및 새로운 오류 코드가 v0.1.1에 존재한다고 가정하지 않는다. 구체적인 확장 규격은 팀이 제공·승인한 v0.2 OpenAPI 및 스키마가 확보된 이후 확정한다. Profile 변경에 따른 별도 API, DB 컬럼, RAG·자동 미션 데이터 수집은 이 변경의 대상이 아니다. 서로 다른 주제로 배포할 때는 문맥·데이터가 섞이지 않도록 독립 DB 또는 검증·승인된 데이터 이행을 계획한다.

## References

- [1] 팀 계약, [AI 챗봇 공통 API 계약 — 기능별 분리본 v0.1.1](https://github.com/bs7703/B7-1/tree/main/chatbot-api-contracts-main/chatbot-api-contracts), GitHub main (2026-12-23 확인). 원본 README, 7개 API 문서 및 Path Item, 공통 HTTP·오류, 내부 AI·로깅·Repository 명세, OpenAPI 인덱스, 19개 JSON Schema.
- [2] Codyssey, *B7-1.pdf — 웹 기반 AI 챗봇 서비스 개발 프로젝트*, §4–6 (첨부 미션지).
- [3] *extended-design-v0.2.md*, §3, §5, §8 및 개정 초안 결정 사항 (첨부 설계안).
- [4] [원본 스냅샷](api-contracts/original/README.md) — 상기 [1]의 변경되지 않은 사본. 머신 명세는 [OpenAPI](api-contracts/original/openapi.json).
- 주제 독립 Core와 Configuration-driven Profile의 구현 방침: [서비스 기획서 §3.4](01-planning.md#34-제품-단계-및-설정-기반-특화), [시스템 설계](03-system-design.md). 기존 원본 계약에 추가된 규범이 아님.
- v1.5 API-first·Repository 분리 방향 및 v1.6 확정 명칭: [기획서 §3.5](01-planning.md#35-api-first-및-장기-repository-구성) 및 [협업 문서](05-collaboration.md); 현 계약의 운영·구현 방침이며 실제 공개 명세는 변경 없음.
- [Organization 및 Repository 전략](09-repository-strategy.md).
