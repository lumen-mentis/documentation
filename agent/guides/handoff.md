# 인수인계 기록 규정

## Abstract
다른 에이전트·CLI·PC에서 작업을 재개할 수 있도록, 사용자의 요청 및 작업 결과를 저장소 문서로 기록하는 형식.

## 목차
- 저장 및 파일명
- 필수 항목
- 재개 절차
- References

## 1. 저장 및 파일명

- 위치: agent/handoff/.
- 매 작업 완료 또는 중단 시 YYYYMMDD-HHMMSS-task-title.md (Asia/Seoul 기준 시각, kebab-case 작업 제목). 동일 초 충돌 시 짧은 접미사 추가.
- 해당 작업 브랜치에서 기록하고 변경 PR에 함께 포함. 원격 저장은 승인 범위에 한함.
- 사용자 프롬프트는 원문 보존을 기본으로 하되 비밀/개인정보는 마스킹하고 이유 기재.
- CLI 내부 대화 전체 대신 사용자 지시, 판단 근거, 결과, 증빙을 추적 가능하게 기록.

## 2. 필수 항목

아래 형식을 사용한다. PASS/FAIL/NOT RUN 상태를 구분.

```markdown
# [작업 제목]
## Abstract
[요청과 달성 범위 한 문단]
## 목차
- 사용자 프롬프트
- 작업 환경 및 범위
- 수행 작업 및 결과
- 검증 및 증거
- 결정과 미해결 사항
- 다음 작업
- References

## 사용자 프롬프트
> [사용자 원문; 민감정보 제거 시 표시]

## 작업 환경 및 범위
- KST:
- 담당 역할:
- Repository (owner/repo; 예시 `lumen-mentis/documentation`) / branch / Issue / PR:
- Base SHA / head SHA (알 수 없으면 N/A):
- 문서 개정 / 제품 버전·코드명(예정이면 명시) / Contract version:
- 허용된 범위 / 금지된 범위:

## 수행 작업 및 결과
- 변경 파일:
- 작업 순서:
- 결과 상태: PLANNED / IN_PROGRESS / BLOCKED / READY_FOR_REVIEW / DONE

## 검증 및 증거
| 검증 | 결과 | 증거 |
|---|---|---|
| ... | PASS/FAIL/NOT RUN | ... |

## 결정과 미해결 사항
- 결정 및 근거:
- 미결/위험/차이:
- 원격 변경: URL 또는 없음

## 다음 작업
[재개 조건과 확인 명령]

## References
[관련 문서/이슈/PR/출처]
```

## 3. 재개 절차
1. 현재 remote 및 branch, commit, working tree 상태와 정확한 owner/repo, 변경 승인 범위 확인. 사용자 보고와 확인된 원격 증거를 구분한다.
2. 해당 Issue 및 PR과 최근 handoff의 URL/SHA 일치 여부 확인.
3. 다른 사람의 변경과 열린 리뷰 사항 확인.
4. 미수행 검증과 팀 승인 필요 사항 파악; 오래된 현황을 사실로 간주하지 않음.
5. 사용자에게 재개 계획과 차이 보고 후 승인 범위 내 계속.

## References
- [에이전트 프로토콜](workflow.md).
- [OpenAI, Codex workflow and phase-specific context records](https://developers.openai.com/cookbook/examples/codex/iterating-development-workflows-with-codex) (2026-12-23).
