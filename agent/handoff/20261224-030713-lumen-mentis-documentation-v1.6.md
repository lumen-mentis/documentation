# Lumen Mentis 브랜드·Organization 확정 및 문서 v1.6 개정

## Abstract

사용자가 확정한 Organization, 제품 브랜드, 슬로건, 모스부호 로고, 첫 메이저 릴리스 코드명 및 Repository 명칭을 v1.5에서 v1.6으로 반영한 기록이다. Codyssey의 첫 적용 사례, B7-1 원본 계약과 단계별 개발 설계, 14일 제안 일정 및 팀 승인 절차를 유지한다. 로컬 문서 전용 패키지 작업이며 원격 변경이나 소프트웨어 출시가 아니다.

## 목차

- 사용자 프롬프트
- 작업 내역 및 결과
- 결정 및 제약
- 검증 및 다음 작업
- References

## 사용자 프롬프트

> 그래. 확정된 Organization, 브랜드, 로고 및 Repository 구성을 기존 문서와 하네스에 반영하여 Codyssey-Term-Project-Documentation-v1.6.zip으로 제공하거라.  
> 일단 최소 팀원은 초대했다  
> documentation 작업 진행

## 작업 내역 및 결과

- v1.5 ZIP을 새 스테이징에 풀고 상위 폴더를 `documentation/`으로 변경; 기존 파일은 삭제하지 않음.
- 프로젝트 리더가 통합 검수 및 [브랜드 정체성](../../docs/10-brand-identity.md)과 승인 로고 PNG를 추가. 로고는 최종 모스부호 시안의 원본 PNG 바이트를 그대로 사용.
- 기획·시스템/Contract·AWS/추적 및 Repository 전략 담당, 협업/품질/하네스 담당, 제안서/WBS 담당 하위 에이전트가 분담하여 병렬 개정.
- Lumen Mentis / `lumen-mentis`, 제품 Lumen, *Illuminate the Mind, Enlighten the World.*, 첫 적용 사례 Codyssey, 첫 메이저 릴리스 계획 코드명 Australopithecus를 문서 전체에 일관되게 반영.
- 최종 Repository 명칭 `documentation`, `core`, `backend`, `frontend`, `ui` 및 정본과 의존성·교차 PR 규칙을 갱신. 초기 통합 Repository는 필요할 때 사용할 수 있는 과도기 방안으로 보존.
- 제안서 개정 5 Markdown 및 PDF(14페이지) 재생성; 브랜드 로고와 문서 v1.6 반영. WBS/Gantt는 기존 16개 작업·14일 제안 일정, 단계별 완료 기준과 수식 유지. 팀원 초대는 사용자 보고이며 전체 G0 완료를 의미하지 않음.
- Codex/Claude Code 초기 audit·저장소 검증·작성 및 GitHub 협업 절차 갱신. 실제 쓰기 대상은 사용자 승인 범위로 제한하고 에이전트의 Merge, auto-merge, 직접 main push, 승인·Repository 생성·권한 변경·실제 배포 금지를 유지.

## 결정 및 제약

- Organization 생성 및 팀원 초대 발송은 사용자 보고. 실제 Repository 생성·초대 수락·권한·역할·main 보호·공개 여부·팀 합의는 미확인.
- 브랜드만 확정되었으며 실제 제품 릴리스/버전 번호·tag·출시 시점은 아직 미확정. 문서 버전 v1.6, Baseline API Contract v0.1.1(HTTP operation 7개, DB 테이블 3개), Extension v0.2 제안(27개, 8개)을 독립적으로 관리.
- Profile 정책과 범용 구현 분리, REST/API-first, AWS 실행 토폴로지 및 요구사항 범위를 변경하지 않음. 실제 구현 착수·분리 시점과 승인 규칙은 그대로 유지.
- 라이선스/자료 공개 가능성과 저장소 공개 범위는 실제 등록 전 사람이 확인. 원본 참고자료는 편집하지 않음.

## 검증 및 다음 작업

- 원본 계약·미션 및 참고 설계·AWS 다이어그램·기존 handoff(72개 파일) 바이트 동일 확인, 신규 브랜드 자산 원본 바이트 동일 확인.
- 기대 최종 Repo 이름과 링크, 문서 제목·Abstract·목차, Codex/Claude Code 스킬 쌍 비교. 원본 확장 설계 참고문서의 기존 상대 링크 두 개(`../schemas/AIContext.schema.json`, `../schemas/AIMessage.schema.json`)는 v1.5에도 해소되지 않았으며 원본 보존을 위해 수정하지 않음.
- 제안서 PDF 14페이지 렌더/시각 검수, 텍스트 확인 및 로고 포함 확인. WBS/Gantt 수식 662개(시트별 533/122/7), 조건부 서식과 Data Validation 보존 확인.
- 최종 ZIP 무결성·스테이징 바이트 대조. 런타임·CI/CD·실제 GitHub 권한 검증 및 배포는 NOT RUN.
- 후속 작업: 관리자가 `lumen-mentis/documentation` 존재·공개 범위·자료 게시 권리·기존 이력을 검토한 후 본 ZIP의 `documentation/` 내부(숨김 디렉터리 포함)를 Repository 루트에 반영. GitHub 초대 수락, 역할·권한·보호 설정과 팀 리뷰/승인을 검증하고 G0/G1을 진행. 첫 CLI 작업은 [Quick Start](../guides/quick-start.md)의 읽기 전용 audit.

## References

- [README](../../README.md), [브랜드 정체성](../../docs/10-brand-identity.md), [Repository 전략](../../docs/09-repository-strategy.md).
- [기획](../../docs/01-planning.md), [시스템 설계](../../docs/03-system-design.md), [협업](../../docs/05-collaboration.md), [품질](../../docs/06-test-quality-cicd.md).
- [제안서](../../docs/project-management/Codyssey-Term-Project-Proposal.md), [일정 관리](../../docs/project-management/Codyssey-Term-Project-Schedule.xlsx).
