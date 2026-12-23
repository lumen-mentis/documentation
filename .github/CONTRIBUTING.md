# Lumen Mentis — GitHub 협업 안내

## Abstract
문서 저장소의 Issue, 작업 브랜치, Commit, Pull Request 및 사람 리뷰 절차. 세부 규약은 협업 문서를 정본으로 사용한다.

## 목차
- 작업 절차
- 형상관리 및 보호
- 검증과 인수인계
- References

## 작업 절차

1. [협업 문서](../docs/05-collaboration.md)와 해당 기획·설계·계약을 확인한다.
2. 기존 Issue/PR을 검색한 후 Issue의 목적, 작업 범위, 담당자, 인수 기준 및 의존 관계를 합의한다.
3. 최신 `main`에서 작업 브랜치를 생성한다. 표준 이름: `docs/<issue>-<slug>`, `chore/<issue>-<slug>`, `feature/<issue>-<slug>`, `fix/<issue>-<slug>`, `test/<issue>-<slug>`, `refactor/<issue>-<slug>`.
4. 승인된 범위만 변경하고 원본 Contract 및 참고자료를 보존한다.
5. `git status --short`, `git diff --check`, `git diff --cached`로 변경 내용을 확인한다.
6. Commit은 `<type>(<scope>): <subject>` 형식을 사용한다. 예: `docs(design): API 경계 설명 보완`.
7. 작업 브랜치를 Push한 뒤 PR 템플릿에 변경 사항, 근거, 검증 증거 및 영향 범위를 기록한다.
8. Issue 전체 해결 시 `Closes #번호`, 부분 작업 시 `Part of OWNER/REPO#번호`를 사용한다. 모든 작업과 통합 검증이 끝나기 전에 상위 Issue를 종료하지 않는다.

## 형상관리 및 보호

- `main` 직접 Push, Force Push, 자동 Merge 및 에이전트의 Approve/Merge 금지.
- 독립된 인간 리뷰어 최소 1명의 승인 및 blocking 의견 해결 후 권한을 가진 사람이 Merge한다.
- API·DB·인증·인프라·배포 정책 변경은 관련 책임자의 추가 검토 대상이다.
- CODEOWNERS와 main 보호 규칙은 팀원 계정 및 실제 권한 확인 후 관리자가 설정한다. 이 저장소의 CODEOWNERS 파일은 현재 활성 규칙 없는 초기 템플릿이다.
- CI 실행 파일 및 상태 체크는 문서 전용 단계의 승인 범위를 확인한 후 별도 작업으로 추가한다. 미구성 검사를 통과한 것으로 표시하지 않는다.

## 검증과 인수인계

- 제목·Abstract·목차·References, 상대 링크, 이미지 및 원본 명세 참조를 확인한다.
- 비밀값·개인정보·환경파일·로컬 DB·과도한 로그를 Commit하거나 Issue/PR에 첨부하지 않는다. `.gitignore`는 보안 경계가 아니다. 이미 추적된 파일은 자동 제외되지 않는다.
- 실제 검증 결과는 PASS/FAIL/NOT RUN으로 구분한다.
- 에이전트는 작업 결과와 원래 요청을 [handoff 규정](../agent/guides/handoff.md)에 맞춰 기록한다.

## References
- [팀 협업 규약](../docs/05-collaboration.md)
- [테스트·품질 및 CI/CD 설계](../docs/06-test-quality-cicd.md)
- [GitHub 접근 및 변경 프로토콜](../agent/guides/github.md)
- [Repository 전략](../docs/09-repository-strategy.md)
