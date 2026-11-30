# 🏪 StoreCRM

> 사장님이 여러 매장의 고객, 방문 기록, 매출을 한곳에서 관리하는 웹 서비스

고객이 결제하면 사장님은 방문을 등록하고, 쿠폰과 포인트를 적용합니다. 쌓인 거래 이력은 매장별 매출과 고객 등급 분석에 쓰입니다. **StoreCRM**은 이 과정을 연결한 5인 팀 파이널 프로젝트입니다.

## 🚀 배포 서비스 바로가기

### [🌐 www.crm.n-e.kr](https://www.crm.n-e.kr/)

[원본 팀 저장소](https://github.com/sm-k-dev/team1crm) · [이재준의 기여](#ljj-contribution)

---

## 📌 프로젝트 정보

| 항목 | 내용 |
| --- | --- |
| 프로젝트 | StoreCRM · 다중 매장 고객 관리 시스템 |
| 팀 규모 | 5명 |
| 주요 사용자 | 여러 매장을 운영하는 사장님(OWNER), 계정과 매장을 관리하는 플랫폼 관리자(ADMIN) |
| 주요 기술 | Java 25 · Spring Boot 4 · Spring Data JPA · MySQL 8 · Thymeleaf |
| 내 담당 | 방문 등록, 포인트 적립·사용, 쿠폰 발급·사용, 고객 상세 화면 연동 |

## 👥 팀 구성 및 담당 영역

| 담당 | 이름 | 주요 영역 |
| --- | --- | --- |
| 팀장·B | 김순민 | 고객·ADMIN, 공통 UI·홈, 기능 통합 및 문서 |
| 부팀장 | 배수환 | 인프라·보안·배포 |
| A | 황현우 | 인증·회원·OWNER 매장 |
| C | 이재준 | 방문·포인트·쿠폰 |
| D | 한상희 | 분석·RFM·AI |

---

<a id="ljj-contribution"></a>

## 👨‍💻 My Contribution

**이재준 | 방문·포인트·쿠폰**

제가 맡은 부분은 고객 상세 화면에서 시작한 한 건의 거래가 방문 기록, 쿠폰 상태, 포인트 잔액에 일관되게 반영되도록 하는 일이었습니다.

### 🧾 방문 등록과 포인트 정산

**10,000원 주문에 2,000원 쿠폰과 1,000P를 사용하면 얼마를 적립할까?** 매장 적립률이 5%라면 고객이 실제로 결제한 7,000원을 기준으로 **350P**를 적립합니다.

1. 로그인한 사장님이 소유한 매장인지, 해당 매장의 고객인지 확인합니다.
2. 쿠폰 할인을 적용하고, 사용할 포인트가 보유 잔액과 할인 후 금액을 넘지 않는지 검사합니다.
3. 실제 결제액으로 방문을 저장하고 포인트 사용·적립 내역을 기록합니다.

세 단계는 한 트랜잭션에서 처리합니다. 쿠폰을 적용한 뒤 포인트 부족으로 등록이 실패하면, 고객은 다음 결제에서 그 쿠폰을 다시 사용할 수 있습니다. [VisitService](src/main/java/com/team1/crm/loyalty/visit/VisitService.java) · [구현 커밋](https://github.com/sm-k-dev/team1crm/commit/509fc17f77ff31d3b251f401b7c026eacc3224ea)

### 🎟️ 쿠폰 발급과 한 번만 사용하기

사장님은 고객에게 쿠폰을 발급하고 보유 목록에서 사용 여부와 만료일을 확인합니다. 같은 쿠폰의 사용 요청이 겹치면 두 요청 모두 미사용 상태를 읽을 수 있습니다. 이를 막기 위해 고객 소유·미사용·유효기간 조건을 **하나의 UPDATE**에 넣었습니다. 서비스는 변경된 행이 1개일 때만 사용 성공으로 처리합니다. [CouponService](src/main/java/com/team1/crm/loyalty/coupon/CouponService.java) · [조건부 UPDATE](src/main/java/com/team1/crm/loyalty/coupon/CouponRepository.java)

### 👤 고객 상세 화면과 거래 이력

최근 방문, 누적 방문 횟수, 포인트 잔액·내역, 보유 쿠폰을 고객 상세 화면에 연결했습니다. 잘못된 입력이나 잔액 부족으로 요청이 실패하면 같은 고객 화면에서 사유를 확인할 수 있습니다. [상세 조회 서비스](src/main/java/com/team1/crm/loyalty/LoyaltyDetailService.java) · [화면 테스트](src/test/java/com/team1/crm/loyalty/LoyaltyViewControllerTest.java)

고객 정보 파기 시에는 이름과 연락처를 지워도 방문 메모나 쿠폰 제목에 개인정보가 남을 수 있습니다. 고객 담당자의 파기 처리와 연동해 메모를 비우고 쿠폰 제목을 고정 문구로 바꿨습니다. 결제액과 방문 일시는 보존하므로 과거 매출과 방문 횟수는 계속 집계할 수 있습니다. [파기 연동 코드](src/main/java/com/team1/crm/loyalty/LoyaltyPrivacyService.java) · [검증 테스트](src/test/java/com/team1/crm/loyalty/LoyaltyPrivacyServiceTest.java)

## 🔧 Trouble Shooting · 동시에 들어온 포인트 사용 요청

| 단계 | 확인한 내용 |
| --- | --- |
| 문제 | 같은 고객의 요청 두 건이 같은 잔액을 읽으면 각각의 검사를 통과해 포인트가 중복 차감될 수 있었습니다. |
| 재현 | 로컬 MySQL에서 잠금을 제거하고 사용 요청 10건을 동시에 보냈습니다. 10건이 모두 승인돼 잔액이 −60,533P까지 내려갔습니다. |
| 변경 | 매장과 고객 순서로 쓰기 잠금을 획득한 뒤 잔액을 조회하고 차감했습니다. 폐업 처리와 신규 거래도 같은 매장 잠금을 사용합니다. |
| 결과 | 같은 실험에서 1건만 승인됐습니다. 매장 단위로 잠그기 때문에 같은 매장의 서로 다른 고객도 앞선 거래가 끝날 때까지 기다릴 수 있습니다. |

[포인트 처리 코드](src/main/java/com/team1/crm/loyalty/point/PointService.java) · [매장 잠금 적용 커밋](https://github.com/sm-k-dev/team1crm/commit/db637b51db2685b8ff8f68782e31272f3696d492)

**테스트 기록**　2026년 11월 30일 팀 통합본에서 방문·포인트·쿠폰 패키지 테스트 60건이 모두 통과했습니다. [테스트 코드](src/test/java/com/team1/crm/loyalty)

---

## ✨ 전체 주요 기능

| 영역 | 현재 구현 내용 |
| --- | --- |
| 인증 | 회원가입, 일반 로그인·로그아웃, JWT 로그인 API, Google OAuth2 로그인 연결 |
| 사장님·매장 | 소유 매장 조회·선택·등록·수정, 본인 이름 수정, 이름 중복 검사 |
| 고객 | 매장별 등록·상세·수정·삭제, 이름·전화번호 뒤 4자리 검색, 페이지 조회, 전화번호 마스킹 |
| 방문·혜택 | 방문 등록, 실결제액 기준 적립, 포인트 사용·내역 조회, 쿠폰 발급·사용 |
| 홈 | 선택 매장의 현재 고객 수·오늘 방문·이번 달 매출 요약과 업무 화면 이동 |
| ADMIN | 사장님 계정 등록·이름 수정, 매장 등록·수정·소유자 변경, 계정·매장 연결 및 월별 신규 등록 집계 |
| 분석·AI | 기간별 매출·방문 지표, RFM 고객 등급, OpenRouter AI 마케팅 문구 생성 및 사용 횟수 제한 |
| 개인정보 | 고객 소프트 삭제, 삭제 3개월 후 주요 정보 제거 배치, 매장 폐업 시 즉시 주요 정보 제거·과거 집계 보존 |

## 🛠️ Tech Stack

| 구분 | 기술 |
| --- | --- |
| 언어·빌드 | Java 25, Gradle Wrapper |
| 서버 | Spring Boot 4.0.0, Spring MVC |
| 데이터 | Spring Data JPA, MySQL 8, Bean Validation |
| 화면 | Thymeleaf, Bootstrap, HTML·CSS·JavaScript |
| 인증·인가 | Spring Security, OAuth2 Client, JJWT |
| AI | Spring AI 의존성, OpenRouter API 연동 |
| 테스트 | JUnit 5, Mockito, Spring Boot Test, H2 |
| 배포 관련 | GitHub Actions 설정, AWS EC2·S3 관련 설정 및 스크립트 |

## 🚀 실행 및 프로젝트 문서

JDK 25와 MySQL 8을 준비하고 DB 접속 정보와 인증 환경변수를 설정합니다. Windows PowerShell에서 아래 명령으로 테스트와 애플리케이션을 실행할 수 있습니다. [환경 설정 안내](docs/ENVIRONMENT_SETUP.md)

```powershell
.\gradlew.bat test
.\gradlew.bat bootRun
```

[API 명세](docs/architecture/05_SaaS_API.md) · [데이터 모델](docs/architecture/04_SaaS_ERD.md) · [팀 README의 배포·운영·검증 안내](https://github.com/sm-k-dev/team1crm/blob/9928cc36d22546c7735d806ac3149bd93d804d5d/README.md)
