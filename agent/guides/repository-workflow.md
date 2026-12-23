# Repository 경계 및 교차 저장소 작업 가이드

## Abstract

Codex 및 Claude Code가 Lumen Mentis의 문서, Library, 서비스 및 Client에 대한 작업을 안전하게 구분하도록 하는 공통 가이드이다. Organization과 Repository의 최종 명칭은 확정되었고 실제 개설·접근 권한·물리 분리 시점은 확인 및 후속 승인 사항이다. 현 상태는 문서 전용이다.

## 목차

- 대상과 책임
- 작업 프로토콜
- 의존성·릴리스 검증
- References

## 1. 대상과 책임

- 확정 Organization: [Lumen Mentis](https://github.com/lumen-mentis), ID `lumen-mentis`. 제품은 Lumen이며 Codyssey는 첫 적용 Profile이다.
- 최종 Repository 명칭과 경계:

| 의도된 owner/repo | 담당 경계 |
|---|---|
| `lumen-mentis/documentation` | 기획·규약·설계·계약·검증 증거의 정본 |
| `lumen-mentis/core` | 범용 AI Python Library |
| `lumen-mentis/backend` | REST API 및 DB·인증·서비스 구성 |
| `lumen-mentis/frontend` | 웹 애플리케이션·HTTP Client |
| `lumen-mentis/ui` | 범용 UI Component Library |

- 초기에는 사람이 documentation을 구성한다. 구현 승인 후 팀이 필요하다고 판단할 때만 임시 `lumen-mentis/chatbot-service`를 과도기 단일 저장소로 사용한다. 그 경우 내부 논리 모듈 경계를 유지하며 최종 명칭과 혼동하지 않는다. 일정을 희생하여 물리적으로 분리하지 않음.
- 문서 Repository에 기술 규약·원본 계약·승인된 명세의 고정 참조·인수 기록을 유지. 실제 구현용 승인 API 명세는 Backend 소유.
- Core는 Python Library, UI는 Component Library. 각각 Backend·Frontend를 역참조하지 않음. Backend는 인증·DB·서비스·실제 Profile을 책임, Frontend는 API Client·Routing·상태·공개 표시 정보를 책임. REST API 및 승인된 Package Interface만 공유.
- 위 owner/repo는 승인된 명칭과 의도된 대상이다. 실제 개설·URL 응답·계정·접근 범위는 별도 검증 전 성공으로 간주하지 않는다. 팀원 초대는 사용자 보고이며 수락·권한 미확인 상태이다. [Repository 전략](../../docs/09-repository-strategy.md) 참조.

## 2. 작업 프로토콜

1. 작업할 owner/repo, branch, commit, 정확한 Issue/PR 번호, 읽기·쓰기 허용 범위와 승인된 사양 버전을 확인. 다른 Repository 번호가 같더라도 동일 이슈가 아님.
2. 경계 변경 시 종속 소비자 목록·계약 영향·각 변경의 순서를 계획. 공유 tracked Issue와 Repo별 PR의 관계, 파일 담당과 최종 인수 조건을 작성.
3. 각 Repository의 실제 AGENTS.md/CLAUDE.md를 확인. 전체 하네스를 복제하거나 상위 정책을 암묵적으로 override하지 않음. 승인된 공통 가이드의 버전/commit 참조와 로컬 핵심 지침은 초기 분리 과정에서 승인.
4. `OWNER/REPO#번호`로 교차 참조. 예시: `Part of lumen-mentis/documentation#12`를 `lumen-mentis/backend` PR에 기록(번호 및 실제 저장소 확인 후에만 사용). 전체 기능 검증이 남으면 부분/의존 참조만 사용하고 조기 자동 종료 금지.
5. API 변경 시 Backend 정본 명세와 소비자 Mock/API 테스트를 합의 후 함께 갱신. 독단적으로 신규 API 및 DB 변경을 구현하지 않음.
6. 원격 변경은 [GitHub 가이드](github.md)와 명시 승인에 따름. 신규 Repository 생성, 계정/권한 변경·패키지 게시·릴리스·Merge·auto-merge·main 직푸시·배포는 에이전트 직접 수행 금지.
7. 완료/중단 시 Repo별 URL·commit·계약/라이브러리 버전·검증·후속 작업을 [handoff](handoff.md)에 기록. 접근하거나 검증하지 않은 대상은 명확히 표시.

## 3. 의존성·릴리스 검증

- 우선 논리적 모듈 간 import/HTTP 경계의 테스트, 실제 분리 뒤 승인된 고정 버전으로 Library 설치 및 소비자 독립 빌드. latest 추종 금지.
- 각 Repo CI가 통과해도 서비스의 실제 통합/동일 origin Cookie·API·Profile 자산 일치·데이터 지속성 검증과 독립 사람 승인 필요.
- Release manifest(제안)에 제품 버전·코드명(Australopithecus는 첫 출시 계획, 미출시), 문서 개정(v1.6), 별도 API 계약 버전/hash, Profile ID·개정, 4개 구현 Repo의 해당 버전/commit 및 배포 아티팩트/DB migration·검증 기록 연결. 초기 Monorepo는 하나의 commit 및 주요 모듈/아티팩트로 기록.
- 현재 패키지는 개발/CI 실행 파일을 제공하지 않음. 검증 실시 전 NOT RUN. 실제 분리·릴리스·배포를 요구하는 후속 사용자 승인 필요.

## References

- [Repository 전략](../../docs/09-repository-strategy.md), [시스템 설계](../../docs/03-system-design.md), [협업](../../docs/05-collaboration.md), [품질](../../docs/06-test-quality-cicd.md), [브랜드](../../docs/10-brand-identity.md).
- [GitHub Docs, Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue), 2026-12-24.
