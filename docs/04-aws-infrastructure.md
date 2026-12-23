# Lumen — AWS 인프라 및 배포 아키텍처 설계

## Abstract

Lumen Mentis(`lumen-mentis`)의 제품 Lumen 및 첫 적용 사례인 Codyssey 주제 Profile을 AWS에서 운영하기 위한 네트워크, 컴퓨팅, 데이터 저장, 보안 및 장애 대응 설계이다. 애플리케이션은 배포 시 단일 정적 Profile을 선택하며 서버 전용 구성과 프론트 공개 자원을 분리한다. 주제 변경은 동일 인프라 아키텍처 내에서 구성·배포 검증으로 처리하되, 대화 기록의 주제 간 격리를 유지한다. 확정 Organization의 documentation/core/backend/frontend/ui 5개 목표 Repository는 코드와 책임의 경계이며 독립 실행 인프라를 요구하지 않는다. 초기 1~2주에는 통합 저장소에 논리적 경계를 확보하고 하나의 서비스 릴리스로 관리한다. Basic, Baseline 및 초기 Extension은 비용과 운영 복잡성을 제한하기 위해 단일 EC2 인스턴스, Docker, NGINX, FastAPI, SQLite 영속 저장소로 구성한다. 향후 분리형 PostgreSQL(RDS)로 이전할 수 있도록 private DB Subnet을 별도로 계획하지만 초기 AWS 자원 생성은 요구하지 않는다. 제공된 AWS Architecture Icons Light/Dark Deck에서 실제 아이콘을 추출한 아키텍처 다이어그램을 사용한다. 아래 값과 운영 목표는 팀 협의용 설계 제안이며 AWS 자원을 생성하거나 요금을 확정한 결과가 아니다.

## 목차

