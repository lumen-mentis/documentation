# Lumen — 선행 미션 학습 개념 및 Term Project 반영표

## Abstract
Lumen Mentis(`lumen-mentis`)의 제품 Lumen과 첫 적용 사례인 Codyssey 학습 지원을 대상으로, 참고자료 pdf.zip의 13개 미션 전체를 B7-1의 통합 학습 목표로 연결한다. 과거 미션의 기술 개념을 재사용하되, 각 미션의 개별 제출물·수량 기준을 Term Project의 필수 요건으로 오인하지 않는다. 우선 Baseline에 직접 기여하는 개념을 적용하고, 비용과 복잡도가 큰 개념은 Extension 또는 후속 작업으로 분리한다.

## 목차
- 적용 기준
- 13개 미션별 반영
- B7-1 요구사항 추적
- 통합 학습 및 검증 계획
- References

## 1. 적용 기준

| 구분 | 해석 |
|---|---|
| 필수 | B7-1 §4 R01–R07과 §5–6 제약 및 §2 제출물. 팀 합의와 관계없이 충족해야 할 미션 목표 |
| 적용 | 선행 미션의 핵심 원리로 Baseline/공통 설계에 반영 |
| 확장 | 서비스 품질 또는 확장성 측면의 이점이 있으나 Baseline 완료 후 승인 필요 |
| 비적용 | 선행 미션의 과제 자체를 다시 수행하거나 불필요한 기술을 추가하지 않음 |

## 2. 13개 미션별 반영

