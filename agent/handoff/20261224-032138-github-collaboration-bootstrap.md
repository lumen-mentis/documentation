# GitHub 협업 초기 구성 및 Git 제외 규칙

## Abstract
원격 documentation의 v1.6 파일 등록 상태를 재확인하고, 협업 규약에 맞춘 GitHub 템플릿과 Git 제외 규칙을 추가하는 작업이다.

## 목차
- 사용자 프롬프트
- 작업 환경 및 범위
- 수행 작업 및 결과
- 검증 및 증거
- 결정과 미해결 사항
- 다음 작업
- References

## 사용자 프롬프트
> 추가해서 push 했다. 이제 repository 다시 확인해보거라.
>
> 그리고 .github에 대한 것이 지금없는데
> 현재 채팅에서 repository 확인 후 작업하여 추가 하고 커밋 및 PR 진행하거라
>
> .gitignore도 함께 작업해라
> 현재 로그인 된 상태이다

## 작업 환경 및 범위
- KST: 2026-12-24 03:21:38
- Repository: `lumen-mentis/documentation`
- Base: `main`, commit `9c0e9bdd8a8882913055314481facd211c7ebd30`.
- Branch: `chore/github-collaboration-setup`. 기존 관련 Issue 없음; 사용자 직접 요청에 따른 초기 구성 예외로 번호 없는 브랜치 사용. 별도 Issue 생성은 권한 범위 밖.
- 문서 v1.6, Baseline Contract v0.1.1 유지, Extension v0.2 제안 유지.
- 승인 범위: `.github/`, `.gitignore`, 작업 기록, 작업 브랜치 Commit 및 PR.
- 금지 범위: main Push, Merge, Approve, auto-merge, 권한/보호 설정 변경, 애플리케이션·서비스 CI/CD 구현 및 배포.

## 수행 작업 및 결과
- 원격 Git Tree 확인: 추적 파일 106개, .agents/ 및 .claude/ 스킬 각각 4개, AGENTS.md/CLAUDE.md 및 문서·원본 Contract·제안서·Excel·로고·handoff 포함. 기존 .github/와 .gitignore 미존재.
- .github/CONTRIBUTING.md, ISSUE_TEMPLATE 3종 및 config.yml, PULL_REQUEST_TEMPLATE.md, CODEOWNERS 초기 템플릿 작성.
- .gitignore에 OS·편집기 임시 파일, 로컬 설정, 환경·인증 파일, 캐시, 로그, 로컬 DB 제외 규칙 추가. 협업 파일 및 참조 문서 형식 보존.
- 원본 계약 및 기존 파일 변경 없이 단일 작업 브랜치에서 PR로 제출할 구성 준비.
- 초기 원격 브랜치 생성 요청은 GitHub API 403 (Resource not accessible by integration)으로 거부되었으며 최초 브라우저 로그인도 실패함. 이후 사용자가 브라우저에서 직접 로그인하여 repository 쓰기 UI를 확인하고 작업 재개. Issue 설정 5ea8eab, Issue 템플릿 37e7c3f, CODEOWNERS a4df35b, CONTRIBUTING 770a51d, PR 템플릿 bcecc78, .gitignore b76222b 커밋 확인. CODEOWNERS 커밋 메시지는 웹 편집기의 자동 제안으로 convention 형식과 다름; 이력 재작성하지 않음. 이 기록 이후 최종 PR 생성 예정.

## 검증 및 증거
| 검증 | 결과 | 증거 |
|---|---|---|
| 원격 main 트리 / 전체 파일 개수 | PASS | base commit, 추적 파일 106개 |
| 기존 .github/.gitignore 및 동일 목적 열린 PR 존재 여부 | PASS | 대상 없음 |
| .agents/.claude 스킬 및 문서 경로 확인 | PASS | Git Tree |
| main 보호 상태 | 미설정 표시 / 상세 NOT RUN | 브랜치 protected=false; 보호 상세 API 403 |
| Git 제외 규칙 | PASS | 임시 Git repo: 제외 10개·유지 11개 경로 check-ignore 확인 |
| Git diff whitespace / YAML | PASS | 임시 Git repo git diff --cached --check, YAML frontmatter/config 파싱 |
| 신규 문서 상대 링크 | PASS | 10개 링크 대상 원격 Git Tree 경로 대조 |
| 사람 계정 및 리뷰어 매핑 | NOT RUN | 팀 승인 대기 |
| GitHub UI에서 템플릿 실제 표시, CI/CD 실행 | NOT RUN | PR Merge 전 및 서비스 구현 전 |
- PR 리뷰 시 GitHub 변경 파일 목록과 원본 파일 보존 여부 확인.

## 결정과 미해결 사항
- 활성 CODEOWNERS 없음. 실제 A~D 계정과 권한 확인 후 승인된 경로로 후속 지정.
- 정의된 사용자 라벨은 아직 확인되지 않으므로 Issue 템플릿에서 자동 라벨 지정 제외.
- 기존 문서 전용 정책으로 Actions 실행 파일 및 배포 추가 제외.
- 공개 자료 게시 권한 및 팀원 초대 수락은 사람 확인 필요.
- 작업 브랜치: chore/github-collaboration-setup. 병합하지 않음.

## 다음 작업
- 작업 브랜치의 변경 파일 9개 확인 후 main 대상 PR 생성.
- PR 내용 검토, 독립 사람 승인 후 사람 Merge.
- 관리자 main 보호 규칙 및 팀원 권한 확인, 팀 합의 후 CODEOWNERS와 필수 CI 검증 구성.
- Merge 후 GitHub Issue/PR 템플릿 표시 확인.

## References
- [협업 규약](../../docs/05-collaboration.md)
- [품질 및 CI/CD](../../docs/06-test-quality-cicd.md)
- [GitHub 가이드](../guides/github.md)
- [handoff 가이드](../guides/handoff.md)