- [1. 배포 아키텍처](#1-배포-아키텍처)
- [2. 네트워크 설계](#2-네트워크-설계)
- [3. 컴퓨팅 및 데이터 저장](#3-컴퓨팅-및-데이터-저장)
- [4. 운영 보안 및 환경](#4-운영-보안-및-환경)
- [5. 배포 및 복구 흐름](#5-배포-및-복구-흐름)
- [6. 가용성·비용·확장 판단](#6-가용성비용확장-판단)
- [7. 장애 진단 및 운영](#7-장애-진단-및-운영)
- [8. 배포 검토 및 승인](#8-배포-검토-및-승인)
- [References](#references)

## 1. 배포 아키텍처

### 1.1 초기 배포 (SQLite)

![AWS EC2, Public Subnet, Internet Gateway, EBS의 기본 인프라 설계](assets/aws-baseline-light.png)

그림 1. Basic/Baseline 및 초기 Extension 배포. 파란색 실선은 Web HTTPS, 초록색 점선은 EC2에서 외부 AI로의 HTTPS 통신, 보라색 점선 Subnet은 향후 확장용 예약 공간을 의미한다. NGINX가 유일한 공개 웹 서비스 진입점이며 AI API 호출은 FastAPI에서 수행한다. Amazon EBS는 EC2에 장착되며 Docker 영속 볼륨 또는 바인드 마운트의 파일 저장 매체이다. 그림의 AZ B 상단은 네트워크·보안 설계 주석이며 별도 운영 자원을 뜻하지 않는다. 정적 Profile의 선택·프롬프트 주입은 FastAPI 컨테이너 내부의 애플리케이션 설계이고, 공개 UI 자원은 NGINX의 기존 정적 자원 경로에서 제공한다. Frontend 및 Backend의 소스 저장소와 패키지 Library가 물리적으로 분리되어도 동일 NGINX와 FastAPI 배포를 유지할 수 있다. 이에 따라 AWS 다이어그램 및 네트워크 토폴로지는 변경하지 않는다.

| 다이어그램 | 밝은 배경 | 어두운 배경 |
|---|---|---|
| 초기 SQLite | [PNG](assets/aws-baseline-light.png) · [SVG](assets/aws-baseline-light.svg) | [PNG](assets/aws-baseline-dark.png) · [SVG](assets/aws-baseline-dark.svg) |
| 향후 PostgreSQL(RDS) 선택안 | [PNG](assets/aws-postgres-optional-light.png) · [SVG](assets/aws-postgres-optional-light.svg) | [PNG](assets/aws-postgres-optional-dark.png) · [SVG](assets/aws-postgres-optional-dark.svg) |

SVG는 텍스트·그룹·연결선과 삽입 아이콘으로 구성된 독립 파일이다. PNG는 렌더링 결과이다. AWS 아이콘 이미지의 도형 내부 편집은 불가능하지만 SVG 편집기에서 연결선·레이아웃·라벨 편집이 가능하다. 아이콘의 출처와 위치는 다음과 같다 [2].

| 아이콘 | Light Deck slide | Dark Deck slide |
|---|---:|---:|
| Client, Server | 28 | 26 |
| Amazon EC2 | 63 | 61 |
| Amazon VPC, Internet gateway | 127 | 125 |
| Amazon EBS Volume gp3 | 147 | 145 |
| Amazon RDS | 82 | 80 |

실제 이미지 객체의 PNG 바이트를 각 Deck에서 추출하여 배경 테마에 맞게 사용했다. AWS 이외의 컴포넌트는 이름을 명시한 일반 상자로 표현했으며 AWS의 관리형 서비스로 오인되지 않도록 한다.

### 1.2 인프라 구성 요소 및 책임

| 구분 | 구성/초기 제안 | 역할 |
|---|---|---|
| Region | 서울 리전 후보; 실제 AWS 계정·예산·모델 호출 지연에 따라 승인 | 서비스 운영 지역 |
| VPC | 10.0.0.0/16 | 네트워크 격리 |
| Public Subnet | AZ A 10.0.1.0/24 | EC2 웹 서비스 |
| Private Subnet | AZ A 10.0.11.0/24, AZ B 10.0.12.0/24 예약, 초기 생성 선택 | 미래 RDS용 주소·AZ 확보 |
| IGW | VPC 연결, Public Subnet 기본 경로 | 인터넷 송수신 |
| EC2 | Linux, 소형 인스턴스 후보(예: 2 vCPU/2~4 GiB 벤치마크 후 선택) | NGINX와 FastAPI 컨테이너 |
| Public IPv4 | Elastic IP 또는 동적 IP와 DNS 갱신 정책 중 선택 | 외부에서 접속 가능한 주소 |
| EBS | 암호화 gp3, root+데이터 볼륨 정책 협의 | OS·데이터·로그 영속 |
| DNS/TLS | 보유 도메인 또는 승인된 도메인·DNS 제공자, 인증서 자동 갱신 | 운영 HTTPS URL |
| 외부 AI API | 제공자·모델 미확정 | 질문·문맥 기반 답변 생성 |

SQLite는 별도 DB 서버가 아니라 EC2 파일 시스템의 DB 파일이다. 초기 RDS, ALB, NAT Gateway, Redis 등은 생성하지 않는다.

### 1.3 Repository와 실행 환경의 경계

목표 5개 Repository 및 의존성 정의는 [시스템 설계 §1.2](03-system-design.md#12-organization-repository-목표-구조)를 따른다. Core/UI는 Library이므로 각각의 Application 빌드에 포함하며 외부 API 또는 별도 EC2·컨테이너로 노출하지 않는다. 문서 Repository도 운영 서비스 실행 구성에 포함되지 않는다.

| Repository (최종) | 빌드 또는 릴리스 산출물 | 초기 AWS 실행 위치 |
|---|---|---|
| documentation | 설계·계약·검증·승인 기록 | GitHub 문서 관리, 운영 런타임 없음 |
| core | 버전 고정 Python Package | backend 이미지/프로세스에 포함 |
| backend | FastAPI 이미지, 승인된 API 명세·서버 Profile 설정 | EC2 내부 Docker network |
| ui | 버전 고정 UI Package | frontend Web 빌드에 포함 |
| frontend | 정적 Web 빌드 및 승인된 공개 Profile 정보 | NGINX 정적 경로, 실행은 Browser |

초기에는 `lumen-mentis/documentation`과 임시 `chatbot-service` 통합 Repository(전환용 예시 명칭) 내 각 논리 모듈을 사용하며 동일 commit으로 빌드한다. 팀 준비 시 Frontend와 Backend 작업 공간을 조기에 물리 분리할 수 있다. 이후 Library 추출과 독립 빌드는 G3 이후 안정화·팀 승인·종단간 및 복구 시험을 조건으로 하며 14일 제출 기간의 신규 필수 작업이 아니다. GitHub Repository 분리 자체를 이유로 퍼블릭 Backend 포트, Cross-origin 구성, ALB, 다른 도메인 또는 추가 EC2를 도입하지 않는다.

Lumen의 첫 Major Release 코드명 Australopithecus(계획)는 문서·API·Package 버전 및 AWS 리소스 이름과 독립이다. 제품명·로고 확정은 도메인, 운영 비용, AWS 리소스 생성 또는 실제 배포 승인을 의미하지 않는다.

서로 다른 애플리케이션 소스에서 빌드한 정적 자원과 Backend 이미지도 동일 릴리스에서 선택·검증하여 제공한다. Browser는 같은 HTTPS 출처에서 정적 UI와 `/api/*`를 이용하므로 기존 cookie·Origin 정책을 유지한다. 외부 모바일/CLI Client는 장래 가능성이며 기존 인증 방식 외의 접속·인증을 자동으로 지원한다고 가정하지 않는다.

## 2. 네트워크 설계

### 2.1 주소 및 라우팅

| Subnet / Route Table | Destination | Target | 설명 |
|---|---|---|---|
| Public app subnet A | 10.0.0.0/16 | local | VPC 내부 통신 |
| Public app subnet A | 0.0.0.0/0 | IGW | 외부 목적지 통신 |
| Private DB subnet A/B (향후) | 10.0.0.0/16 | local | 앱-DB 및 VPC 내부 통신 |
| Private DB subnet A/B (향후) | 0.0.0.0/0 | 없음 | 직접 인터넷 경로 없음 |

- Public Subnet에 배치하는 것만으로 외부 접근이 가능해지지 않는다. EC2 Public IPv4/EIP, IGW 연결과 해당 Route Table, Security Group, OS 방화벽 및 서비스 listen까지 필요하다 [3].
- Route Table은 목적지 기준 경로를 선택한다. 외부의 요청을 받아도 응답의 목적지가 외부 IP이므로 Public Subnet의 IGW 기본 경로가 요청·응답의 완결에 필요하다.
- IPv4 Public/EIP는 EC2 내부 Private IPv4에 대응하는 AWS 네트워크 변환으로 처리하며 Linux NIC에 Public IPv4를 직접 설정하지 않는다.
- EC2 → 외부 AI API 연결 역시 Public IPv4와 IGW, DNS 및 outbound HTTPS 허용이 필요하다.
- 제시된 배치에서는 백엔드가 Public Subnet에 있고 Docker 내부 포트를 공개하지 않으므로 NAT Gateway가 필요 없다. 향후 앱을 Private Subnet에 둘 경우 외부 AI 호출의 별도 egress 설계(NAT Gateway·NAT instance 또는 제공자의 private endpoint가 실제 지원되는 경우)가 필수이다.

### 2.2 Security Group / NACL

| SG-App 규칙 | 프로토콜/포트 | Source / Destination | 이유 |
|---|---|---|---|
| Inbound | TCP 443 | 0.0.0.0/0 | 외부 HTTPS |
| Inbound (필요 시) | TCP 80 | 0.0.0.0/0 | HTTP→HTTPS redirect 및 ACME HTTP-01 사용 시 |
| Inbound (SSH 사용 시) | TCP 22 | 관리자 고정 IP /32 또는 승인 대역 | 제한된 관리 접속; 가능하면 닫고 SSM 사용 검토 |
| Inbound | TCP 8000, 5432 | 허용 없음 | FastAPI와 DB 직접 공개 금지 |
| Outbound | TCP 443 | AI API, OS/컨테이너 저장소에 필요한 승인 목적지 | AI 호출, HTTPS 업데이트 등 |
| Outbound (필요 시) | TCP 80 | 승인된 업데이트 목적지 | HTTPS만 가능한 구성이라면 제외 |
| Outbound (향후 RDS) | TCP 5432 | SG-DB | PostgreSQL 연결 |

외부 AI DNS 목적지가 변하는 경우 SG는 일반적으로 서비스 URL/FQDN 자체를 출발지·목적지로 지정하지 않는다. 운영 초기 HTTPS egress를 허용하되 더 강력한 목적지 통제가 필요하면 별도 egress proxy/firewall을 검토한다. DHCP/DNS resolver, 시간 동기화, 패키지·인증서 갱신 경로를 실제 배포에서 점검한다.

- SG는 Stateful이며 허용된 세션의 응답 트래픽은 별도의 응답 포트 개방 없이 허용된다 [4]. 다만 SG가 수신을 허용하는 것과 route가 존재하는 것은 별개 조건이다.
- NACL은 Stateless이다. 초기에는 기본 NACL을 유지하고 SG와 OS 권한을 중심으로 제한한다. 별도 NACL을 도입할 경우 요청 포트 및 반환 ephemeral port가 양방향으로 적절히 허용되어야 한다.
- OS 방화벽과 Docker port mapping의 동작을 실제 외부 연결로 점검한다. 호스트 방화벽만 믿고 FastAPI 포트를 publish하지 않는다.
- IPv6는 별도 주소·라우팅·SG를 승인하기 전에는 활성화하지 않는 제안이다. 도메인 AAAA 설정 또한 검증 없이 생성하지 않는다.

### 2.3 실제 요청·응답 흐름

1. Browser에서 도메인 DNS 조회 → EC2 Public IPv4/EIP를 획득.
2. HTTPS 443 TCP/TLS 세션 수립. IGW 및 SG-App을 통과하여 NGINX로 연결.
3. NGINX가 Web UI를 반환하거나 /api 요청을 내부 Docker Network의 FastAPI `8000` 포트로 전달.
4. FastAPI가 DB에서 인증·최근 기록을 확인하고 AI API를 HTTPS로 호출. 외부 AI 응답은 동일 네트워크 연결로 반환.
5. FastAPI가 SQLite 저장 커밋 후 표준 JSON을 NGINX를 통해 브라우저에 반환. EC2에서 브라우저 IP로 향하는 트래픽은 IGW 기본 경로 사용.
6. 요청 ID를 API 응답 및 로그로 연결한다. NGINX에서 생성한 오류(예: 502/504)는 FastAPI와 별도 계층 오류이므로 애플리케이션의 공통 오류 응답과 구별하고 가능한 범위에서 안전한 JSON/안내로 매핑하는 정책을 승인한다.

## 3. 컴퓨팅 및 데이터 저장

### 3.1 컨테이너와 배치

| 서비스 | 이미지/역할 | 포트/데이터 |
|---|---|---|
| nginx | Web 정적 자원(승인된 공개 Profile 투영 포함) + HTTPS + reverse proxy | 호스트 443; 80 선택, 인증서 read-only mount; 서버 Profile/config mount 금지 |
| backend | Python/FastAPI; uvicorn, 기동 시 승인된 서버 Profile 검증·AI Adapter 주입 | Docker network 8000만 노출, 호스트 publish 금지; 서버 전용 구성은 Web root 밖 읽기 전용 |
| SQLite | backend 프로세스가 접근 | EBS 상의 영속 mount `/data/app.db` 예시; 배포별 DB 격리 |

개발 브랜치별 이미지 빌드, 릴리스 image digest/commit SHA 및 빌드 자원 식별자를 기록하고 같은 검증 이미지·자원을 staging과 production에 사용하는 흐름을 제안한다. 초기 통합 commit에서는 Core/UI 논리 모듈도 함께 고정하며 물리 분리 후 각각 승인된 Package 버전/tag/commit과 잠금 파일을 사용한다. Backend는 Core Library를 포함하되 UI Library에는 의존하지 않고, Frontend Web 자원은 UI Library를 포함하되 Core 구현을 공유하지 않는다. 운영 이미지는 non-root 사용자, 필요한 런타임 구성만 포함, 의존성 고정, 취약점 검사. restart policy와 graceful shutdown 설정. DB 마이그레이션과 deploy 순서는 통합 검수 후 별도 작업한다.

**Profile 배포 및 파일 경계** (정식 구성 명세: [시스템 설계 §3.2](03-system-design.md#32-정적-profile-구성-및-프롬프트-경계))

- 백엔드의 `config/application.yaml` 및 `config/profiles/`는 검증된 릴리스의 불변 이미지 또는 읽기 전용 마운트에 포함한다. 인증정보·AI 키 등 비밀값은 포함하지 않는다. NGINX와 서버 전용 설정 디렉터리를 공유하지 않는다.
- 하나의 배포는 `CHATBOT_PROFILE=general|codyssey` 중 승인된 하나를 선택한다. 사용자별 Profile 선택, 실시간 파일 편집, hot reload는 범위 밖이다. 서버 시작 시 구성 오류·파일 경로 이탈을 검증하고 실패하면 HTTP 요청 수락 전에 종료한다.
- Frontend Web 자원은 빌드 또는 배포 과정에서 Backend 소유의 선택 Profile에서 공개 허용 정보만 투영한 승인된 자원을 사용한다. 배포 전 서버 Profile ID·개정과 정적 자원 ID·개정의 일치를 검증한다. UI Library 자체는 승인 서비스 문구를 하드코딩하지 않는다. Frontend/NGINX의 빌드 컨텍스트·이미지·파일 영역에는 서버 프롬프트 및 Secret을 포함하지 않는다. 설정 원본이나 프롬프트 전문을 전송하는 API를 추가하지 않는다.
- 다른 주제를 새 서비스로 배포할 때는 별도 배포 및 DB/볼륨을 사용한다. 같은 DB 경로에 다른 Profile을 묵시적으로 연결하지 않으며 예외는 승인된 데이터 이행 및 소유권·기록 검증을 전제로 한다. 같은 주제의 프롬프트 개정은 기존 DB·대화 기록을 유지하고 신규 DDL을 요구하지 않는다.

FastAPI는 초기 단일 worker/프로세스 구성으로 시작한다. SQLite 쓰기 동시성과 Extension의 대화방 잠금 가정을 실제 측정한다. CPU/RAM/DB busy 및 지연이 개선되지 않으면 확장 옵션을 검토한다. Server timeout과 프록시 read timeout은 정합성이 필요하다.

| timeout 예시 (팀 승인) | 제안값 | 이유 |
|---|---:|---|
| External AI call | 30 s | fail-fast, 사용자 안내 가능 |
| Backend 전체 요청 예산 | 40 s | 인증·문맥·DB 처리 여유 |
| NGINX upstream read | 50 s | 앱이 AI_TIMEOUT 표준 오류를 반환할 여유 |
| Browser 대기 | 60 s | 프록시보다 길게, 사용자가 취소 가능 |

이는 초기 평가를 위한 제안값이며 AI 제공자 지연/모델 특성, 전체 시간 제한과 예외 동작을 실제 테스트하여 조정한다. Proxy read timeout은 일반적으로 응답 읽기 간격 기준일 수 있으므로 절대 요청 시간 제한의 유일한 수단으로 간주하지 않는다.

### 3.2 영속성과 백업

- EBS 데이터 볼륨의 마운트 경로와 컨테이너 파일 경로를 일치시킨다. Docker의 writable layer에 DB 파일을 두지 않는다. Docker volumes는 컨테이너 생명주기에서 분리된 저장 방식이다 [5].
- EC2 종료(terminate) 및 컨테이너 삭제 시 데이터 보존 정책을 명시한다. root 볼륨과 데이터 볼륨의 DeleteOnTermination을 검토하고 볼륨 암호화/소유 권한을 적용한다. `docker compose down -v`를 운영 DB에 실행하는 것은 승인 없는 파괴 작업으로 금지한다.
- SQLite 활성 DB에 WAL 파일이 존재할 수 있다. 단독 .db 파일 복사 대신 SQLite online backup API 또는 쓰기 중단 후 일관된 파일 세트를 복사한다 [6]. 복구 가능한 백업을 만든 후 EBS snapshot 등 별도 저장소에 보존한다.
- EBS 데이터의 snapshot은 자동 생성되는 것으로 가정하지 않는다 [7]. DB 일관성이 요구될 때 쓰기를 멈추거나 일관된 DB 백업 파일을 확보한 뒤 snapshot을 수행한다 [8].
- 백업은 소유권이 제한된 저장소에 암호화하여 저장하고, DB의 비밀번호 해시·사용자 질문/응답을 포함할 수 있음을 고려한다.
- 제안 복구 목표: RPO 24시간(일 단위 백업 + 배포/마이그레이션 직전 백업), RTO 60분(새 EC2/볼륨 복원과 서비스 검증 포함). 실제 달성 여부는 리허설 후 판정한다.
- 평가용 DB 확인: 인증 테스트 사용자 /api/me/chats와 합성 데이터 기반의 read-only 조회. 운영 DB 다운로드·공유는 권한 승인 필요.

### 3.3 선택 확장 — PostgreSQL/RDS

![PostgreSQL RDS 선택 이전 인프라 설계](assets/aws-postgres-optional-light.png)

그림 2. 별도 팀 승인을 전제로 한 DB 서버 분리안. 초기의 공개 앱 EC2는 유지하고 DB만 private DB subnet group으로 이동한다. 보라색 화살표는 애플리케이션에서 DB로의 TCP 5432 통신을 의미한다. SG-App→SG-DB 연결만 허용하도록 제한하며 DB에는 Public access를 사용하지 않는다. RDS로 이전하는 경우에도 배포 Profile별 데이터 격리 원칙을 동일하게 적용한다. RDS Single-AZ에서도 일반 AWS Region의 DB subnet group은 서로 다른 AZ에 걸친 Subnet을 필요로 한다 [9]. 두 번째 AZ 예약이 자동 Multi-AZ 인스턴스 생성을 의미하지 않는다.

| 요소 | DB 분리안 변경 |
|---|---|
| DB Host | Amazon RDS for PostgreSQL, Private DB subnet group |
| SG-DB | Inbound 5432 Source=SG-App; 공개 접속 금지 |
| EC2/EBS | 애플리케이션·운영 로그 보존; Chat DB는 RDS로 이행 |
| Routing | App-DB는 VPC local route; DB 직접 Internet route 없음 |
| 운영 | 연결 풀, 마이그레이션, 인증·TLS 인증서, 자동 백업 보존, 재해 복구 설정 |
| 데이터 이전 | 스키마 dialect 검증, 기록 수·ID·소유권·인덱스·제약 확인, 백업/rollback |

기존 v0.2 확장 기능 도입은 RDS 이전 승인과 독립적이다. SQLite 기반 Extension 기능도 가능하다. 다음과 같은 별도 요구가 실제로 발생하면 RDS 이전을 검토한다.

- 복수 백엔드 인스턴스·worker에서 공유 DB 및 동시성 필요.
- SQLite writer contention·busy timeout이 허용 수준을 지속 초과.
- 관리형 백업·복구 또는 고가용성 운영 요구.

## 4. 운영 보안 및 환경

### 4.1 IAM·접근

| 대상 | 운영 원칙 |
|---|---|
| AWS 계정 | root는 일상 사용 금지, MFA 적용. 개인별 계정/역할 사용 및 접근권한 최소화 |
| EC2 운영 접근 | 필요 작업에 한정된 SSH 키·소스 IP, SSM 사용 시 Instance role 최소권한과 endpoint/egress 조건 검증 |
| CI | PR 검증에는 운영 권한 금지. 릴리스 배포에 별도의 승인된 권한 사용. 가능한 경우 단기 자격(OIDC/role 등) |
| AI API 키 | 서버 전용, 주기적 회전 및 사용량 관찰. 프론트, Github, 이미지, 로그 등에 저장 금지 |
| Profile | `CHATBOT_PROFILE`은 비밀값이 아닌 승인된 배포 ID. 서버 설정·정적 프롬프트 파일을 Web root 및 공개 자원에서 제외; 비밀값은 환경변수 별도 관리 |
| DB | 공개 포트 금지, read-only 평가 계정/합성 데이터, 백업 접근 제한 |
| TLS | 운영 HTTPS, 갱신 및 만료 알림, HTTP에서 Secure 쿠키 사용 불가. 사설 테스트 환경 외에 HTTP 인증 정보 입력 금지 |

환경변수 키 목록·목적·예시값을 README/.env.example에 작성하되 실제 비밀값은 제외한다. `.env`, 인증서 private key, DB 파일, 운영 덤프 및 비밀정보가 포함된 로그를 버전 관리에서 제외한다. 로컬, 테스트, 운영 환경별 비밀 정보를 분리한다.

- 요청 ID, 인증 결과, provider 호출 시간, DB 저장 결과를 구조화 로그로 기록한다. 서버 시작 시 Profile ID·개정 및 검증 결과를 기록하되 설정/프롬프트 전문이나 비밀값은 출력하지 않는다.
- 시스템 설계의 안전한 YAML·엄격한 스키마·파일 경로 격리, 허용 ID 검증을 기동 기준으로 사용한다. CDN 또는 정적 서버를 별도로 도입하더라도 승인된 공개 자원만 배포하며 서버 설정 디렉터리 노출을 금지한다.
- CPU/RAM/디스크, 프로세스/container restart, NGINX 5xx, API 지연, AI 실패율 및 호출량을 관찰한다. 운영 로그/DB에 별도의 보존·접근·삭제 정책을 정한다.
- 외부 사용자와 AI 제공자 사이의 질문·대화 맥락 전송 사실, 비밀정보 입력 제한 및 서비스 데이터 보존 정책을 사용자에게 안내한다.

### 4.2 HTTPS/DNS 배포 순서

1. 외부 공개 도메인 및 DNS 수정 권한 확인. Public IPv4 안정화 방식을 선택.
2. DNS A 레코드가 EC2 주소로 해석되는지 확인. IPv6를 운영하지 않으면 AAAA 레코드는 만들지 않는다.
3. 선택한 인증서 발급 방법(예: Let's Encrypt HTTP-01 또는 DNS-01)을 검증. TLS private key를 서비스 및 Git 외부에서 보호.
4. NGINX 443 listener, 인증서 갱신, 필요 시 80 redirect 및 challenge path 설정.
5. 쿠키 Secure, SameSite/Lax, 정확한 Origin allowlist 및 proxy 관련 설정 확인. 헤더 위조 방지를 위해 신뢰된 proxy만 고려.
6. 평가 시점에 다른 네트워크에서 URL, 로그인/질문/이력을 확인. 인증서 유효기간과 서비스 접근 증빙을 저장.

## 5. 배포 및 복구 흐름

```mermaid
flowchart TD
    I["Issue / PR"] --> CI["CI: lint, tests, contract, security, profiles"]
    CI --> R{"인간 리뷰·승인?"}
    R -->|"No"| I
    R -->|"Yes, human merge"| B["통합 릴리스: API/Package/commit 고정 + Profile·공개 자원 + 이미지 SHA/digest"]
    B --> ST["Staging: 계약·Profile 일치·기동 검증 및 smoke"]
    ST --> G{"인간 릴리스 승인?"}
    G -->|"No"| I
    G -->|"Yes"| BK["운영 일관 백업 및 데이터 격리·마이그레이션 검토"]
    BK --> UP["운영 배포: 서버·공개 자원 일치 검증"]
    UP --> T{"HTTPS·health·기능 검증"}
    T -->|"Pass"| M["관측 / 릴리스 기록"]
    T -->|"Fail"| RB["이전 승인 릴리스 묶음, 필요 시 DB 복구"]
```

CI/CD 상세 설계는 테스트·품질 문서를 따른다. 여기서는 운영 경계만 정의한다. 현 단계는 배포 작업이 아니며 에이전트가 자동으로 병합·프로덕션 자원 변경을 실행하지 않는다.

| 단계 | 사전 확인/증빙 |
|---|---|
| 이미지 배포 전 | 계약·테스트 통과, Backend API 버전/commit, Frontend commit/빌드 식별자, Core·UI Package 버전 고정 또는 초기 통합 commit, 전체 허용 Profile 구성/파일 검증, image digest, Profile ID·개정·설정 해시, 공개 자원 식별자, 변경 기록, 운영 승인자 |
| Backup/migrate | DB 백업, 복원 가능성, 구/신규 스키마 호환 여부, 선택 Profile의 배포 DB 일치·격리 확인 |
| 배포 후 smoke | 서버 구성 검증 후 기동, /api/health 상태, 외부 HTTPS 및 Auth→Chat→History, 동일 request ID 로그, 서버·UI Profile 일치, 프롬프트 비노출, 주제 역할 답변 표본 검토 |
| 실패 시 | 유입 요청 중단 또는 안전 점검, 이전 승인 Backend 이미지·Frontend Web 빌드·서버 Profile·공개 UI 자원을 일관된 릴리스 묶음으로 복구·재시작 후 smoke(이전 이미지/빌드가 포함한 Core·UI 릴리스도 함께 복원), DB 복원 필요성 별도 판단, 장애 Issue와 롤백 결과 |

서로 다른 Repository의 최신 상태를 개별적으로 당겨 배포하지 않는다. 통합 릴리스 조합의 API/인증 호환성과 Profile 공개 자원의 일치 여부, DB 스키마/migration 식별자를 사전 검증한다. 계약 버전 불일치 또는 Package 의존성 변경으로 검증이 실패한 경우 운영 승격을 금지한다. 상세 릴리스 식별 기준과 분리 조건은 [시스템 설계 §6.1](03-system-design.md#61-repository-분리-및-통합-릴리스)을 따른다. Profile 전환·개정의 기동 실패 또는 화면과 서버 간 불일치는 배포 실패로 간주한다. 운영에서 프롬프트 원본을 직접 편집하거나 임의 Profile로 대체하지 않는다. 동일 주제의 정적 프롬프트 개정은 DB 복원을 요구하지 않으며 기존 대화 기록을 유지한다. 다른 Profile의 DB 재사용을 허용하는 변경이나 스키마 변경 시에는 승인된 데이터 이전·복구 계획이 필요하다. DB 변경이 이미지와 호환되지 않으면 이미지 롤백만으로 장애를 해결할 수 없다. 데이터 롤백 시 배포 이후 새 기록 손실 가능성을 확인해 사람의 승인을 받는다. /api/health 자체는 DB/AI 정상 보장이 아니므로 평가용 제한된 실제 AI 호출을 별도 smoke 시험에 포함한다.

## 6. 가용성·비용·확장 판단

| 위험/요구 | 초기 판단 | 개선 조건 |
|---|---|---|
| 단일 EC2 장애 | 단일 인스턴스로 운영, HA 보장 없음 | 기능 SLA 합의 후 복수 AZ app+LB와 공유 DB 검토 |
| DB 파일 손실 | 암호화 EBS, 일관 백업, 복구 리허설 | RDS 자동 백업·복구로 전환 가능성 |
| AI API 장애 | 안정적인 timeout·오류 응답, 운영 관찰 | 모델/제공자 교체 또는 비용 정책 별도 검토 |
| 과도한 동시성 | 단일 backend worker, bounded context | DB/CPU/latency 근거로 worker·인스턴스 증설 |
| 인터넷 노출 | TLS, SG-App, private container port | ALB/WAF 등 필요 시 별도 설계 |
| 비용 | EC2/EBS/IPv4/AI 비용 모니터링 | 예산 초과 시 범위·사양·운영 시간 조정 |

ALB는 보안과 고가용성 요구에 따른 후보일 뿐 초기 그림의 필수 구성 요소가 아니다. ALB로 운영 진입점을 바꿀 경우 일반적인 인터넷-facing 배치는 다른 AZ의 Public Subnet을 사용하며 앱 SG는 ALB SG에서만 수신, 앱을 private subnet에 배치하면 AI API egress 경로를 별도로 구성해야 한다. 이 경우 도메인/TLS 관리 방식 및 RDS/공유 상태 설계를 함께 검토한다.

비용 숫자와 Free Tier 대상 여부는 계정 생성 조건·리전·실제 인스턴스·서비스·운영 시간에 따라 달라지므로 현 문서에서 무료를 보장하지 않는다.

| 비용 항목 | 산정 입력 | 관리 |
|---|---|---|
| EC2 | 시간, 유형, OS | 평가 시간 및 스케줄·예산 |
| EBS/스냅샷 | GB-month, 요청, 보존 | 미사용 볼륨·오래된 snapshot 식별 |
| Public IPv4/EIP | 할당 시간 | 불필요 IP 해제 |
| AI provider | 입력/출력 토큰, 호출 수 | 모델별 사용량·요청 제한·비용 알람 |
| 외부 전송/로그 | 전송 GB, 로그 저장·보존 | 불필요 전문 로그 금지, rotation |
| 향후 ALB/RDS/NAT | 실행 시간·처리량·저장 | 추가 예산 승인 전 생성 금지 |

서비스 월간 예산 상한 및 AI 호출량 상한을 D와 계정 소유자가 설정하고 알림을 구성한다. AWS Budget 알림은 비용 제어의 보조 수단이지 즉시 강제 종료 기능으로 가정하지 않는다. 배포가 필요 없는 시점의 자원 정리는 평가·팀 운영이 끝난 뒤 승인받아 진행한다.

## 7. 장애 진단 및 운영

### 7.1 장애별 진단 경로

| 증상 | 확인 순서 | 기록할 증거 |
|---|---|---|
| DNS 해석 실패 | DNS 레코드, 전파/TTL, Public IPv4 | DNS 결과, 변경 이력 |
| 외부 연결 timeout | IP, IGW, Route Table, SG/NACL, OS 방화벽, NGINX listen | Network 설정, 포트 연결 결과 |
| 502/504 | NGINX upstream, container 상태, backend 로그, AI timeout | 요청 ID, status, latency, 각 계층 로그 |
| Profile 구성으로 인한 기동 실패 / UI 불일치 | 선택 ID·개정·파일 읽기 권한·CI 구성 검증 결과·공개 자원 릴리스 일치 확인 | 비밀값과 프롬프트를 제외한 시작 오류, 릴리스 식별자, 검증 결과 |
| HTTP에서 로그인 실패 | HTTPS 여부, Origin, Secure 쿠키, 세션 해시/만료 | 비밀값 제외된 헤더 진단, 요청 ID |
| DB_ERROR | 영속 mount, 권한, disk free, FK/lock, DB 로그 | 데이터 파일 경로, 오류 코드, 용량 |
| AI_RATE_LIMIT / timeout | provider quota·상태·설정 모델, DNS/egress·timeout | AI start/result 및 지연·오류 |
| CPU/RAM/디스크 급증 | 프로세스 및 컨테이너 자원·OOM, 요청 유입량, 로그 크기 | top/ps/docker stats/df 등 지표, 시각 범위 |

B4-1/B4-2 학습의 핵심은 지표·로그를 통해 원인을 근거 기반으로 좁히고 재발 방지하는 것이다. 무조건 재시작부터 하지 않고 민감정보를 제거한 최소 증거와 재현 방법을 Issue에 기록한다.

### 7.2 관측 항목과 경보 초기 제안

| 지표 | 제안 기준 | 조치 |
|---|---|---|
| EC2 CPU | 10분 연속 80% 초과 | 병목·동시성·프로세스 확인 |
| RAM | 80% 초과 또는 OOM 발생 | container/프로세스 확인, 메모리 제한 검토 |
| Disk | 80% 사용 이상 | 로그 rotation·백업·용량 확인 |
| API 5xx | 10분 동안 5% 이상(충분한 표본 전제) | request_id 기반 장애 분류 |
| AI latency/timeout | p95와 timeout 비율 추적 (실제 초기 측정으로 임계 확정) | 모델/API 상태·네트워크·예산 검토 |
| TLS 인증서 | 만료 14일 전 (제안) | 갱신 상태·DNS challenge 확인 |
| 비용/AI token | 승인한 예산 기준 알림 | 사용량 조치 여부 사람 판단 |

위 수치는 초기 운영 가설이며 트래픽 규모와 예산으로 보정한다. 최소 EC2 시스템 지표와 docker/app 로그로 시작하되 CloudWatch 도입 시 메트릭·로그 수집 권한과 비용·보존을 별도 승인한다. 애플리케이션 비밀 및 원본 질문·답변을 운영 메트릭·로그로 전송하지 않는다.

### 7.3 평가 종료 및 정리

1. 평가 완료와 서비스 종료에 대한 팀 승인, 데이터 보존/삭제 방침 및 백업 검증.
2. 공개 접근 중단, AI 키와 배포 권한 회수/회전.
3. 유료 앱·DB 리소스 중지/종료 및 데이터 볼륨/스냅샷 보존 또는 삭제 여부 확인. 종료·정지 차이와 비용 지속 항목 검토.
4. EIP/공개 IP, 도메인/DNS, ALB/RDS/NAT가 있었다면 정리.
5. EC2 및 DB와 연결된 네트워크 인터페이스·SG를 제거한 뒤 Subnet, Route Table, IGW detach/delete, VPC 정리. 공동 사용 자원은 소유자 확인 전 삭제 금지.
6. 모든 사용 리전의 리소스 및 Billing 화면을 확인하고 최종 cleanup 기록을 남긴다(B3-1 참고). 서비스 접근성과 평가 증빙을 먼저 확보한다.

## 8. 배포 검토 및 승인

| 체크 | 승인/책임 |
|---|---|
| Region·계정·예산·릴리스 URL·DNS | D(총괄/운영), 계정 소유자 |
| VPC/CIDR/SG/IGW 및 AI egress | B(아키텍처), D(운영) 공동 리뷰 |
| Docker 이미지와 내부 포트·볼륨·Secret 설정 | C/D/B 공동 통합 |
| API 버전·Package/commit 고정 및 통합 릴리스 조합, Frontend same-origin HTTP 연동 | A/B/C/D 통합 검증, D 릴리스 승인 증빙 |
| Profile 선택·검증, 서버 구성 비공개 보관 및 프론트 공개 자원 일치, DB 격리 정책 | A/C/D/B 공동 검토; D 릴리스 증빙 |
| TLS, 쿠키, Origin 및 인증 UX | C/A/D |
| DB 백업·복원, 이행 계획 및 데이터 검증 | B/D |
| 외부 네트워크 평가 시나리오·로그 증빙 | 팀 전체 |
| RDS/ALB/NAT 도입 또는 비용 발생 변화 | 별도 인간 승인 |

초기 네트워크와 AWS 서비스 선택 외에 리전, 실제 인스턴스 타입, TLS 제공 방식, 예산, 데이터 보존 등은 아직 승인되지 않았다. 이 문서는 구축 지침이 아니라 구현 및 운영 설계 기준이다. 배포·비용·데이터 변경 작업은 향후 명시적 요청과 팀 승인 후 수행한다.

## References

1. Codyssey, B7-1.pdf §4–6 및 B3-1, B3-2, B4-1, B4-2 미션지(pdf.zip).
2. AWS, 제공된 AWS-Architecture-Icons-Deck_For-Light-BG_07312025.pptx 및 AWS-Architecture-Icons-Deck_For-Dark-BG_07312025.pptx, 2025-07-31. [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/). 각 그림의 AWS 아이콘 출처.
3. AWS, [Enable internet access for a VPC using an internet gateway](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html), 2026-12-23 열람.
4. AWS, [Control traffic to your AWS resources using security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html), 2026-12-23 열람.
5. Docker, [Volumes](https://docs.docker.com/engine/storage/volumes/), 2026-12-23 열람.
6. SQLite, [SQLite Backup API](https://sqlite.org/backup.html), 2026-12-23 열람.
7. AWS, [Amazon EBS snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html), 2026-12-23 열람.
8. AWS, [Create Amazon EBS snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-creating-snapshot.html), 2026-12-23 열람.
9. AWS, [Working with a DB instance in a VPC](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html), 2026-12-23 열람.
10. 제공된 baseline-design-v0.1.1.md 및 extended-design-v0.2.md 인프라 항목.
- [Organization 및 Repository 전략](09-repository-strategy.md).