| 미션 / 원자료 | 핵심 학습 요소 | Term Project 적용 및 검증 | 비적용·확장 |
|---|---|---|---|
| [B1-1](references/missions/B1-1.pdf) 웹 기초 | 시맨틱 HTML, Flex/Grid, 반응형, 이벤트→상태→DOM, fetch/async, 입력 검증, loading/error/empty | 범용 UI Component와 Application API Client의 책임 분리, 입력 폼 label·키보드 접근성, 모바일/데스크톱 채팅 레이아웃, API 요청 상태·중복 제출 방지, 실제 브라우저 E2E | 포트폴리오 섹션, GitHub API 카드, 다크 테마는 필수 아님 |
| [B1-2](references/missions/B1-2.pdf) SPA | 페이지/컴포넌트 분리, props/state, routing, controlled form, 재사용 상태 UI, custom hook | SPA 선택 시 인증 경계·라우트 단위 화면, useAuth/useChat와 공통 오류/로딩 UI, 사용자 중심 상태 검증 | React/SSR 선택은 팀 승인; 과거의 5 routes·8 components·Supabase/Firebase 조건은 B7-1 필수 아님 |
| [B2-1](references/missions/B2-1.pdf) Python 구조 | 모델·저장소·서비스·CLI 분리, 타입 힌트, 공통 관심사 분리, 예외와 지속성 | Router/Service/Repository와 주제 독립 Core Library·AI adapter 및 Profile 로더 역할 분리, 명확한 Python 타입 및 Pydantic 모델, 로그/시간 측정 미들웨어, 저장/조회 실패 테스트 | CSV/JSONL 가계부·제너레이터 강제 사용은 제외; 대량 export 필요 시 스트리밍 고려 |
| [B2-2](references/missions/B2-2.pdf) Git 협업 | GitHub Flow, branch/commit, Issue/PR 리뷰, 충돌 마커, revert/reset/stash | lumen-mentis Organization과 목표 Repository(documentation/core/backend/frontend/ui) 범위/교차 참조, 브랜치 보호, 작업 단위 Issue, PR 리뷰·해결·승인 기록, revert 기반 회귀 처리, 사람 4인 10회 유의미한 커밋 | 이전 실습 충돌 시나리오 수량은 B7-1 필수 아님 |
| [B3-1](references/missions/B3-1.pdf) AWS 배포 | VPC/Subnet/RT/IGW, EC2 공개 접속, SG/IAM, 비용/증상 기반 트러블슈팅 | 공개 HTTPS URL, NGINX→FastAPI, 응답 경로 및 SG, 최소 권한, 관측 및 리소스 정리, 외부 네트워크 검증 | RDS/NAT Gateway/ALB는 비용 및 필요성 검토 후에만 |
| [B3-2](references/missions/B3-2.pdf) AI API | REST 요청·응답, 모델 파라미터, 프롬프트 구성, 응답 검증, 예외 처리, Git diff 기반 요약 | 외부 AI adapter, 최근 N쌍, 정적 Profile 기반 매니저/튜터 정책과 범용 Profile 분리, 길이/타임아웃, mock 및 소규모 실제 호출 검증 | Git 자동 요약 기능은 챗봇 MVP의 일부가 아님 |
| [B4-1](references/missions/B4-1.pdf) Linux 운영 | SSH 보안, 최소 방화벽, 계정·권한·ACL, 환경 변수, 프로세스/포트 관측, 주기 실행과 로그 보존 | 비root 컨테이너/서비스 계정, 비밀 및 데이터 볼륨 권한, 포트 제한, 구조화 로그와 운영 점검/백업/보존 | 과거 미션의 특정 SSH 포트, ACL 디렉터리, 관제 스크립트 강제 안 함 |
| [B4-2](references/missions/B4-2.pdf) 장애 대응 | OOM, CPU spike, deadlock, 증거 기반 원인 추론, Before/After 기술 리포트 | 프로세스·CPU·메모리·응답지연 지표, DB lock/AI timeout의 분리 진단, 장애 Issue 형식(현상·증거·원인·조치·검증), 격리된 장애 테스트 | 실제 운영 자원에 무단 부하/장애 생성 금지; 제공 바이너리 재사용 불필요 |
| [B5-1](references/missions/B5-1.pdf) 자료구조 | 해시맵/충돌, LRU, heap TTL, 메모리 한도 | 세션 토큰 해시 저장·만료, 제한된 컨텍스트, DB index 활용, 입력/컨텍스트 메모리 한계 | 직접 해시맵/LRU/heap 구현하지 않음. 캐시/TTL 서비스는 측정 기반 확장, 사용자 간 키 분리 필수 |
| [B5-2](references/missions/B5-2.pdf) 알고리즘 | Git DAG·부모 순서, 그래프 탐색, 정렬 복잡도/안정성, 역색인 | PR/커밋 관계 추적, 최신 대화 정렬과 동률 ID tie-breaker, project/tag 조인과 인덱스, 페이지네이션 | 고급 검색(FTS/역색인)·랭킹은 별도 필요성 검증 후 확장. Git 자체 구현하지 않음 |
| [B6-1](references/missions/B6-1.pdf) DB | PK/FK, 1:N, CRUD, JOIN/GROUP BY, 인덱스, 제약조건 | users/sessions/chats 관계, FK·UNIQUE, 사용자별 필터, 사용자/대화 ID 추적, 조회 증빙, Extend의 다대다 tag 관계 | 4테이블·15쿼리 등 B6-1의 수량 목표는 B7-1에 자동 적용하지 않음 |
| [B6-2](references/missions/B6-2.pdf) FastAPI | Router/Service/Repository, HTTP method, Pydantic/Form, ORM, PRG/SSR | API-first 독립 Client·Backend 연결과 API 요청/응답-도메인-DB 계층, 계약 검증, 브라우저 중복 제출 방지, 트랜잭션 | SSR 사용 시 PRG 고려; JSON SPA에서 POST→GET 강제하지 않음. CRUD 게시판 제외 |
| [B6-3](references/missions/B6-3.pdf) 인증/인가 | Depends, 세션/JWT, 보호 경로, 관계 모델, 상태 변화·인가 | session_id 쿠키와 Depends, 본인 데이터 필터, 세션 만료/로그아웃, 접근 통제, Extension 대화방·Project/Tag와 관리자 정책 | 로그인 성공만으로 타 자원 접근 허용 금지. JWT 전환, 과거 3모델 수량의 기계적 강제 제외 |

