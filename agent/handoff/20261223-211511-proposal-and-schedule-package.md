# 제안서 및 프로젝트 일정 관리 워크북 통합

## Abstract
기존 문서 패키지 v1.1의 설계·계약을 유지하고, 개정 제안서 및 팀 협업을 위한 WBS·Gantt Chart 일정 관리 워크북을 패키지에 추가한다. 초기 일정안은 팀 합의를 전제로 하며 실제 일정 확정 또는 구현·배포 완료를 의미하지 않는다.

## 목차
- 사용자 프롬프트
- 작업 환경 및 범위
- 수행 작업 및 결과
- 검증 및 증거
- 결정과 미해결 사항
- 다음 작업
- References

## 사용자 프롬프트
> 이제 Codyssey-Term-Project-Documentation-v1.1.zip을 바탕으로 프로젝트 제안서를 작성하거라

> WBS , Gantt Chart 같은 진행 일정 관련내용이 없네

> WBS와 Gantt Chart는 향후 팀원들과 실제 개발 일정을 관리할 수 있도록 별도의 엑셀 파일로도 제공해라
>
> Codyssey-Term-Project-Documentation 에 포함하여 압축파일로 제공하거라
> @

## 작업 환경 및 범위
- KST: 2026-12-23 21:15:11
- 담당 역할: 문서 패키징, 프로젝트 일정 관리표 구성
- Repository / branch / Issue / PR: 원격 변경 없음
- Base SHA / head SHA: N/A (ZIP 문서 작업)
- Contract version: v0.1.1 기준 유지, v0.2 제안 유지
- 허용 범위: 제안서, 일정 관리 워크북, README 안내 및 인수인계 기록 추가. 기존 설계·계약 또는 구현 변경 금지.

## 수행 작업 및 결과
- 원본 문서 패키지 v1.1을 바탕으로 README 문서 목록 및 일정 관리 절차를 보완.
- 개정 제안서(Markdown/PDF) 및 일정 관리 워크북(Excel)을 `docs/project-management/`에 배치.
- 제안서 5장의 16개 작업 패키지 및 단계별 일정안을 워크북의 일정 관리 기준으로 활용.
- 기존 8개 문서, 원본 Contract 및 참고자료, CLI 에이전트 가이드 유지.
- Excel 탭: Gantt(12주 이동, 필수/전체 진행률, 상태별 표시), WBS(16개 기본 작업, 신규 입력 8개 예약 행, 일차·계획일·실제일·공수·Issue/PR·경고), Milestones(사람의 승인 및 증빙), START.HERE(운영 안내).
- 결과 상태: DONE (문서 패키지 구성 및 로컬 검증 완료)

## 검증 및 증거
| 검증 | 결과 | 증거 |
|---|---|---|
| 원본 파일 보존 | PASS | v1.1 ZIP 파일 목록 및 바이트 대조, README만 변경 |
| 제안서 복사 확인 | PASS | 기존 개정 Markdown 및 PDF와 바이트 대조 |
| Excel 수식·연동·시각 검증 | PASS | 저장 전 작업 상태/날짜/예약 행 변경 및 복원, 4개 탭 렌더 검토, 저장 수식/서식/시트 XML 검사 통과. Microsoft Excel 데스크톱에서의 실행·인쇄 미검증 |
| 최종 ZIP CRC 검사 | PASS | 전체 항목 CRC 및 원본 파일 대조 |
| GitHub 원격 및 개발/배포 검증 | NOT RUN | 문서 작업에 한정, 원격·구현·배포 변경 없음 |

## 결정과 미해결 사항
- 초기 일정은 Baseline 4주, 승인 시 Extension 추가 2주를 가정. Excel 착수일 2027-01-04는 계산을 위한 예시이며 실제 시작일·제출일·개인별 공수는 미확정.
- B7-1의 120시간은 학습 기준 시간이며 팀 총 개발 공수 또는 개인별 투입 공수로 환산하지 않음.
- 실제 팀원 이름 및 GitHub 계정은 A–D 역할에 추후 매핑.
- 상세 일정 확정 및 작업 의존성 분석은 팀 합의 이후 수행. 달력일 방식이며 공휴일 제외, 자동 CPM, 자동 선행 관계 재계산 및 GitHub 동기화는 미지원.
- GitHub Issue/PR과 Excel 워크북은 별도 관리 대상으로 자동 동기화를 구현하지 않음.
- 원격 변경: 없음.

## 다음 작업
팀의 범위·착수일·제출일·가용 공수·역할 합의 후 일정 관리 워크북을 업데이트하고, WBS ID를 기준으로 GitHub Issue·PR의 계획과 증빙을 연결한다. G3 완료 및 G4 승인 전에는 Extension 구현에 착수하지 않는다.

## References
- [프로젝트 제안서 (개정 1)](../../docs/project-management/Codyssey-Term-Project-Proposal.md)
- [일정 관리 워크북](../../docs/project-management/Codyssey-Term-Project-Schedule.xlsx)
- [서비스 기획서](../../docs/01-planning.md)
- [협업 규칙](../../docs/05-collaboration.md)
- [테스트·품질 및 CI/CD](../../docs/06-test-quality-cicd.md)
- [README](../../README.md)
