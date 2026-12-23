# 에이전트 작업 프로토콜

## Abstract
문서 작성 단계의 작업 단위, 승인 게이트, 변경 및 검증 절차를 정의한다. 개발은 후속 사용자의 명시적 요청 이후에만 개시한다.

## 목차
- 작업 범위 및 우선순위
- 실행 흐름
- 상태/게이트
- References

## 1. 작업 범위 및 우선순위

- 순서: B7-1 미션 필수 요건 → 승인된 팀 결정 → 해당 버전 원본 API Contract → 설계/협업/품질 문서 → 에이전트 가이드.
- 충돌 발생 시 임의 선택하지 말고 양쪽 근거를 기술한 결정 Issue 초안 작성.
- 문서 전용 상태: 소스/DB/CI 실행 파일, AWS 리소스 생성·수정, 실제 AI API 호출 금지. 명시적 새 구현 작업이 승인되면 해당 범위만 수행. 최초 documentation 생성·main 반영은 사람만 수행한다. 팀원 초대 보고와 가입·권한·팀 승인 상태는 별개로 검증한다.
- 원본 계약 문서/JSON과 참고자료는 읽기 전용 스냅샷. 승인된 새 계약은 별도 버전과 변경 이력으로 작성.
- Repository 목표 및 단계적 분리: [Repository 작업 가이드](repository-workflow.md). 고정 Organization `lumen-mentis`, 초기 `documentation`, 최종 `core/backend/frontend/ui`. 실제 접근·승인된 owner/repo, 브랜치 및 Contract/Package Version, 영향받는 소비자와 교차 PR을 확인. 물리 분리는 별도 승인.
- 사용자 확정 방향: Lumen은 주제 독립 제품, Core는 주제 독립, 특화는 정적 Profile. 승인된 구현 작업에서 [Profile 개발 가이드](profile-development.md)와 [시스템 설계](../../docs/03-system-design.md)를 준수한다. 브랜드와 제품 릴리스 코드명은 [브랜드 문서](../../docs/10-brand-identity.md)를 참고하고 API Contract 버전과 구분한다.

## 2. 실행 흐름

| 단계 | 에이전트 | 인간/팀 게이트 |
|---|---|---|
| Intake | 요청 원문, 정확한 대상 저장소/Issue/PR, 승인된 API 및 Package 버전과 예상 결과 확인 | 불명확하거나 충돌 시 확인 |
| Audit | 관련 문서·원본 명세·실제 Git 상태, 최신 리뷰 확인 | 결정 누락 시 승인 요청 |
| Plan | 작업 단위, 담당·의존성·인수 조건, 읽기/쓰기 파일, 검증 명시 | 범위/인터페이스/비용/원격 쓰기 승인 |
| Work | 승인 범위에서 해당 브랜치의 문서 변경 | 타인의 변경 발견 시 중단/협의 |
| Verify | 문서 링크, 형식, 규격·요구사항 추적, git diff --check 및 증거 확보 | 책임 담당자 리뷰 |
| Handoff | 결과/미해결/검증/다음 단계 기록 | 승인된 경우 PR 생성 또는 댓글; 인간만 리뷰 승인/병합 |

## 3. 상태/게이트

- PLANNED: 아직 변경 미실행.
- IN_PROGRESS: 범위 승인 후 작업 중.
- BLOCKED: 근거 불충분, 인증/권한 실패, 충돌 또는 외부 작업 확인 대기.
- READY_FOR_REVIEW: 검증 증거와 handoff 완료. 승인 및 병합을 의미하지 않음.
- DONE: 인간 승인 및 필요한 PR 병합 여부가 실제 GitHub에서 확인된 상태. 로컬 완료와 구분.

병렬 작업은 파일 책임 구역을 나누고 [subagents.md](subagents.md)를 적용한다. 업무 완료 또는 중단 시 [handoff.md](handoff.md)를 적용한다.

## References
- [기획](../../docs/01-planning.md), [통합 계약](../../docs/02-api-contract.md), [협업](../../docs/05-collaboration.md), [품질](../../docs/06-test-quality-cicd.md).
- [OpenAI, Iterating Development Workflows with Codex](https://developers.openai.com/cookbook/examples/codex/iterating-development-workflows-with-codex) (2026-12-23).
