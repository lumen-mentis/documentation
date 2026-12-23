# Codyssey Term Project 제안서

**코디세이 미션 수행 지원 AI 챗봇 서비스**  
Lumen · Codyssey Learning Assistant (첫 적용 서비스명 제안)  
*Illuminate the Mind, Enlighten the World.*

팀 검토용 제안 · 2026년 12월 24일 · B7-1 Term Project · 개정 5 (문서 패키지 v1.6)

## Abstract

Codyssey 학습자의 미션 요구사항 이해, 작업 계획 수립, 기술 개념 학습 및 문제 해결을 지원하는 웹 기반 AI 챗봇 서비스 개발을 제안한다. 챗봇은 미션 수행 방향을 안내하는 매니저(Manager)와 기술적 이해를 돕는 튜터(Tutor)의 역할을 수행한다. Configuration-driven, API-first, Modular Architecture에 기반하여 주제 독립 Core와 정적 Profile을 분리한다. Lumen은 Lumen Mentis Organization이 지향하는 범용 챗봇 플랫폼이며, Codyssey는 첫 적용 사례이다. 첫 Major Release의 계획 코드명은 Australopithecus이다. 기존 API Contract v0.1.1을 유지하는 Baseline을 완성하고, 최종적으로 문서·Core Library·Backend·UI Library·Frontend를 독립 Repository로 관리하는 방향을 지향한다. 외부 배포 및 미션 필수 요구사항 검증을 우선한다. 개발 기간은 최대 14일로 제안하며, 최초 7일 내 Baseline 완료를 목표로 한다. 2주 차는 필수 검증·안정화 및 제출을 우선하고, 다중 대화방 등 확장 기능은 Baseline 검증 이후 팀 합의와 잔여 일정에 따라 선택한다. [1–4]

## 목차

1. 프로젝트 배경 및 목표
2. 제안 서비스 및 핵심 시나리오
3. 개발 범위 및 단계적 로드맵
4. 시스템 구성 및 기술 전략
5. 개발 계획 및 팀 협업 (WBS, Gantt Chart 포함)
6. 품질 관리 및 최종 산출물
7. 위험 관리 및 팀 의사결정
8. References

## 1. 프로젝트 배경 및 목표

### 1.1 배경 및 문제 정의

Codyssey 과정은 웹, 데이터베이스, 클라우드, AI API, Linux 및 협업 기술 등 여러 분야의 미션으로 구성된다. 학습자는 미션 수행 중 다음과 같은 어려움을 경험할 수 있다. 이는 현 단계의 **문제 가설**이며, 실제 사용자 조사 결과를 의미하지 않는다.

- 미션 요구사항을 분석하고 작업 순서 및 완료 기준을 정하는 과정에 시간 소요
- 기술 문서와 구현의 연결 관계, 오류 발생 원인 및 검증 절차에 대한 이해 부담
- 여러 주제의 질문과 답변을 연속적으로 학습하고 과거 대화를 다시 확인할 수단 부족

### 1.2 프로젝트 목표

| 구분 | 목표 |
|---|---|
| 서비스 목표 | 학습자가 스스로 미션 요구사항을 이해하고 다음 행동을 판단하도록 지원 |
| 기술 목표 | 범용 Core와 Profile 분리, API-first, UI·Core 재사용, Web·FastAPI·DB·AI API·AWS 통합 |
| 미션 목표 | B7-1 필수 요구사항 R01–R07을 충족하고 검증 가능한 웹 서비스와 산출물 제출 |
| 협업 목표 | 4명의 역할 분담, 계약 기반 병렬 개발, PR 리뷰 및 개인별 기여 기록 확보 |

**대상 사용자:** Codyssey 미션 수행 학습자 및 기술 학습 보조가 필요한 교육 과정 참여자.

**성공의 정의:** 단순한 AI API 호출 데모가 아니라, 가입부터 질문·답변·기록 조회까지 동작하며 외부 네트워크에서 접근 가능한 서비스를 완성하는 것. [1,2]

## 2. 제안 서비스 및 핵심 시나리오

### 2.1 두 가지 학습 보조 역할

| 역할 | 지원 내용 | 기대 결과 |
|---|---|---|
| Manager | 요구사항 분해, 선행 작업 파악, 작업 순서 및 우선순위, 완료 기준 제안 | 학습자의 작업 계획 수립 및 진행 방향 판단 지원 |
| Tutor | 기술 개념 설명, 동작 원리 및 오류 원인 분석, 작은 예제와 검증 방법 제시 | 학습자의 원리 이해와 문제 해결 능력 향상 지원 |

두 역할은 Codyssey Profile의 응답 정책으로 정의한다. 기존 단일 AI 호출에서 사용자의 입력 의도에 따라 Manager·Tutor 응답을 구성한다. 별도 분류기 호출, 공개 API, 요청 필드 또는 인증 권한을 추가하지 않는다. 학습자의 과제를 대신 실행·제출하거나 미션 완료 여부를 자동 판정하지 않는다.

