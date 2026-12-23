# Term Project 문서·하네스 초안 작성

## Abstract
사용자가 요청한 B7-1 기획·계약 정리·시스템 설계·AWS 인프라·협업·품질·CLI 하네스를 통합 문서 패키지로 작성. 팀 검토용 문서만 작성하였으며 애플리케이션 개발 및 GitHub 원격 쓰기는 수행하지 않음.

## 목차
- 사용자 프롬프트
- 작업 환경 및 범위
- 수행 작업 및 결과
- 검증 및 증거
- 결정과 미해결 사항
- 다음 작업
- References

## 사용자 프롬프트

> Codyssey Term Project 개발을 위한 기획·설계·협업 문서
>
> - 미션지: @B7-1.pdf
> - Contract: https://github.com/bs7703/B7-1/tree/main/chatbot-api-contracts-main/chatbot-api-contracts
> - 주제: 코디세이 미션 수행을 위한 챗봇 서비스 (매니저 및 튜터 역할 수행)
> - 참고자료: @pdf.zip
> - AWS Architecture Icon Deck: @AWS-Architecture-Icons-Deck_For-Light-BG_07312025.pptx @AWS-Architecture-Icons-Deck_For-Dark-BG_07312025.pptx
>
> 0. 문서의 형식
> - 모든 문서는 제목, 문서의 요약(Abstract), 목차 로 시작한다.
> - 인터넷 검색 등을 통하여 외부에서 참고할 수 있는 사항은 인용을 하며 문서의 마지막에 해당 문서에 대한 Reference를 작성한다.
> - 사람이 한 눈에 알아보기 쉽도록 가독성을 고려한다.
>   - 지나치게 긴 문장으로 문서를 작성하지 않는다.
>   - 개조식 구성을 활용하여도 좋다.
>   - 문서 내부에서는 합니다, 했습니다 같은 구어체는 사용하지 않는다.
>
> 1. 기획 문서 작성
> - 미션지와 주제를 확인 후 "웹 기반 AI 챗봇 서비스 개발 프로젝트"를 위한 기획 문서를 작성하여라
> - 필수 요구사항을 간추리고 최소 기능을 추려서
>   - baseline 기획안을 구성하여라(@baseline-design-v0.1.1.md 을 참고한다.)
>   - 그 후, baseline 기획안으로부터 확장 되는 extention 기획안을 작성한다. (@extended-design-v0.2.md 을 참고한다.)
>
> 2. Contract 가독성 작업
> - 내 눈에는 Contract 문서가 읽기 불편하다. 상당히 가독성이 떨어지는 것 같다.
> - 사람이 읽기 쉽도록 가독성이 좋아진 버전의 Contract 문서를 작성한다.
>
> 3. 설계 문서 작성
> - 미션지, 기획 문서, Contract를 기반으로 설계 문서를 작성한다.
> - 설계 문서는 세 단계로 구성한다.
>   - Basic) 주제와 무관하게 AI 챗봇 서비스를 위하여 필요한 설계
>   - Baseline) 주제를 고려할 때 Basic에서 확장되는 AI 챗봇 서비스 설계
>   - Extention) Baseline에서 확장하여 서비스의 품질을 높이는 설계
> - AWS 환경을 고려할 때 인프라 및 아키텍처도 설계한다.
>   - Diagram 작성은 AWS Architecture Icon Deck을 기반으로 한다.
> - 참고자료에 내용들을 모두 확인 후 각 미션에서 의도한 핵심 개념을 가능하면 고려하여 설계한다.
>
> 4. 협업 문서 작성
> - 본 Term Project는 팀으로 수행되는 미션이며 총 4명의 팀원이 역할에 따라 책임을 갖고 협업하여 개발한다.
> - 협업을 위한 규칙, 프로토콜, 등 협업에 필요한 것을 정의하는 협업 문서를 작성한다.
> - 여기는 당연히 GitHub 을 위한 협업은 필수로 들어가야한다.
>   - 커밋 메시지 규칙, Issue 규칙, PR 규칙, 리뷰 및 승인 규칙 등이 필요하다.
> - @pdf.zip 에서 관련 도움되는 내용이 있다면 참고한다.
>
> 5. 테스트 문서 작성
> - AI 챗봇 서비스를 실제 배포한다면 품질은 대단히 중요한 이슈이다.
> - 개발 과정에서 필요한 테스트들을 레벨·단계에 따라 정의한다.
>   - Unit Test 를 포함하여 필요한 테스트들과 규칙을 나열한다.
> - 품질 보증(QA)과 품질 관리(QC)를 위한 규칙을 작성한다.
> - CI / CD 파이프라인을 설계한다.
> - 가능한 부분을 자동화 하여 Human Resource가 불필요하게 낭비되지 않도록 한다.
>   - 자동화를 믿어도 되는 부분은 자동화를 하고
>   - 자동화를 믿을 수 없는 부분은 사람이 최종 검수를 수행하도록 한다.
>
> 작업에는 하위 에이전트를 적극적으로 활용한다. 에이전트들의 구성은
> - 프로젝트 리더, 기획자, 디자이너, 개발자, 아키텍트, 데이터베이스 전문가, 네트워크 엔지니어, AWS 전문가 등으로 구성될 수있다.
> - 각 문서에 필요한 에이전트들을 직접 유연하게 구성하여도 좋다.
> - 본 작업에서는 문서들을 만들고 향후 CLI에서 에이전트와 소통하며 작업할 수 있도록 별도의 하네스를 구성한다.
>   - 에이전트는 codex와 claude code를 모두 고려한다.
>   - CLAUDE.md, AGENTS.md는 최대한 간결하게 유지한다.
>     - 구체적인 가이드, 규칙, 등은 agent/guides/*.md에 구성한다.
>     - 향후 에이전트와 소통하며 작업한 내역들은 agent/handoff/*.md에 {날짜와 시간}-{작업제목}.md 로 작성하며 이는 이용자의 프롬프트와 프롬프트에 대한 작업 내역과 결과를 포함한다.
>   - 에이전트는 github에 issue를 읽고 쓰고, PR을 읽고 쓰고, Issue 및 PR에 작성되는 Comment를 읽고 쓰는 등 github를 이용한 협업이 가능해야한다.
>   - Merge는 직접 할 수 없다
>   - 필요한 스킬들은 직접 만들어도 좋다. (나는 아직 어떤 스킬이 필요한지 모른다. 제안 해도 좋다.)
> - 본 작업은 문서를 위한 것을 목적으로 하며 코딩 등 개발을 목적으로 하지 않는다.
> - 개발을 위한 작업은 향후 별도로 지시 할 것이다.
> - 결과물은 zip 형태로
>
> 작업을 시작하자

(첨부 태그 및 공백만 정규화.)

## 작업 환경 및 범위
- 날짜: 2026-12-23 KST (파일명에 기록 시각 포함).
- 역할: Project Lead + 기획/API 계약 전문가 + 시스템/DB/AWS 아키텍트 + 협업/QA 전문가.
- Repository: bs7703/B7-1 (원본 계약 조회만 수행; 개발 저장소 미확정).
- Branch/ref: main (계약 출처) / local package (Git 저장소 수정 없음).
- Issue/PR 및 SHA: 변경 없음, 파일별 원본 SHA manifest 참조.
- Contract version: v0.1.1 정본 및 v0.2 제안.
- 범위: 문서, 다이어그램, CLI 프로젝트 스킬 및 가이드. 구현, 배포 및 GitHub 변경 금지.

## 수행 작업 및 결과
- 기획·가독성 통합 Contract, 3단계 설계 및 AWS 네트워크/스택, 협업·QA/QC·CI/CD 설계 작성.
- B7-1 필수 요구사항 ID 지정 및 선행 13개 미션 학습 요소 매핑.
- GitHub Contract 40개 원본 파일 조회와 해시 확인, 원본/가독성 개선본 분리.
- AWS Light/Dark 아이콘 덱 기반 SQLite와 선택적 PostgreSQL/RDS 도식 작성.
- 공통 가이드·양 CLI 진입점·4개 프로젝트 스킬 제공, 팀 승인 결정 목록 작성.
- 상태: READY_FOR_REVIEW (문서 패키지 작성 및 팀 검토 준비; 팀 승인 없음).

## 검증 및 증거
| 검증 | 결과 | 증거 |
|---|---|---|
| 원본 바이트 Git blob 해시 | PASS | 40개 manifest 및 일치 검사 |
| JSON 구조·메타스키마·참조 | PASS | JSON 27, schema 19, local ref 71 |
| 통합 명세 예시 | PASS | JSON 예시 15개; 7 API 상태 코드 대조 |
| 교차 문서 검토 | PASS (문서 수준) | R01~R07, 7/27 API, 3/8 table, 역할/문맥 일치 확인; 제안 정책 별도 표시 |
| AWS 그림 | 시각 검토 | docs/assets의 Light/Dark PNG 및 SVG |
| 실제 앱·API·DB·AWS·CLI GitHub write | NOT RUN | 문서 전용 단계 |

## 결정과 미해결 사항
- Baseline을 먼저 확정, Extension 미승인. 역할/Frontend/모델/환경 및 세부 운영 수치 등은 팀 검토 대상.
- Merge 금지 규칙 제공; 권한을 기술적으로 강제하려면 팀 저장소 정책 및 별도 계정/도구 권한 설정 확인 필요.
- 원격 변경: 없음. 실제 구현/테스트/배포 없음.
- [결정 목록](../../docs/08-decision-and-audit.md) 참조.

## 다음 작업
1. README.md 및 01~08 문서 검토.
2. 실제 프로젝트 Repository와 팀원 역할, v0.1.1 Baseline 채택 여부, D01~D13 중 우선 결정 합의.
3. CLI Quick Start에 따라 읽기 전용 audit 시작.
4. 팀 승인된 범위에서 이후 개발 작업은 별도 지시.

## References
- [B7-1](../../docs/references/missions/B7-1.pdf).
- [문서 인덱스](../../README.md).
- [원본 계약](../../docs/api-contracts/original/README.md), [검수](../../docs/08-decision-and-audit.md).
