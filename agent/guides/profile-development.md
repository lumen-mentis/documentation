# Profile 기반 개발 가이드

## Abstract

Core의 주제 독립성과 설정 기반 특화를 유지하기 위한 CLI 에이전트의 개발·검토 기준. 구현은 별도 사용자 지시 및 팀 합의 이후에만 진행한다.

## 목차

- 1. 공통 개발 경계
- 2. Profile 변경 규칙
- 3. 검증 및 인수인계
- References

## 1. 공통 개발 경계

- 정본은 [시스템 설계](../../docs/03-system-design.md)의 Profile 상세 규격과 [공개 API 계약](../../docs/02-api-contract.md).
- Lumen은 범용 제품이다. Basic은 `general`, Baseline은 첫 적용 사례인 `codyssey`. Extension은 범용 기능을 추가하며 Profile 선택을 사용자 권한이나 데이터 모델로 간주하지 않음. 브랜드와 예정 코드명 Australopithecus는 Profile ID나 계약 버전을 변경하지 않는다.
- Backend의 Router/Service/Repository와 Core Library의 AI Adapter/Context/Prompt에 미션명·역할별 예외를 하드코딩하지 않음. Profile 로더 및 신뢰된 정책 조립 경계에서 주제 의존성 관리.
- 고정 v0.1.1 계약(7 operation/3 tables), 최근 성공 Q/A 최대 5쌍 유지. 승인된 v0.2에 한해 관리자 문맥 설정 우선.
- Manager/Tutor는 하나의 기존 AI 호출에 구성된 응답 정책이며 API role/권한 필드, 별도 classifier, 외부 도구 실행, 자동 미션 조회를 추가하지 않음.

## 2. Profile 변경 규칙

- 실제 Profile 선택·구성 및 서버 전용 프롬프트는 Backend Composition Root가 소유. 범용 로더/정책은 Core Library로 재사용, UI Library는 표시용 props만 처리, Frontend는 공개 Profile metadata와 API Client를 담당.
- 미래 구현의 설정 경로 예시: `config/application.yaml`, `config/profiles/<profile>/profile.yaml`과 프롬프트 Markdown. 상세 필드 규격은 시스템 설계에 단일 관리.
- 시작 시 허용된 `CHATBOT_PROFILE`만 선택, 필수 파일 및 스키마·경로 검증. 잘못된 값은 실패 처리, 조용한 fallback 금지. 배포당 하나의 Profile; 요청·브라우저·개인별 선택 및 hot reload는 제외.
- 정적 공개 UI 자원은 허용 필드만 투영. 전체 내부 Profile 및 프롬프트는 웹 root/bundle/응답/운영 로그에 포함하지 않음. 비밀값은 환경 변수 및 승인된 비밀 주입 경로에만 둠.
- Profile의 ID·개정 및 검증 결과를 Issue/PR에 기록. 같은 Profile 수정은 검증 및 승인 후 재배포, 이전 버전 복구 계획 확인. 다른 주제 배포는 별도 DB/볼륨 또는 승인된 이전 절차로 격리.

## 3. 검증 및 인수인계

- 기존 WBS 1.2(설계), 2.4(AI Adapter), 3.1(프롬프트·정책), 3.2(통합), 4.1(검증), 4.2(배포)에 포함. 14일 일정 및 G3·G4 우선순위 유지.
- [PF01–PF10 품질 기준](../../docs/06-test-quality-cicd.md#profile-및-core-재사용-검증)에서 해당 범위의 로더, 계약 회귀, 비노출, 실제 AI 답변 평가, 배포·복구 검증 증거를 확보. 실행하지 않은 검증은 NOT RUN.
- D가 Profile 변경을 조정하고 A/C/B가 UI/서비스/DB 영향 경계를 검토. 자동화로 자연어 평가나 독립 인간 승인/Merge를 대체하지 않음.
- 변경 또는 중단 시 [handoff 규정](handoff.md)에 사용자 프롬프트, 변경 파일·설정 버전, 검증·제약 및 다음 작업을 기록.

## References

- [프로젝트 기획](../../docs/01-planning.md), [시스템 설계](../../docs/03-system-design.md), [품질·CI/CD](../../docs/06-test-quality-cicd.md), [협업](../../docs/05-collaboration.md).
- [v1.4 사용자 설계 방향 및 변경기록](../handoff/20261224-002810-profile-driven-architecture.md).
- [Repository 작업 가이드](repository-workflow.md), [브랜드](../../docs/10-brand-identity.md).