### 2.2 대표 이용 시나리오

| 시나리오 | 사용자 질문 예시 | 서비스의 기대 응답 |
|---|---|---|
| 미션 계획 (Manager) | “B3-1에서 VPC를 구성했다. EC2를 외부에 공개하려면 무엇을 확인해야 하는가?” | 작업 순서, 선행 조건, 점검 기준 안내 |
| 기술 이해 (Tutor) | “외부 요청이 EC2에 도달하는데 응답 경로가 필요한 이유는 무엇인가?” | 요청과 응답의 흐름, 라우팅과 보안그룹의 역할 설명 |
| 연속 학습 | “직전 설명을 예시로 다시 설명해 달라.” | 같은 사용자의 최근 대화 문맥 활용 |
| 기록 확인 및 실패 대응 | 이전 대화 조회 또는 AI 호출 실패 | 본인 대화 조회, 오류 안내 및 수동 재시도 |

**차별적 서비스 방향:** 범용 질문·답변 Core를 유지하고 Codyssey Profile의 미션 계획, 기술 학습, 검증 안내 정책을 결합한다. Baseline은 미션 문서를 자동 검색하거나 사용자의 작업 상태를 자동 수집하는 서비스가 아니다. 미션 원문이나 현황이 필요하면 학습자가 제공하도록 안내하며, 확인하지 않은 사실을 단정하지 않는 답변 정책을 목표로 한다. [2]

## 3. 개발 범위 및 단계적 로드맵

### 3.1 개발 방향

| 단계 | 목적 및 기능 | 계약 및 범위 |
|---|---|---|
| Basic — 공통 기반 | 범용 Core와 서비스 모듈: 가입·인증, 질문·응답, 문맥, 기록, 예외 및 로그 | General Profile 기반, 독립적인 서비스 출시 단계는 아님 |
| **Baseline — 필수 MVP** | Core 재사용 + Codyssey Profile의 Manager·Tutor, 배포·검증 | **v0.1.1 유지 · 7 HTTP API operations · 3 DB 테이블** |
| Extension — 선택적 확대 | Core의 범용 다중 대화방, Project, Tag, 관리자 문맥 설정 확장 | **v0.2 제안 · 27 HTTP API operations · 8 DB 테이블** |

**개발 원칙:** Basic → Baseline → Extension 순서로 진행한다. Basic의 Core 및 UI 모듈은 주제 독립적으로 구현하고 Backend와 Frontend는 REST 계약으로 분리한다. Baseline은 동일 Core 및 UI와 정적 Codyssey Profile로 특화한다. Baseline은 Extension 없이도 독립 제출 가능하도록 완성한다. Extension은 별도 계약 변경과 DB 이행, 회귀 테스트가 필요한 제안이며 팀 승인 전에는 구현하지 않는다. [2–4]

### 3.2 필수 기능 범위 (Baseline)

| ID | 필수 요구사항 | 제안 구현 범위 |
|---|---|---|
| R01 | 웹 UI | 질문 입력 및 같은 화면에서 응답 확인 |
| R02 | 인증·접근 제어 | 가입, 로그인, 로그아웃, 보호 API 접근 제한 |
| R03 | AI 처리 및 문맥 | FastAPI 서버에서 AI API 호출, 동일 사용자의 최근 성공 Q/A 최대 5쌍 + 현재 질문 사용 |
| R04 | 대화 로그 | 사용자 식별, 생성 시각, 질문 및 응답의 DB 저장·본인 이력 조회 |
| R05 | 운영 안정성 | 요청 ID 및 단계별 로그, 타임아웃, 예외 처리, 입력 검증 |
| R06 | 배포·접근성 | 외부 네트워크에서 접속 가능한 서비스 URL 및 배포 문서 |
| R07 | 협업·형상관리 | 기능 브랜치·PR 기반 병합, 팀원별 유의미한 커밋 최소 10회, 역할·작업 문서 |

출처: B7-1 §4–6 [1]; 기능 매핑 및 검증 기준 [2,4,7].

### 3.3 선택적 확장 및 제외 범위

- **Extension 제안:** 주제와 무관한 Conversation별 독립 문맥, Project 분류, 다중 Tag 및 교집합/합집합 검색, 관리자 전역 문맥 범위 설정(기본 최근 5쌍). 서비스 특화는 Codyssey Profile을 재사용한다.
- **착수 조건:** Baseline 필수 기능·외부 배포 검증 완료, 확장 Contract·DB 마이그레이션 합의, 추가 검증 기간 및 복구 계획 확보.
- **Baseline 제외:** 복수 대화방, 운영 관리자 설정, 프로젝트 공유, 회원 탈퇴, 비밀번호 변경, 기록 수정·삭제.
- **본 제안 범위 밖:** 파일 업로드/RAG, 미션 자료 자동 수집, 코드 실행·자동 제출, GitHub 자동 조작, 동적 Profile 선택·Hot Reload, 스트리밍·다중 서버 운영, Mobile·CLI Client 별도 인증 및 API 추가. 별도 필요성 및 공수 검토 대상.

