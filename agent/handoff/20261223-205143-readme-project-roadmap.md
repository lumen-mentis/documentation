# README 프로젝트 설계 방향 추가

## Abstract
프로젝트의 Basic → Baseline → Extension 단계적 방향성을 루트 README에 시각적으로 추가하고 전체 문서 패키지의 새 버전을 제공한다.

## 목차
- 사용자 프롬프트
- 작업 환경 및 범위
- 수행 작업 및 결과
- 검증 및 증거
- 결정과 미해결 사항
- 다음 작업
- References

## 사용자 프롬프트
> 시스템 설계방향은 프로젝트의 전체적인 단계적 방향성 간결하게 보여주는 것 같다. 이것은 README.md에 들어가면 좋겠구나.

첨부 이미지: 이전 응답의 Basic/Baseline/Extension 설계 방향 카드.

## 작업 환경 및 범위
- KST: 2026-12-23 20:51:43
- 담당 역할: 문서 정리 및 패키징
- Repository / branch / Issue / PR: 원격 변경 없음
- Base SHA / head SHA: N/A (ZIP 문서 작업)
- Contract version: v0.1.1 기준, v0.2 제안 유지
- 허용 범위: README 프로젝트 방향 및 인수인계 기록 수정. 기존 설계·계약 변경 금지.

## 수행 작업 및 결과
- 변경 파일: README.md, 본 인수인계 기록.
- 기존 목차에 프로젝트 설계 방향 항목 추가.
- GitHub Markdown용 Mermaid 세로 로드맵 추가, 7/3 및 27/8 수치와 팀 승인 조건 표기.
- 기존 8개 문서와 원본 Contract 및 참고자료 유지.
- 문서 패키지 v1.1로 제공.
- 결과 상태: DONE (문서 편집 및 패키징).

## 검증 및 증거
| 검증 | 결과 | 증거 |
|---|---|---|
| 설계 수치 일치 | PASS | 시스템 설계의 Baseline 7 operations/3 tables, Extension 27 operations/8 tables |
| 기존 파일 보존 | PASS | v1.0 ZIP과 README 및 이 기록을 제외한 전 파일 바이트 대조 |
| ZIP CRC 검사 | PASS | v1.1 ZIP의 testzip() |
| GitHub의 실제 Mermaid 렌더링 | NOT RUN | GitHub 원격 저장소 변경 없음 |

## 결정과 미해결 사항
- Mermaid 사용으로 이미지 대신 편집 가능한 다이어그램 원문을 README에 유지.
- Baseline이 이미 구현 완료된 것으로 오인되지 않도록 필수 요구사항 충족 목표로 표기.
- v0.2는 팀 합의가 필요한 제안 단계.
- 원격 변경: 없음.

## 다음 작업
README에서 로드맵 확인 후 팀의 Baseline 범위 합의 및 개발 단계 준비. 필요한 경우 GitHub PR로 반영.

## References
- [시스템 설계](../../docs/03-system-design.md)
- [프로젝트 기획](../../docs/01-planning.md)
- [README](../../README.md)
