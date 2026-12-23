# Lumen Mentis — 브랜드 및 명명 규칙

## Abstract

Lumen Mentis는 인간의 지성과 이해를 돕는 범용 AI 챗봇 플랫폼을 개발하는 GitHub Organization이다. 소프트웨어 명칭은 Lumen으로 확정하며, Codyssey 학습 지원 서비스는 첫 적용 사례로 정의한다. 본 문서는 브랜드의 의미, 로고의 상징, 명칭의 사용 규칙, Repository 및 릴리스 명명 기준을 명시한다. 문서 패키지 개정 v1.6은 브랜드와 조직 정보의 확정을 반영하며 구현·릴리스·운영 배포 완료를 의미하지 않는다.

## 목차

- [1. 브랜드 기본 정보](#1-브랜드-기본-정보)
- [2. 로고와 상징](#2-로고와-상징)
- [3. Repository 명명](#3-repository-명명)
- [4. Version 및 Release 명명](#4-version-및-release-명명)
- [5. 브랜드 자산 운영](#5-브랜드-자산-운영)
- [References](#references)

## 1. 브랜드 기본 정보

| 항목 | 확정 내용 |
|---|---|
| Organization | Lumen Mentis |
| Organization ID | `lumen-mentis` |
| Organization URL | [github.com/lumen-mentis](https://github.com/lumen-mentis) |
| Software / Product | Lumen |
| 영문 슬로건 | *Illuminate the Mind, Enlighten the World.* |
| 국문 의미 | 지성에 빛을 비추고, 세상을 밝히다. |
| 첫 적용 사례 | Codyssey 미션 수행 지원 웹 챗봇 |
| 첫 메이저 릴리스 코드명 | Australopithecus (계획; 실제 릴리스 미확인) |

라틴어 *lumen*은 빛과 광원을 의미하며, 문학적 용례에서는 눈 또는 눈의 빛을 가리키기도 한다 [1]. *mentis*는 정신·지성을 뜻하는 *mens*의 소유격이다 [2]. Lumen Mentis는 지성의 빛이라는 의미를 담은 이름으로 사용한다.

- 프로젝트의 목적: 지식을 제공하고 학습자의 이해·판단·탐구를 지원하는 도구.
- 구현 방향: 특정 학습 주제에 종속되지 않는 범용 Core와 정적 Profile·Prompt 분리.
- 지식 제공 원칙: AI 답변을 무조건적인 진리 또는 완전한 지식으로 표현하지 않으며 근거·불확실성을 구분한다.
- Codyssey는 플랫폼 자체의 명칭이 아니라 첫 번째 특화 Profile 및 적용 사례이다.

## 2. 로고와 상징

<img src="assets/lumen-logo.png" alt="Lumen Mentis 로고: 추상적인 눈과 일출, 별빛, 12개의 모스부호 광선" width="320">

| 요소 | 의미 |
|---|---|
| 열린 두 곡선 | 시야·인식의 확장, 실제 눈 형태의 추상화 |
| 상승하는 태양의 반원 | 지식이라는 빛의 근원 |
| 작은 별빛 | 통찰과 지적 깨달음, 눈동자의 간접적 표현 |
| 검은 배경 | 아직 이해하지 못한 영역 |
| 황금빛 | 지식·지혜와 발견 |
| 12개의 방사형 점과 선 | LUMEN을 나타내는 모스부호 |

아날로그 시계의 12개 시각 방향을 활용하며, 12시부터 시계 방향으로 국제 모스부호의 문자별 구성 요소를 1개씩 배치한다 [3].

| 문자 | 모스부호 | 시각 위치 |
|---|---|---|
| L | `.-..` | 12시, 1시, 2시, 3시 |
| U | `..-` | 4시, 5시, 6시 |
| M | `--` | 7시, 8시 |
| E | `.` | 9시 |
| N | `-.` | 10시, 11시 |

기호는 7개의 점과 5개의 선으로 총 12개이다. 고정된 시각 간격을 유지하기 위하여 국제 모스부호의 문자 간 시간 간격을 시각적으로 표시하지 않으며, 위 표의 구분 규칙에 따라 해석한다. 실제 통신 부호가 아니라 브랜드 그래픽의 표현이다.

## 3. Repository 명명

최종 명칭은 다음과 같다. 실제 생성·접근 승인·보호 설정 상태는 각각 확인이 필요하다.

| Repository | 목표 URL 경로 | 책임 |
|---|---|---|
| documentation | `lumen-mentis/documentation` | 문서·계약 정본 참조·협업·증빙·하네스 |
| core | `lumen-mentis/core` | 범용 AI 챗봇 Core Library |
| backend | `lumen-mentis/backend` | REST API, Business Logic, 인증·DB·Profile 주입 |
| frontend | `lumen-mentis/frontend` | Web Application, API Client, UI 조합 |
| ui | `lumen-mentis/ui` | 공통 UI Component Library |

실행 단위와 Repository 분리는 동일한 개념이 아니다. 세부 의존성과 초기 논리 분리 및 전환 Gate는 [Repository 전략](09-repository-strategy.md)을 따름. 동일한 기능 범위·일정을 유지하며, 별도 Repository의 물리적 생성이나 Package 배포는 팀의 승인 후 진행한다.

## 4. Version 및 Release 명명

| 구분 | 현재 기준 | 규칙 |
|---|---|---|
| 문서 패키지 | v1.6 | 문서 개정 번호. 소프트웨어 버전과 독립 |
| Baseline API Contract | v0.1.1 | B7-1의 승인 계약. 기존 필수 범위 유지 |
| Extension API Contract | v0.2 제안 | 승인 전 구현 금지. v0.1.1 변경으로 간주하지 않음 |
| Lumen 소프트웨어 | 첫 메이저 릴리스 계획: Australopithecus | 실제 버전 번호·tag·릴리스 일자는 팀 승인 및 검증 증거와 함께 확정 |
| Library 및 Profile | 별도 버전 또는 개정 | 호환성 및 승인된 릴리스 조합 기록 |

릴리스 코드명은 인간 지능의 진화에서 영감을 받은 명명 체계이다. 인류 진화는 여러 갈래로 분기된 계통이므로 [4], 릴리스 코드명은 실제 생물학적 직선 진화 순서나 소프트웨어의 지능 수준을 단정하는 표현이 아니다. Australopithecus 이후 코드명은 향후 릴리스 계획에 따라 별도로 합의한다.

## 5. 브랜드 자산 운영

- 최종 로고 파일: [`docs/assets/lumen-logo.png`](assets/lumen-logo.png). 정사각형 PNG.
- 출처: 대화에서 확정한 브랜드 철학 및 모스부호 배치를 바탕으로 생성한 로고 시안. 현재 문서 패키지의 참조 자산으로 복제.
- README 및 제안서의 표제·브랜드 정보는 본 문서를 참조. 세부 서비스 설계 내용이나 원본 계약은 브랜드 변경으로 수정하지 않는다.
- GitHub Organization 프로필 및 이후 Web UI에서 로고를 사용하는 경우 원형·축소 표시 대비와 여백을 확인한다.
- 제공 PNG는 벡터 원본이 아니다. 추후 벡터 변환 또는 색상 변형 시 점·선의 위치, 상징 및 식별성을 유지한다.

## References

- [1] Lewis and Short Latin Dictionary, [lumen](https://cld.bbaw.de/lemma/lat/lumen), Classical Language Dictionary.
- [2] Lewis and Short Latin Dictionary, [mens](https://atlas.perseus.tufts.edu/dictionaries/entry/urn%3Acite2%3Ascaife-viewer%3Adictionary-entries.atlas_v1%3Alat.ls.perseus-eng2-n28694/), Scaife ATLAS.
- [3] ITU-R, [Recommendation M.1677-1: International Morse code](https://www.itu.int/dms_pubrec/itu-r/rec/m/r-rec-m.1677-1-200910-i%21%21pdf-e.pdf), 2009.
- [4] Smithsonian Institution, [Human Fossils](https://humanorigins.si.edu/evidence/human-fossils).
- 사용자 확정 Organization 및 브랜드 대화, 2026-12-24(KST).
- [기획](01-planning.md), [시스템 설계](03-system-design.md), [Repository 전략](09-repository-strategy.md).