## 4. 시스템 구성 및 기술 전략

### 4.1 제안 아키텍처

초기 시스템은 **Layered Modular Monolith + API-first** 구조로 설계한다. Backend는 Router–Service–Repository의 책임을 분리하고, AI 처리 Core와 재사용 UI 모듈을 별도로 구성한다. Web Client와 Backend는 소스 코드가 아닌 버전이 고정된 REST 계약으로 연결된다. Repository 분리가 실행 환경 또는 배포 단위의 분리를 뜻하지 않는다. [4,5]

| 구성 요소 | 주요 역할 |
|---|---|
| Web UI | 재사용 UI Component를 조합하여 화면·라우팅·상태·API 호출 처리 |
| NGINX | 동일 Origin의 공개 HTTPS 진입점; Web 정적 자원 제공, /api reverse proxy |
| FastAPI | 인증·인가, 입력 검증, 업무 로직, DB 연동, Profile 선택·구성 및 표준 응답 |
| Core / AI Adapter | 주제 비종속 Chat Engine, Profile 로더·프롬프트·문맥 구성, AI API 호출·오류 처리 |
| SQLite / EBS | 사용자·세션·대화 기록의 영속 저장, 사용자별 조회 |
| 운영 로그 | 요청 ID 기반 AI 호출 및 DB 저장 성공·실패 추적 |

**대표 질문 처리 흐름**

웹 UI → HTTPS/NGINX → FastAPI 인증·입력 검증 → 본인 최근 대화 조회 → 로딩된 Profile 정책과 문맥 구성 → 외부 AI API 호출 1회 → 성공 응답과 Q/A DB 커밋 → 웹 화면 표시.

AI API 키는 백엔드 환경 변수에서만 사용한다. AI 호출 또는 DB 저장 실패를 성공으로 처리하지 않는다. REST 기반 Mobile·CLI 등 Client 확장은 장기 가능성이다. 현 웹 쿠키 세션 계약을 유지하며 별도 인증 및 공개 API는 추가하지 않는다.

### 4.2 기술 스택 및 데이터 구성

| 영역 | 적용 기술 / 결정 |
|---|---|
| Frontend | React SPA + Vite 우선 제안 또는 단순 Web UI; 팀 합의 |
| Backend | Python, FastAPI (미션 필수) |
| Interface | REST API, JSON, v0.1.1 원본 계약 및 JSON Schema; API-first |
| Database | SQLite (미션 권장); User, Session, Chat 3개 논리 테이블 |
| AI | 외부 AI API; 제공자·모델 결정, 정적 Profile의 프롬프트 정책 |
| Infra / DevOps | AWS EC2, Linux, Docker, NGINX, EBS 영속 저장소; GitHub Actions CI |

초기 배포에서는 EC2에 Web/API 컨테이너를 운영하며 NGINX에서 정적 UI와 /api를 동일 Origin으로 제공한다. API·DB 포트 직접 공개를 제한한다. 별도 RDS, ALB, NAT Gateway 등 추가 자원은 필수 구성으로 간주하지 않는다. PostgreSQL/RDS 전환은 필요성, 데이터 이전 및 비용 검토 이후 선택한다. [5]

### 4.3 Core와 Profile 분리 설계

**원칙:** Configuration-driven Architecture. 핵심 AI 처리 및 Profile 검증은 범용 Core에 두고, 인증·업무 로직·REST API·DB 및 실제 Profile 선택·정책 설정은 Backend에 둔다. 서비스명·응답 역할·프롬프트 정책은 Backend에서 버전 관리되는 정적 Profile로 제공하며, Frontend에는 허용된 공개 메타데이터만 공급한다. 신규 주제의 설정 추가를 위해 기존 API·DB 구조를 변경하지 않는다.

**예정 설정 구조** (실제 구현 아님)

```text
config/
├── application.yaml
└── profiles/
    ├── general/
    │   ├── profile.yaml
    │   └── system-prompt.md
    └── codyssey/
        ├── profile.yaml
        ├── system-prompt.md
        ├── manager-prompt.md
        └── tutor-prompt.md
```