## 3. B7-1 요구사항 추적

| ID | 규정 및 목표 | 적용 문서 | 최종 증거 |
|---|---|---|---|
| R01 | §4.1 웹 UI·동일 화면 답변 | 01 기획, 03 설계 | 로그인 후 질문/응답 화면, UI E2E |
| R02 | §4.2 회원가입·로그인·접근 제어 | 02 계약, 03 설계, 06 테스트 | 회원가입/실패/만료/로그아웃/타 사용자 접근 차단 |
| R03 | §4.3 FastAPI AI 호출 서버 전용·문맥 | 02 계약, 03 설계 | mock 요청 배열, Profile 두 종류의 동일 계약 회귀, 실제 제한 호출, 직전 질문 회상, 키·내부 prompt 비노출 |
| R04 | §4.4 로그 누적·사용자별 조회 | 02 계약, 03 설계 | DB 기록·필수 필드·내 기록 API 차단 및 확인 가이드 |
| R05 | §4.5 이벤트 로그·AI 실패/입력 검증 | 02 계약, 03 설계, 04 AWS, 06 테스트 | UUID 연계 로그, 오류 응답, 장애 모사 |
| R06 | §4.6 외부 접근·실행/환경 변수 문서 | 04 AWS, 06 테스트 | 외부 네트워크 HTTPS URL, README 배포·롤백·환경 변수 |
| R07 | §4.7 브랜치, PR Merge, 4인 커밋, 개인 요약 | 05 협업, 06 테스트 | GitHub PR/리뷰/병합 기록, 각 사람의 실제 작업·커밋 10개 이상 |

## 4. 통합 학습 및 검증 계획

제품 브랜드 Lumen과 첫 Major Release 코드명 Australopithecus(계획)는 B7-1의 원본 요구 및 API v0.1.1을 변경하지 않으며 추가 필수 산출물·평가 조건이 아니다. 사용자 보고상 팀원 초대 발송을 마쳤으나 수락·권한·기여 및 R07 충족은 별도 증빙이 필요하다. 팀원은 Core/UI 패키지와 Backend/Frontend REST 경계 및 논리/물리 분리의 차이도 설명할 수 있어야 한다. [Repository 전략](09-repository-strategy.md)은 향후 추출을 다루며 미션의 필수 산출물 추가가 아니다. 팀원은 Profile 선택·서버 시작 검증과 공통 Core에 로딩되는 정책의 관계를 설명할 수 있어야 한다. 각 주제의 별도 DB 및 공개 UI 메타데이터 분리 원칙을 [시스템 설계](03-system-design.md)와 [품질 계획](06-test-quality-cicd.md)에 따라 검증한다. 팀원은 담당 영역뿐 아니라 요청 수신 → 인증 → 문맥 구성 → AI 호출 → DB 커밋 → 응답 → 화면 표시의 전체 흐름을 설명할 수 있어야 한다. 릴리스 시 증빙 담당자 외 한 명이 각 시나리오를 재현하고 문서와 실제 동작의 차이를 기록한다. Extension 착수 여부는 Baseline의 R01–R07 완료와 비용·일정 합의를 기준으로 판단한다.

## References
- Codyssey, B1-1~B6-3 및 B7-1 미션지, 동봉 [미션지 디렉터리](references/missions/).
- [기획](01-planning.md), [API 계약](02-api-contract.md), [시스템 설계](03-system-design.md), [AWS](04-aws-infrastructure.md), [협업](05-collaboration.md), [테스트](06-test-quality-cicd.md).
- [브랜드 정체성](10-brand-identity.md), [Repository 전략](09-repository-strategy.md).
