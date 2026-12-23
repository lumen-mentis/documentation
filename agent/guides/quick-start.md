# CLI 에이전트 Quick Start

## Abstract
확정된 Lumen Mentis Organization의 최초 documentation Repository에 문서 하네스를 배치하고 Codex 또는 Claude Code에서 안전하게 사용하는 절차. 기존 저장소와 원본 계약 저장소를 구분한다.

## 목차
- 준비 및 설치
- 최초 실행
- 스킬
- 검증 및 제약
- References

## 1. 준비 및 설치

1. Organization은 [lumen-mentis](https://github.com/lumen-mentis)로 확정되었고 사용자 보고에 따라 팀원 초대가 진행되었다. D/관리자(사람)는 초대 수락, 실제 계정·역할·권한, 저장소 공개 범위와 원본 자료의 공개 가능성을 확인한다. 확인 전 G0 완료 처리 금지.
2. 사람이 `lumen-mentis/documentation`을 생성하거나 실제 존재 여부를 확인한다. 빈 저장소에 첫 기준 커밋이 필요한 경우 관리자가 원본·공개 범위 검토 후 직접 초기 반영한다. 기존 이력이 있으면 덮어쓰기 없이 문서 작업 브랜치 및 PR을 사용한다. 초기 반영 후 팀 작업 전 main 보호·권한 규칙을 적용 및 확인한다. 에이전트는 생성·초기 main push·보호 설정·승인·병합을 수행하지 않는다.
3. 나머지 최종 명칭은 `core`, `backend`, `frontend`, `ui`이다. 구현 승인 이후 필요할 때 임시 chatbot-service 내 논리 모듈을 사용할 수 있으며 실제 물리 분리 시점은 후속 승인 대상이다. [Repository 작업 가이드](repository-workflow.md). bs7703/B7-1은 **계약 조회 출처**로만 사용하며, 사용자 확인 없이 쓰기 대상이라고 간주하지 않는다.
4. 실제 접근 승인된 대상 저장소를 로컬에 clone하고 현재 브랜치, clean 상태, remote를 확인한다.
5. 압축을 임시 디렉터리에 풀고 기존 README, AGENTS.md, CLAUDE.md 및 docs를 비교한다. 파일 충돌 시 덮어쓰지 않고 별도 문서 작업 브랜치에서 합친다.
6. 문서 전용 v1.6 ZIP의 `documentation/` 내부를 `lumen-mentis/documentation`의 루트 기준으로 배치한다(숨김 디렉터리 포함). 향후 구현 repo에서는 해당 repo의 실제 로컬 진입점과 공통 가이드 버전 참조를 승인된 작업으로 정리하며 전체 패키지 복제 금지. 기존 구현 또는 CI 파일은 삭제하지 않는다.
7. Git과 GitHub CLI, Codex CLI 또는 Claude Code를 설치한 상태에서 아래 읽기 전용 확인을 수행한다.

```bash
git status --short
git remote -v
git branch --show-current
git --version
gh --version
gh auth status
gh api user --jq .login
gh repo view lumen-mentis/documentation --json nameWithOwner,url,visibility,defaultBranchRef
```

- 인증이 없다면 사용자 본인이 gh auth login을 수행하고 계정·권한을 확인한다.
- 토큰, 키, 비밀번호를 에이전트 대화에 붙여넣지 않는다. 권한 상승을 자동 시도하지 않는다.
- GitHub 조직·저장소 정책에 따라 접근 가능 여부가 달라진다. 조회 실패 시 존재 여부 또는 권한 부족의 원인을 확인하기 전 저장소가 없다고 단정하지 않는다.

## 2. 최초 실행

프로젝트 루트에서 사용자가 선택한 CLI 실행: codex 또는 claude.

첫 프롬프트 예시(두 CLI 공통):

> README.md, AGENTS.md 또는 CLAUDE.md, agent/guides/workflow.md를 읽고 `lumen-mentis/documentation`의 초기 상태를 audit하라. Lumen 브랜드와 문서 v1.6, 계획된 첫 릴리스 Australopithecus, B7-1 요구사항과 원본 Contract v0.1.1을 구분하라. 현재 GitHub 계정, 실제 저장소 존재·권한·기초 이력을 읽기 전용으로 확인하라. 팀원 초대 수락·계정 역할·main 보호 확인과 팀 승인 여부를 미확인 사항으로 구분해 보고하라. 최종/과도기 모듈 경계, 승인된 API 및 패키지 버전을 확인하라. 구현/외부 쓰기/repo 생성/merge는 금지한다. 발견 사항과 팀 합의가 필요한 결정을 표로 보고하고 agent/handoff에 작업 기록을 남겨라.

후속 예시:

> Issue #N을 읽고 요구사항, 담당자, 인수조건, 원본 계약 영향, 테스트 계획을 요약하라. 아직 구현하거나 원격을 변경하지 말라. 문서 변경 계획과 PR 제목·본문 초안을 작성하라.

사용자가 승인한 원격 작업 예시:

> lumen-mentis/documentation의 Issue #N에 승인된 테스트 계획 댓글을 게시하라. 실제 Issue 번호 확인 후 댓글 한 건 외 어떤 원격 변경도 하지 말라. 게시 후 URL과 handoff를 기록하라.

## 3. 프로젝트 스킬

| 스킬 | 목적 |
|---|---|
| term-doc-audit | 미션·계약·문서 간 정합성 및 요구 추적 검수 |
| term-github | Issue/PR 읽기, 승인된 쓰기와 댓글, 리뷰 초안 작성 |
| term-quality-gate | 테스트 증빙과 출시 기준 검토; 실제 배포·Merge 금지 |
| term-handoff | 맥락·작업·증거·다음 단계 기록 |

- Codex 프로젝트 스킬: .agents/skills/<name>/SKILL.md. 스킬 이름으로 요청하거나 설치된 버전의 스킬 선택 UI를 활용.
- Claude Code 프로젝트 스킬: .claude/skills/<name>/SKILL.md. 예: /term-doc-audit.
- 스킬 감지가 되지 않으면 해당 SKILL.md를 직접 읽도록 지시한다.
- CLI 기능/플래그는 버전에 따라 달라질 수 있음. 개인 스킬 저장소에 설치하거나 동기화하는 작업은 포함하지 않음.
- 하위 에이전트 기능이 제공될 경우 [하위 에이전트 가이드](subagents.md) 적용. 없는 경우 동일 역할을 순차적으로 수행.

## 4. 검증 및 제약

- 원격 읽기·쓰기 권한과 저장소 설정을 사용자가 확인할 것.
- 에이전트는 초안·댓글·문서 PR에 사용하되 승인·병합·배포는 인간 담당.
- 원본 계약 변경은 원본 정본과 변경 제안을 구분한 별도 PR에서 진행.
- 이번 패키지는 규칙·스킬의 문서 구성까지 제공하며 CLI 실행, 실제 저장소 개설, 초대 수락, 계정 연결, 보호 설정 및 실제 쓰기는 검증하지 않음.

## References
- [OpenAI, Codex prompting guide — AGENTS.md](https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide) (2026-12-23).
- [OpenAI, project skill directories](https://developers.openai.com/api/reference/cli) (2026-12-23).
- [Claude Code, large codebases/project skills](https://code.claude.com/docs/en/large-codebases) (2026-12-23).
- [GitHub CLI, auth status](https://cli.github.com/manual/gh_auth_status) (2026-12-23).
- [팀 협업 정책](../../docs/05-collaboration.md).
- [Repository 작업 가이드](repository-workflow.md), [브랜드](../../docs/10-brand-identity.md).