- `CHATBOT_PROFILE=general|codyssey`: 시작 시 허용 목록에서 배포당 하나의 Profile 선택. 사용자별 선택 및 동적 전환은 제외한다.
- 설정 스키마·필수 파일·본문·경로를 시작 전에 검사한다. 허용된 Profile 디렉터리 외 참조 또는 누락·오류 시 준비 상태에 진입하지 않는다.
- 서버 Profile과 프롬프트는 비공개 파일로 관리한다. UI에는 허용된 서비스명 등 공개 가능한 정적 설정만 배포하며 실제 Profile과 일치 여부를 검증한다. AI API 키 등 비밀값은 백엔드 환경 변수에서만 관리한다.
- Baseline 문맥은 v0.1.1의 최근 성공 Q/A 최대 5쌍을 고정 적용한다. 설정으로 계약을 변경하지 않는다. 승인된 Extension에서는 관리자 문맥 설정이 기본값에 우선한다.
- Profile 전환 시 기존 주제 기록을 혼합하지 않는다. 다른 주제 배포는 별도 DB를 사용하거나 승인된 이행 절차를 적용한다. v0.1.1·v0.2 API 및 DB 개수는 변경하지 않으며 Profile 식별용 DB 컬럼은 추가하지 않는다.

Profile 설정 변경만으로 특화할 수 있는 것은 명칭·AI 역할·프롬프트·응답 정책 등이다. 새 업무 기능이나 데이터 연동은 별도 설계·검증 대상이다. [2,4,5]

### 4.4 목표 Repository 및 의존성

**Organization·브랜드 기준 및 최종 Repository 구성**

