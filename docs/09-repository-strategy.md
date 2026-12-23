# Lumen Mentis — Organization 및 Repository 분리 전략

## Abstract

v1.5의 구조적 설계에 이어 v1.6에서 확정된 [Lumen Mentis](https://github.com/lumen-mentis) Organization(`lumen-mentis`)은 제품 **Lumen**의 GitHub 조직이며, Codyssey 학습 지원을 첫 적용 사례로 하는 주제 독립·API-first 챗봇 플랫폼을 지향한다. Organization 아래 목표 Repository는 documentation/core/backend/frontend/ui로 확정하고 문서, Python Core Library, REST API Backend, UI Component Library, Web Frontend Application의 책임을 분리한다. Repository는 소스 관리 단위이며 실행 프로세스나 AWS 자원과 반드시 일치하지 않는다. 14일 이내의 B7-1 제출과 실제 품질 확보를 최우선으로 하므로 처음에는 논리적 모듈 분리를 적용하고, 물리적 분리는 안정화 후 팀 승인에 따라 수행한다. 사용자가 Organization 구성 및 팀원 초대 발송을 보고했다. 초대 수락·역할·권한·Repository 존재는 별도 확인 사항이며, 본 설계 개정이 원격 생성·병합·배포를 수행하거나 승인한 것은 아니다.

## 목차

- [1. 최종 구성과 의존성](#1-최종-구성과-의존성)
- [2. 경계 및 정본 관리](#2-경계-및-정본-관리)
- [3. 단계별 전환 계획](#3-단계별-전환-계획)
- [4. 권한과 교차 저장소 협업](#4-권한과-교차-저장소-협업)
- [5. 호환성·릴리스 및 복구](#5-호환성릴리스-및-복구)
- [References](#references)

## 1. 최종 구성과 의존성

확정 Organization은 [`lumen-mentis`](https://github.com/lumen-mentis)이다. 아래 이름은 계획된 전체 경로의 Repository 명칭이며 아직 원격 생성·접근이 확인되지 않은 저장소는 실제 존재를 전제하지 않는다. Repository 이름은 원격 저장소 식별자이며 Python import명·배포 패키지명, 프론트 패키지 배포명과 동일할 필요가 없다. 실제 패키지 식별자·버전은 구현 시 별도 승인 대상이다.

```text
lumen-mentis/
├── documentation   # 요구사항, 설계, 계약 원본, 결정·증거·하네스
├── core            # Python Library
├── backend         # REST API Service
├── frontend        # Web Client Application
└── ui              # UI Component Library
```

| Repository | 책임 | 제외 | 주 담당(슬롯) |
|---|---|---|---|
| documentation | B7-1 원본, 기획·HLD/API/DB/협업·품질, ADR, 제안서/WBS, 증빙 인덱스 | 실행 코드·운영 비밀 | B 설계, D 관리, 전원 기록 |
| core | 챗 엔진, 제공자 Adapter, 문맥·프롬프트 조립, 범용 Profile 명세/안전한 로딩 | FastAPI Router·인증·DB·AWS, 고정 Codyssey 문구 | D 구현/AI, B 설계, C 소비 |
| backend | FastAPI REST API 및 인증/인가, 도메인 서비스·DB Repository, 저장·로그·오류 매핑, 실제 Profile 파일/활성 정책 주입, 배포 설정, 승인된 현재 API 명세 | Frontend 구현, 공용 UI 컴포넌트 | C API/Service, B DB, D 운영 |
| ui | 재사용 가능한 ChatBubble, ChatInput, MessageList, 공통 Button 등 UI Component/Theme, props 및 시각/접근성 테스트 | Router·API Client·쿠키 저장·서비스 고정 문구·AI 키 | A |
| frontend | Web App의 페이지, 라우팅 및 상태, API Client, UI 조합, 공개 허용 Profile 표시 정보, 빌드 | 서버 인증 결정, 비밀·내부 프롬프트, DB 직접 접근 | A, C API 합의 |

Profile 로더 구현의 범용 기능은 Core에 두고, 배포 단위 선택·검증 실패 시 시작 차단·비밀 주입 및 실제 파일 제공은 Backend Composition Root가 책임진다. Core는 Backend를 import하지 않으며, UI Library는 Frontend Application을 import하지 않는다. 공통 UI의 입력·이벤트는 props/callback으로 전달하고 HTTP 호출 및 세션 상태는 Frontend가 처리한다. C는 B의 Repository 계약을 소비하고 저장/권한 결정은 Backend에서 수행한다.

```mermaid
flowchart LR
  D["documentation<br/>설계·결정·계약 기준"]
  F["frontend<br/>Web Application"] -->|"패키지 의존"| U["ui<br/>UI Library"]
  F -->|"HTTP / JSON REST"| B["backend<br/>API Service"]
  B -->|"패키지 의존"| C["core<br/>Python Library"]
  B --> DB[("Database")]
  C --> AI["외부 AI API"]
  D -. "설계 및 추적" .-> B
  D -. "설계 및 추적" .-> F
```

화살표는 소비자에서 제공자 방향의 의존성이다. 문서는 런타임 의존성이 아니다. Mobile/CLI 등 추가 Client는 가능한 후속 적용 사례에 불과하며, 기존 쿠키 기반 인증이 다른 Client를 자동 지원한다거나 토큰 인증 API가 제공된다고 가정하지 않는다. 기존 Web UI와 API는 같은 origin에서 NGINX 정적 자원과 `/api` 프록시로 연결하며 AWS 실행 토폴로지 변경을 요구하지 않는다.

## 2. 경계 및 정본 관리

| 자료 | 기준 |
|---|---|
| B7-1 및 v0.1.1 원본 | documentation의 읽기 전용 스냅샷과 SHA manifest; 원본 수정 금지 |
| 구현용 REST 명세 | 초기 구현 저장소의 Backend 모듈, 분리 이후 backend. 팀 승인 버전·commit/tag·스키마 및 예제 검증값이 정본 |
| 공통 API 가독성 문서 | documentation의 통합 계약 해설. 승인된 스키마의 버전/commit을 참조하고 변경 시 동기화 |
| Client 계약·Mock | Backend의 승인된 동일 계약 버전 또는 immutable snapshot을 사용. 독립 변경 금지 |
| Library Interface | 각각 Core/UI의 공개 import/API/props와 버전 규격. 구현 소비자에 역의존하지 않음 |
| Profile | Backend의 승인된 정적 config. Frontend에는 동일 ID·개정에서 추출한 허용 표시 자원만 배포 |
| 서비스 릴리스 | 릴리스 Issue/manifest에 제품 릴리스 버전·코드명, 앱·Library·Contract·Profile·이미지/빌드 식별값과 증거를 기록 |

v0.1.1 7 HTTP operations 및 3 논리 DB 테이블과 v0.2 제안(27 operations/8 tables)은 기존 설계와 동일하다. Lumen 첫 Major Release 코드명 Australopithecus는 계획 상태이며 실제 제품 버전 번호·tag·릴리스 일자는 미확정이다. 문서 패키지 v1.6·API Contract·Library 버전은 각각 독립적으로 관리한다. v0.2는 G3 완료, G4 승인 및 정식 명세 승인 전 구현하지 않는다. API와 Library 버전은 별개이며, 하나의 코드 Repository 버전이 모든 계약 변경을 자동 의미하지 않는다. 정본의 복제보다 고정 참조/검증 가능한 승인 스냅샷을 우선한다. 구체 경계는 [시스템 설계](03-system-design.md) 및 [통합 API 계약](02-api-contract.md)을 따른다.

## 3. 단계별 전환 계획

| 단계 | 준비·운영 | 다음 단계 조건 |
|---|---|---|
| G0/G1 — 문서·설계 | 확정 lumen-mentis 및 documentation 우선; 초대 수락·실제 접근 권한·공개 범위 확인 후 팀 문서 검토 | 4인 역량·공수·계약 및 모듈 경계 합의 |
| Basic → Baseline | 임시 chatbot-service(전환용 예시 명칭) 단일 개발 Repository에서 backend, core, frontend, ui를 논리 모듈로 격리. 기존 WBS를 병렬 수행 | G2 통합 및 G3 필수 인수, 버전·테스트 증거 |
| Extension(선택) | 기존 기능 회귀가 가능한 범용 모듈만 확장 | G3 완료·G4 승인 및 잔여 일정 확보 |
| 안정화 이후 | Frontend/Backend와 Core/UI Library의 물리적 분리·패키징·소비자 연동 및 권한/CI 점검 | 분리 사전 조건 모두 충족, 4인 승인 및 소비자 회귀 통과 |

G0/G1 팀 역량이 충분하면 Frontend와 Backend를 먼저 물리적으로 분리하는 대안도 허용한다. 임시 chatbot-service는 목표 5개 이름 중 하나가 아닌 전환 방식이며, 임시 저장소 기록/링크는 제거하지 않고 보존·아카이브 계획을 합의한다. **5개 저장소 생성·별도 패키지 배포는 B7-1 인수 조건이 아니다.** D1-D7 Baseline 목표, D8-D14 검증/제출 우선 및 기존 16개 WBS 일정은 변경하지 않는다.

### 분리 Gate(후속 승인)

- 공개 Interface와 모듈 간 방향 확정, 순환 import/서비스 의존 없음, 동일 API 테스트와 UI/Backend E2E 통과.
- GitHub 관리자 승인을 통해 확정 목표 이름과의 일치 여부, 공개 범위, 개별 CI·권한·Package 배포 방법 확인. 문서 Repository를 제외한 개발 Repository는 분리/초기 전환 방식에 대한 팀 합의 없이 선행 생성하지 않음.
- 기존 main의 검증된 commit/tag와 변경 파일 경계, 라이선스·외부 패키지 의존성·민감정보 검사, 이행 방법과 백업/되돌리기 계획 기록.
- 원본 commit·Issue·PR 링크 보존, 이행 복제된 commit을 팀 실적으로 중복 집계하지 않음. 기존 보존 저장소에 최종 Repository 링크와 읽기 전용 안내를 남김.
- Library 빌드/설치 성공, 잠금된 버전으로 실제 소비자 독립 빌드. 승인된 API·Profile 버전 조합, 실행·배포 및 데이터 지속성 회귀 확인.
- 안정화 기간과 안전성 검토 이전에는 추출이나 공개 패키지 게시를 강행하지 않음. 변경은 [협업 규정](05-collaboration.md)의 사람 승인 및 별도 Issue/PR로 추진.

## 4. 권한과 교차 저장소 협업

- 초대 발송은 사용자 보고 기준으로 기록한다. 각 계정의 초대 수락·실제 접근 여부·역할 매핑·권한 범위·보호 설정은 사람이 확인하고 증빙을 남긴다. 기존 팀 초대를 재발송하지 않는다.
- GitHub Free Organization 사용을 권고하고, 공개 여부는 미션 요구·팀 합의·보안·권한 집행 가능성을 비교하여 승인한다. Free에서도 public Repository의 branch protection 적용 가능하나 private 지원에는 플랜 제약이 있음 [1][3].
- D(총괄)를 Owner로, 다른 신뢰 가능한 팀원 1명을 추가 Owner 후보로 두어 권한 연속성을 확보. 나머지 개발자는 실제 필요 저장소의 Write 권한을 원칙으로 적용. B/A/C/D의 책임과 조직 권한은 구분하며, 정책 변경/공개 설정은 인간 관리자만 수행 [2].
- 각각의 저장소에 보호된 main, 독립 인간 리뷰, 필수 CI, 대화 해결 정책을 설정. 설정 불가 시 기능 미지원 자체를 기록하고 지원 플랜·구성 검토 또는 사람 승인 절차로 보완; 보호가 기술적으로 적용되었다고 주장하지 않음.
- WBS 항목별 추적 Issue에서 실행 저장소들을 연결. 각 PR은 현 저장소 작업을 완료하고 cross-repo 작업은 `Part of lumen-mentis/documentation#번호` 등 실제 저장소와 Issue 번호를 명시한 참조 링크를 사용(예시이며 실제 번호는 확인 후 작성). 모든 의존 PR·통합 검증 완료 전 상위 추적 Issue의 자동 종료를 금지한다. GitHub closing keyword의 저장소/기본 브랜치 조건 확인 [4].
- API 변경을 요구하는 Issue는 A/B/C/D 합의 후 Backend 명세 PR, 소비자 조정, 통합 테스트 및 documentation 고정 참조 갱신으로 이어짐. 다른 Repo의 PR이 먼저 완료된 것을 전체 기능 완료로 간주하지 않음.
- 하네스는 [Repository 작업 가이드](../agent/guides/repository-workflow.md)에 따름. 원격 쓰기 승인 범위는 저장소별로 명시. 에이전트는 Merge, auto-merge, main push, 신규 Repository 생성, 보호 정책/운영 배포 직접 변경 불가.

## 5. 호환성·릴리스 및 복구

| 검증 항목 | 규칙 |
|---|---|
| Library 단위 CI | 독립 빌드/단위·Interface 테스트, 역의존 금지 및 버전 검증 |
| Backend CI | 고정 Core 버전 사용, 원본/승인 API 계약 테스트, 인증·DB 격리·Profile·Mock AI 테스트 |
| Frontend CI | 고정 UI 버전 사용, 동일 API schema/Mock 계약 및 공개 메타데이터 검증 |
| 통합 CI | 승인된 정확한 Backend·Frontend 아티팩트 조합으로 same-origin E2E·보안·배포 smoke |
| Release manifest(제안) | Lumen 제품 버전·코드명, 각 Repo 및 commit/tag, Library 버전/lock, API 버전·명세 hash, Profile ID/개정, Frontend/Backend 빌드 또는 이미지 digest, DB schema/migration 상태, 통합 증거 및 승인자 |
| 사람 승인 | 실제 AI 품질·UX·보안·호환 조합·롤백 가능성 검토. 사람만 승인·병합·릴리스/배포 실행 |
| Rollback | 검증된 일관된 릴리스 조합으로 복구; DB 변경은 데이터 복구 가능성 확인 후 승인. 독립적으로 이전 라이브러리만 교체하여 호환을 가정하지 않음 |

초기 monorepo에서도 이 경계를 따라 모듈 단위 테스트와 공동 E2E를 구성한다. 분리 후 각 저장소의 기본 CI 결과는 통합 인수를 대체하지 않는다. 다른 Repository의 최신 main 또는 최신 Package를 무조건 사용하지 않고 승인된 고정 버전/commit으로 빌드한다. 원격 패키지 저장소·토큰·Cross-repo trigger의 도입은 팀 승인과 최소 권한 검증 이후 수행한다. 자세한 품질 기준은 [테스트 및 CI/CD](06-test-quality-cicd.md)를 따름.

## References

- [1] GitHub Docs, [About organizations](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/about-organizations), 조회 2026-12-24.
- [2] GitHub Docs, [Repository roles for an organization](https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/repository-roles-for-an-organization), 조회 2026-12-24.
- [3] GitHub Docs, [About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches), 조회 2026-12-24.
- [4] GitHub Docs, [Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue), 조회 2026-12-24.
- [기획](01-planning.md), [API 계약](02-api-contract.md), [시스템 설계](03-system-design.md), [AWS](04-aws-infrastructure.md), [협업](05-collaboration.md), [품질](06-test-quality-cicd.md), [프로젝트 제안서](project-management/Codyssey-Term-Project-Proposal.md).
- [Lumen Mentis Organization](https://github.com/lumen-mentis) 및 [브랜드 정체성](10-brand-identity.md): 사용자 확정(v1.6, 2026-12-24); 원격 작업·검증 없음.
