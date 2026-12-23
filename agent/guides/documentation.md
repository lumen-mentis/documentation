# 문서·설계 변경 가이드

## Abstract
문서 형식, 출처, 설계 버전 및 변경 정합성의 기준.

## 목차
- 작성 형식
- 버전과 출처
- 검수
- References

## 1. 작성 형식
- 한국어 본문: 제목, Abstract, 목차, 본문, References 순서.
- 구어체를 피하며 짧은 문장과 개조식·표·다이어그램 활용.
- 설계 값은 확정(원본 미션·계약), 권고(팀 승인 전), 대안, 미결로 구분.
- 제목·목차와 본문 앵커 정합성 유지. 원본 스냅샷, PDF 및 JSON 스키마, YAML frontmatter 필수인 스킬은 원문 형식 유지.
- 설계 변경의 이유, 영향 범위, 대안, 검증, 롤백을 기록. 외부 출처는 URL, 문서명, 해당 부분, 열람일 포함.

## 2. 버전과 출처
- B7-1: docs/references/missions/B7-1.pdf.
- 선행 학습 참조: docs/references/missions/ 및 docs/07-mission-traceability.md.
- 브랜드 기준: [Lumen Mentis](../../docs/10-brand-identity.md)의 제품명 Lumen, 슬로건 `Illuminate the Mind, Enlighten the World.` 및 확정 로고 `docs/assets/lumen-logo.png`. Codyssey는 기존 미션 출처이자 첫 적용 Profile이며 브랜드 전환을 이유로 원본 파일·API·기능 경계를 변경하지 않음.
- Repository 분리 방향: `lumen-mentis/documentation` 문서·원본 보존, Backend(`lumen-mentis/backend`)의 승인된 구현용 명세 버전/commit을 고정 참조. Frontend/Library의 소비자 Contract·Mock과 문서 해설 동기화. [Repository 작업 가이드](repository-workflow.md).
- 문서 패키지 v1.6, API Contract v0.1.1/v0.2(제안), 향후 제품 릴리스 이름 Australopithecus는 별개 식별자이다. 첫 릴리스 이름을 구현 완료나 태그 생성으로 간주하지 않는다.
- v0.1.1 정본: docs/api-contracts/original/; 통합 명세는 가독성 레이어.
- v0.2: docs/references/designs/extended-design-v0.2.md는 참고 초안. 새 스키마/라우트 승인 이전에는 v0.1.1 사용.
- AWS 다이어그램은 실제 구성과 동일해야 하며, 원본 icon deck 출처 및 추출 위치를 기록. 설계와 실 배포 상태를 혼동하지 않음.
- Profile 관련 상세 규격의 기준은 docs/03-system-design.md. 정적 설정 변경은 해당 파일의 버전·변경 근거·검증 결과와 연계하고 계약에 명시되지 않은 공개 필드/권한을 추가하지 않음.

## 3. 검수
- R01~R07 필수 요건별 기능·설계·테스트·증빙 경로 존재 여부.
- Package/Public Interface 및 REST 경계의 방향, Repo별 승인/증거와 Release 호환 조합을 점검. 브랜드·로고·owner/repo가 현 기준과 일치하고 과거 기록과 원본을 변경하지 않았는지 확인.
- HTTP method/path/status, 필드명, 인증/인가, 오류, DB 변환, 문맥 순서, 이벤트명 일치.
- 보안/로그/비용/네트워크/운영 실패 경로 확인.
- git diff --check 및 변경 링크·이미지 파일 확인.
- 실행하지 않은 테스트는 NOT RUN으로 표시. 원본 충돌 발견은 목록에 기록하고 독단 변경 금지.

## References
- [원본 Contract](../../docs/api-contracts/original/README.md).
- [미션지](../../docs/references/missions/B7-1.pdf).
- [참고 개념 반영](../../docs/07-mission-traceability.md).