- Organization: Lumen Mentis ([lumen-mentis](https://github.com/lumen-mentis)), 브랜드: Lumen.
- 슬로건: *Illuminate the Mind, Enlighten the World.*
- 승인 로고: [Lumen 로고](../assets/lumen-logo.png). 지성과 빛을 형상화한 심볼을 문서와 공개 UI의 브랜드 자산으로 활용한다.
- 첫 Major Release 계획 코드명: **Australopithecus**. 문서 패키지 v1.6 및 API Contract v0.1.1/v0.2와 별개인 릴리스 식별 체계이며, 실제 출시를 의미하지 않는다.
- Codyssey는 Lumen의 첫 적용 서비스이다. 아래 5개 Repository는 최종 목표 이름이며, 생성·권한·공개 여부와 완료 상태는 G0에서 확인한다.

| Repository | 유형 | 책임 |
|---|---|---|
| documentation | 문서 | 기획·설계·계약 원본 스냅샷·협업·품질·이력 |
| core | Python Library | Chat Engine, AI Adapter, Context·Prompt Builder, 범용 Profile 로더·검증 |
| backend | REST API Service | FastAPI, 인증·DB·업무 로직, 활성 Profile·구성, 승인된 현재 API 명세 |
| ui | UI Component Library | 범용 Component·Theme·Design Token, 특정 주제·API 호출 없음 |
| frontend | Web Application | 화면·라우팅·상태·API Client, 허용된 공개 Profile 메타데이터 |

**의존성:** Backend → Core(Python Package), Frontend → UI(Package), Frontend ↔ Backend(HTTP/JSON). Library는 Application에 역의존하지 않는다. Core는 특정 주제·FastAPI·DB 구현·AWS에 결합하지 않는다.

**Contract 및 릴리스:** 원본 v0.1.1은 documentation에서 변경 없이 보존한다. 구현 단계의 승인된 버전별 명세 정본은 Backend(초기에는 chatbot-service 내부)에서 관리한다. Frontend, Mock 및 계약 테스트는 동일 버전을 참조한다. 변경은 관련 저장소의 Issue·PR, 4인 계약 합의, 교차 테스트와 문서 추적으로 관리한다. 배포 시 서비스·Library·Contract 버전 또는 commit 및 공개 Profile 메타데이터 일치 여부를 기록한다.

**단계적 분리:** 최대 14일의 일정 내에는 documentation과 선택적 임시 chatbot-service 모듈형 Monorepo를 활용할 수 있다. chatbot-service는 최종 Repository가 아니며, 승인된 분리 시점까지만 사용하는 과도기 구조이다. G1에서 팀 역량 및 통합 검증 가능성을 확인해 Frontend/Backend를 일찍 분리할 수 있다. G3 Baseline 완료·안정화 이후 팀 승인하에 Core/UI Library를 추출하고 최종 5개 Repository로 전환한다. 추출 전 패키지 경계, 잠금 버전, 교차 계약 테스트 및 복구 가능성을 확인한다. 물리적 분리와 별도 배포는 미션 성공 조건 또는 14일 일정 내 추가 작업이 아니다.

## 5. 개발 계획 및 팀 협업

### 5.1 팀원별 책임

| 팀원 | 담당 | 주요 산출물 |
|---|---|---|
| A | Frontend / UI | 화면·UI 상태, 범용 Component, 공개 설정, API 연동 및 테스트 |
| B | Architecture / DB / Logic | Core·Profile·저장소 경계, HLD·Route·DB·Logic, Repository 검증 |
| C | Backend | Router·Pydantic, Auth·Service, 승인 API 명세 및 계약 통합 테스트 |
| D | Project Lead / AI / Ops | 일정·AI Adapter·Profile 정책·로그, CI/CD·AWS 배포 |

B가 시스템·업무 로직 설계를 주도하되 C가 서버 라우팅 및 서비스 구현을 담당하며, D는 프로젝트 조정과 운영을 책임진다. A–D는 역할 슬롯이며 실제 팀원 이름과 GitHub 계정은 합의 후 매핑한다. 사용자는 최소 팀원에 대한 Organization 초대를 완료했다고 보고하였다. 초대 수락·권한·역할 배정·G0 완료는 별도 확인 대상이다. [2,6]

### 5.2 실행 단계 및 종료 조건

미션에 제시된 학습 시간은 **120시간**이다. 실제 팀별 작업 시간·달력 일정은 팀원 가용시간 확인 후 확정한다. 아래 일정은 착수일 기준 최대 14일(2주)의 압축 제안 일정이다. 최초 7일 내 Baseline 완료(G3)를 목표로 하며, 미완료 시 2주 차를 결함 수정·안정화·제출에 우선 사용한다. Extension은 G3 통과 및 G4 승인 후 잔여 기간이 충분할 때만 수행한다. 120시간을 팀 총 공수 또는 개인별 투입 공수로 환산하지 않는다. 일정과 종료 조건(Gate)을 함께 관리한다.

| Gate | 주요 작업 | 종료 조건 |
|---|---|---|
| G0 | 범위, 계약, 역할 및 일정 승인 | 4인 합의, R01–R07 추적표 |
| G1 | UI·API·DB·AI·AWS 및 테스트 설계 확정 | Repository·인터페이스·Profile 경계 합의, Issue 배정 |
| G2 | 기능 단위 구현 및 로컬 통합 | 가입 → 질문 → 저장 → 이력 조회, 계약 일치 확인 |
| G3 | Baseline 검증·배포 | Profile·보안·장애·외부 접근 검증, 릴리스 및 제출 증빙 |
| G4 | Extension 착수 판단 | 잔여 일정·계약·마이그레이션 합의 또는 연기 |
| G5 | 승인된 확장 개발 | 회귀·격리·데이터 이행 검증, 출시 승인 |

G3를 7일 차 목표로 설정한다. G3 미달 시 14일 차 이내 완료에 집중한다. G4–G5는 선택 단계이며, 일정에 따라 생략한다. 압축 일정의 실현 가능성은 팀 가용 공수·선행 조건 확인을 전제로 하며, 품질 기준을 낮추지 않는다.

### 5.3 WBS (Work Breakdown Structure)

상위 작업을 착수·설계, Basic 구현, Baseline 완성, 검증·배포, Extension으로 분해한다. 책임자는 해당 작업의 완료·검증 증빙을 관리하는 역할이며, 관련 팀원은 협업한다. D1은 실제 착수일(워크북 일차 0)에 해당하며 D14는 착수일+13일이다. 같은 날 선후행 작업은 앞선 작업의 완료·검증 후에만 착수한다.

| WBS | 작업 패키지 | 책임 | 선행 | 기간 | 완료 산출물 |
|---|---|---|---|---|---|
| **1.1** | 범위·역할·계약 합의 | D (전원) | — | D1 | G0 합의, 요구사항 추적표 |
| **1.2** | UI·API·DB·AI·AWS 설계 | B (A/C/D) | 1.1 | D1-D2 | G1 인터페이스·설계 확정 |
| **1.3** | 저장소·CI·개발환경 | D (전원) | 1.1 | D1-D2 | Issue, CI 기본 검사, 환경 |
| **2.1** | 인증·가입·로그인 UI | A | 1.2, 1.3 | D3 | 인증 UI 및 오류 처리 |
| **2.2** | DB·Repository | B | 1.2, 1.3 | D3-D4 | 스키마, 저장·조회 테스트 |
| **2.3** | 인증·REST API·Service | C | 1.2, 1.3 | D3-D5 | v0.1.1 API, 계약 테스트 |
| **2.4** | AI Adapter·로그·예외 | D | 1.2, 1.3 | D3-D4 | 모의 AI 및 실패 검증 |
| **2.5** | Chat·이력 UI·API 연동 | A | 2.1, 2.3* | D4-D5 | 질문·응답·이력 화면 |
| **3.1** | Manager·Tutor 응답 정책 | D (B/C) | 2.4 | D5 | 프롬프트, 평가 시나리오 |
| **3.2** | Basic/Baseline 로컬 통합 | C (전원) | 2.2–2.5, 3.1 | D5-D6 | G2 E2E 스모크 검증 |
| **4.1** | QA·보안·AI 품질·결함 수정 | B (전원) | 3.2 | D6-D7 | R01–R07 수용 결과 |
| **4.2** | AWS 배포·운영 시험 | D (C) | 3.2*, 4.1* | D5-D7 | 외부 URL, 로그·복구 확인 |
| **4.3** | 제출물 정리·출시 승인 | D (전원) | 4.1, 4.2 | D7 | G3 제출·시연 증빙 |
| **5.1** | Extension 착수 심의 | D (전원) | 4.3 | D7 | G4 승인 또는 연기 |
| **5.2** | v0.2 설계 변경·구현 | B (A/C/D) | 5.1 승인 | D8-D12 | 확장 API·DB·UI |
| **5.3** | 이행·회귀 검증·확장 출시 | D (전원) | 5.2 | D13-D14 | G5 이행·회귀·출시 승인 |

* 2.5는 확정 Contract 및 Mock으로 먼저 개발하며 2.3 실 API 완료 후 연동을 검증한다. 4.2는 사전 AWS 환경 준비를 병행하되, 실제 운영 진입은 3.2 완료 이후, 운영 배포 승인에는 4.1 통과가 필요하다.
* 2.2–2.5는 2.2·2.3·2.4·2.5 전체를 의미한다. 각 담당자가 단위·계약 테스트를 작성하며 4.1은 통합 품질 검증 단계이다.
* Profile 작업은 기존 WBS에 배정한다. 1.2: Core·Profile 규격 설계, 2.4: 일반 Profile 로딩·오류 처리, 3.1: Codyssey 응답 정책, 3.2·4.1: 두 Profile 공통 계약·설정 격리 검증, 4.2: 시작·배포 확인. 담당자 및 일차를 변경하지 않는다.
* Repository 관련 작업도 기존 WBS에 배정한다. 1.2·1.3: 경계·정본·임시 저장소·CI 합의, 2.3·2.5: 동일 명세 및 계약 Mock, 3.2·4.1: 모듈·통합과 공개 설정 일치 검증, 4.2·4.3: 릴리스의 참조 버전 및 재현성 기록. 5개 물리적 분리는 일정에 추가하지 않는다.
* WBS 5.x는 선택 범위이다. D7에 G3 완료 및 G4 승인을 확인한 뒤 D8-D14 잔여 기간이 충분한 경우만 편입한다. 미승인·지연 시 해당 행을 연기 또는 생략하고 Baseline을 보완한다.

### 5.4 Gantt Chart (제안 일정)

**기준:** D1-D7은 Baseline 완료 목표, D8-D14는 Baseline 안정화·제출 예비 기간. Extension은 G3 완료와 G4 승인 및 잔여 일정 확보 시에만 진행한다.

| WBS / 작업 | 책임 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 1.1 착수·범위 합의 | D | ■ |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 1.2 시스템·UI 설계 | B | ■ | ■ |  |  |  |  |  |  |  |  |  |  |  |  |
| 1.3 저장소·CI 준비 | D | ■ | ■ |  |  |  |  |  |  |  |  |  |  |  |  |
| 2.1 인증 UI | A |  |  | ■ |  |  |  |  |  |  |  |  |  |  |  |
| 2.2 DB·Repository | B |  |  | ■ | ■ |  |  |  |  |  |  |  |  |  |  |
| 2.3 Auth·API·Service | C |  |  | ■ | ■ | ■ |  |  |  |  |  |  |  |  |  |
| 2.4 AI Adapter·로그 | D |  |  | ■ | ■ |  |  |  |  |  |  |  |  |  |  |
| 2.5 Chat UI·연동 | A |  |  |  | ■ | ■ |  |  |  |  |  |  |  |  |  |
| 3.1 Manager·Tutor 정책 | D |  |  |  |  | ■ |  |  |  |  |  |  |  |  |  |
| 3.2 로컬 통합 | C |  |  |  |  | ■ | ■ |  |  |  |  |  |  |  |  |
| 4.1 QA·결함 수정 | B |  |  |  |  |  | ■ | ■ |  |  |  |  |  |  |  |
| 4.2 AWS·운영 검증 | D |  |  |  |  | ■ | ■ | ■ |  |  |  |  |  |  |  |
| 4.3 제출·시연 | D |  |  |  |  |  |  | ■ |  |  |  |  |  |  |  |
| 5.1 확장 여부 심의 | D |  |  |  |  |  |  | ◆ |  |  |  |  |  |  |  |
| 5.2 Extension 구현 | B |  |  |  |  |  |  |  | ▧ | ▧ | ▧ | ▧ | ▧ |  |  |
| 5.3 확장 검증·출시 | D |  |  |  |  |  |  |  |  |  |  |  |  | ▧ | ▧ |
| 예비: Baseline 보완 | 전원 |  |  |  |  |  |  |  | □ | □ | □ | □ | □ | □ | □ |
| **Milestone** | 전원 | G0 | G1 |  |  |  | G2 | G3/4 |  |  |  |  |  |  | G5* |

범례: 열 1-14는 착수 후 일차(D1-D14), ■ Baseline, ◆ 착수 결정, □ Baseline 예비(우선), ▧ Extension(조건부). G5*는 조건부 출시이며 예비 기간과 확장을 동시에 보장하지 않는다.

**일정 관리 원칙**

- 우선 관리 경로: 1.1 → 1.2 → Basic 병렬 개발(2.x) → 3.2 → 검증·배포(4.1/4.2) → 4.3. 지연 시 선후행 일정과 Gate를 조정한다. 공수 확정 후 필요 시 CPM을 수행한다.
- D7에 G3 미달 또는 잔여 공수 부족 시 D8-D14를 결함 수정, 검증 및 제출에 배정하고 Extension을 연기 또는 제외한다.
- D1에 팀원별 가용시간·공수·제출일을 확인한다. 매일 10-15분 진행 점검으로 차단 사항과 당일 인수인계 시점을 합의한다.

### 5.5 협업 운영 및 일정 통제

- GitHub Issue에서 작업 목적·담당자·검증 기준 확정 → 기능 브랜치 → 커밋 → PR → 사람의 리뷰·승인·병합.
- 각 담당자는 본인 기능과 정상·경계·실패 테스트를 작성하고, 다른 팀원이 독립 검토.
- 기존 Contract 변경은 영향받는 저장소를 식별하고 4인 합의·명세 버전 및 서로 연결된 PR·계약 테스트 이후 수행. 단일 명세 정본을 사용하고 교차 Repository 통합 결과를 승인 근거로 기록.
- Organization Owner는 D와 합의된 예비 Owner 1명을 권장하며 개발 역할에는 필요한 Write 권한만 부여. 보호 설정과 Merge 권한은 담당자가 검토하고 사람만 병합. 초기 Repository 구성 및 공개 범위는 G0에서 팀 합의. 사용자가 보낸 초대의 수락·권한과 실제 Repository 상태를 확인. 본 문서 개정은 GitHub 변경 작업을 포함하지 않는다.
- Codex·Claude Code 하네스를 활용하여 문서·개발·검증 작업을 기록하되, 에이전트의 Approve, Merge, Auto-merge 및 main 직접 Push를 금지. 기술적 강제를 위한 권한·저장소 보호 설정은 별도 확인.
- 팀원별 유의미한 커밋 최소 10회 및 개인별 작업 증빙 확보. [1,6]
- WBS ID를 GitHub Issue 및 대응 PR에 연결한다. Issue에는 담당자, 계획 시작·종료일, 검증 기준, 선행 Issue, 상태를 기록한다.
- 매일 계획 대비 완료·지연·차단 항목 및 다음 작업을 점검하고 D7에 Gate·잔여 공수를 검토한다. 진행률은 작업 완료와 산출물 검증 기준으로 관리하며 커밋 수를 진행률로 간주하지 않는다.
- D는 일정 변동·차단 원인 및 조치 담당자를 정리하고, 범위·Milestone 변경은 팀 합의 후 WBS·Gantt·Issue에 함께 반영한다.

## 6. 품질 관리 및 최종 산출물

### 6.1 테스트 및 품질 보증

| 검증 영역 | 자동화 / 사람 검수 |
|---|---|
| 정적·단위·통합·계약 테스트 | PR 자동 검사; JSON Schema, 정상·오류·데이터 소유권, Profile 스키마, 패키지 경계, 시작 실패 확인 |
| 시스템 및 E2E | 동일 계약 버전, 두 Profile의 공통 가입·로그인·질문·응답·이력, 문맥·세션·실패 검증 |
| AI 응답 품질 | 모의 AI로 프롬프트·단일 호출 검증, 실제 모델로 Generic·Codyssey 품질을 사람이 평가 |
| 운영·보안 | 타임아웃·DB 실패, 서버 설정·비밀 미노출, 로그·복원, UI·Profile 일치 |
| 출시 승인 | 필수 요구사항 통과, 중대 결함 미해결 0건 목표; 서비스·Library·Contract 버전 호환 확인 및 팀 승인 |

QA는 기획·설계·협업 프로세스로 결함을 예방하고, QC는 테스트·검증 증빙으로 산출물의 상태를 확인한다. GitHub Actions 기반 PR 검증 및 배포 후보 검증을 제안한다. 운영 배포는 사람의 승인하에 수행하며 실패 시 검증된 이전 버전으로 복구할 수 있도록 준비한다. [7]

### 6.2 제출 및 성공 판정 기준

| 제출 산출물 | 확인 내용 |
|---|---|
| 서비스 URL | 평가 시점 외부 네트워크에서 가입 및 챗봇 접근 가능 |
| GitHub Repository | 설치·실행 가이드, 저장소 링크·릴리스 참조, 브랜치·PR·리뷰·개별 작업 이력 |
| 기술 문서 | 문제 정의·대상·시나리오, Core/Profile, API 및 DB ERD, 목표 Repository와 경계 |
| 운영 문서 | 배포·실행·Profile 선택, 환경 변수·민감정보 관리 |
| DB 검증 증빙 | 본인 대화 기록 API 예시 또는 내부 로그 확인 화면·SQL/스크립트·증빙 |
| 테스트 및 기여 증빙 | R01–R07 수용 결과, 실제 검증 로그, 팀원별 역할·커밋·PR 기록 |

실제 테스트가 수행되기 전에는 검증 완료로 표기하지 않는다. 프로젝트 성공은 Extension 개수나 API 수가 아닌 B7-1 필수 요구사항 충족 여부, 서비스 사용 가능성 및 팀의 설명·검증 능력으로 판정한다. [1,7,8]

## 7. 위험 관리 및 팀 의사결정

### 7.1 주요 위험 및 대응

| 위험 | 대응 |
|---|---|
| 기능 확대에 따른 일정 부족 | Baseline 우선, Extension 착수 Gate 적용 및 범위 제한 |
| 모듈 간 연결 실패 | API-first, 버전 고정된 명세/Mock·DB 인터페이스 합의, 조기 교차 통합 |
| AI 오류·비용 증가 또는 부정확한 설명 | 모의 API 테스트, 타임아웃·사용량 한도, 모델 및 예산 승인, 사람의 응답 검수 |
| 인증·정보 노출 | 권한·DB 소유권 확인, 비공개 Profile·비밀값 및 UI 공개 범위 검증 |
| 배포·데이터 유실 | 영속 볼륨, 백업·복원, Profile 변경 시 주제 기록 분리 및 복구 계획 |
| 팀원별 기여 불균형 | 작은 Issue와 PR, 기여 이력 정기 점검, 설계·개발·테스트 책임 명확화 |
| 물리적 저장소 분리 부담 | 모듈 경계 우선, 초기 Monorepo 원칙; G3 이후 분리 심의 |

### 7.2 팀에 제안하는 합의 사항

1. 프로젝트 주제: Codyssey 미션 수행을 위한 Manager·Tutor AI 챗봇.
2. 개발 범위: v0.1.1 Baseline 우선 채택, v0.2 Extension은 조건부 승인.
3. Lumen Mentis의 브랜드 기준을 적용하고, Configuration-driven·API-first·Modular Architecture, 5개 목표 Repository, 단계적 분리 전략, 인터페이스와 권한을 확정.
4. WBS·Gantt의 실제 시작일·제출일 및 가용 공수를 확정하고, Frontend 기술, AI 제공자·모델, AWS 리전·인스턴스·예산·도메인 및 보안 정책 결정.
5. 검증 기준·리뷰 규칙 및 배포 권한 합의 후 개발 Issue 발행.

**기대 효과:** 학습자가 미션 수행 계획과 기술 이해 및 대화 기록을 한 서비스에서 활용할 수 있도록 지원하고, 팀은 요구 분석부터 설계·구현·검증·배포·협업까지 전 과정을 경험한다. 본 제안서는 개발 착수 전 합의를 위한 문서이며, 사용자 효과나 운영 성능의 실측 결과가 아니다. [2,8,9]

## References

다음은 문서 패키지에 포함된 기준 자료이다. WBS 및 Gantt Chart는 [1,2,4–7]과 사용자 요청을 반영한 최대 14일 제안 일정이다. 이 개정은 Organization·브랜드·로고·릴리스 코드명과 Repository 설계를 반영하되 원본 Contract, API·DB 범위 및 일정 기준을 변경하지 않는다. 파일 경로는 패키지 루트 기준이다.

- [1] Codyssey, B7-1 「웹 기반 AI 챗봇 서비스 개발 프로젝트」, §1–6. docs/references/missions/B7-1.pdf.
- [2] 서비스 기획서. docs/01-planning.md, §1–9.
- [3] AI 챗봇 공통 API Contract v0.1.1, docs/api-contracts/original/; 가독성 통합 명세 docs/02-api-contract.md. [원본 저장소](https://github.com/bs7703/B7-1/tree/main/chatbot-api-contracts-main/chatbot-api-contracts).
- [4] 시스템 설계, docs/03-system-design.md; 확장 참고 설계 docs/references/designs/extended-design-v0.2.md.
- [5] AWS 인프라 설계. docs/04-aws-infrastructure.md.
- [6] 협업 규칙. docs/05-collaboration.md; Codex·Claude Code 안내 agent/guides/.
- [7] 테스트·품질 및 CI/CD 설계. docs/06-test-quality-cicd.md.
- [8] 선행 미션 학습 개념 반영표. docs/07-mission-traceability.md.
- [9] 의사결정 및 문서 검수. docs/08-decision-and-audit.md.
- [10] Lumen Mentis Organization: https://github.com/lumen-mentis (사용자 제공 주소, 브랜드·로고·릴리스 계획은 사용자 결정에 근거).
