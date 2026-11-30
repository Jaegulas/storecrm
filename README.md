# StoreCRM · 이재준 백엔드 포트폴리오

매장에서 고객이 쿠폰과 포인트를 함께 쓰면, 사장님은 방문 한 건만 등록합니다. 제가 맡은 일은 그 한 번의 등록으로 **실제 결제 금액, 포인트 잔액, 쿠폰 사용 상태가 서로 맞도록** 만드는 것이었습니다.

StoreCRM은 한 사장님이 여러 매장의 고객과 매출을 관리하는 5인 팀 프로젝트입니다. 팀은 인증·매장 관리, 고객 관리, 방문·혜택 처리, RFM 분석과 AI 마케팅, 배포를 구현했습니다. 저는 **방문·포인트·쿠폰(C파트)**의 서비스, API, 고객 상세 화면 연동과 테스트를 담당했습니다. [팀 프로젝트](https://github.com/sm-k-dev/team1crm) · [팀 README와 실행 안내](https://github.com/sm-k-dev/team1crm/blob/9928cc36d22546c7735d806ac3149bd93d804d5d/README.md)

**개발 환경**　Java 25 · Spring Boot 4.0.0 · Spring Data JPA · MySQL 8 · Thymeleaf  
**검증 도구**　JUnit 5 · Spring Boot Test · MockMvc · H2 · 로컬 MySQL

## 방문 한 건이 저장되는 과정

10,000원 주문에서 2,000원 쿠폰과 1,000P를 사용하면 실제 결제액은 **7,000원**입니다. 매장 적립률이 5%라면 이번 방문의 적립액은 **350P**입니다. 방문 기록에 실제 결제액을 저장하므로 고객 상세 화면과 매출 집계가 같은 금액을 사용합니다.

1. 로그인 회원의 매장 소유권과 고객 소속을 확인합니다. 신규 거래 시 매장 행을 잠그고 영업 상태를 확인합니다.
2. 쿠폰을 적용한 뒤 포인트 사용량이 **보유 잔액**과 **할인 후 결제 금액**을 각각 넘지 않는지 검사합니다.
3. 방문과 포인트 사용·적립 내역을 같은 트랜잭션에서 저장합니다. 쿠폰을 사용 처리한 뒤 잔액 부족이 발견되면 쿠폰 변경도 롤백됩니다.
4. 적립은 실제 결제액 기준으로 반올림합니다. 2,950원에 1%를 적용하면 30P입니다. 곱셈 전에 `long`으로 변환해 큰 금액에서도 중간 계산이 넘치지 않게 했습니다.

[방문 등록 서비스](src/main/java/com/team1/crm/loyalty/visit/VisitService.java) · [내 구현 커밋](https://github.com/sm-k-dev/team1crm/commit/509fc17f77ff31d3b251f401b7c026eacc3224ea)

## 같은 포인트나 쿠폰을 동시에 쓰면 어떻게 되는가

포인트 잔액은 고객별 적립 합계에서 사용 합계를 빼서 구합니다. 사용 요청 두 건이 같은 잔액을 읽으면 둘 다 잔액 검사를 통과할 수 있습니다. 포인트 사용 시 고객 행에 쓰기 잠금을 건 뒤 잔액을 계산하도록 했습니다. 폐업과 거래가 겹치는 경우까지 고려해 잠금 순서는 **매장 → 고객**으로 맞췄습니다. 이 설계에서는 같은 매장의 서로 다른 고객도 매장 잠금을 기다릴 수 있습니다. [포인트 서비스](src/main/java/com/team1/crm/loyalty/point/PointService.java) · [폐업 매장 거래 차단 커밋](https://github.com/sm-k-dev/team1crm/commit/db637b51db2685b8ff8f68782e31272f3696d492)

쿠폰은 DB에서 **해당 고객 소유·미사용·유효기간 내** 조건을 만족하는 행의 사용 시각을 한 문장으로 갱신합니다. 서비스는 갱신한 행이 1개일 때만 할인을 적용합니다. [조건부 UPDATE](src/main/java/com/team1/crm/loyalty/coupon/CouponRepository.java) · [쿠폰 서비스](src/main/java/com/team1/crm/loyalty/coupon/CouponService.java)

**로컬 MySQL 대조 실험**　11월 23일 구현 기록에서 포인트 사용 요청 10건을 동시에 보냈을 때, 잠금을 제거한 조건은 10건 모두 성공해 잔액이 **−60,533P**까지 내려갔습니다. 같은 실험에서 매장·고객 잠금을 적용하자 **1건만 성공**했습니다. 동일 쿠폰의 동시 사용도 1건만 성공했습니다. 이 수치는 당시 실험 결과입니다.

## 개인정보를 정리해도 매출 집계가 유지되는 이유

고객 이름과 전화번호를 제거해도 방문 메모나 쿠폰 제목에 직원이 직접 입력한 개인정보가 남을 수 있습니다. 고객 담당자의 파기 처리와 연동해 같은 트랜잭션에서 방문 메모를 비우고 쿠폰 제목을 고정 문구로 바꾸도록 했습니다. 이미 정리한 행은 다음 실행에서 제외합니다. 결제 금액·방문 일시·할인액·포인트 이력은 보존해 과거 매출과 방문 횟수를 집계할 수 있습니다. [파기 연동 구현](src/main/java/com/team1/crm/loyalty/LoyaltyPrivacyService.java) · [검증 테스트](src/test/java/com/team1/crm/loyalty/LoyaltyPrivacyServiceTest.java) · [내 구현 커밋](https://github.com/sm-k-dev/team1crm/commit/75e6aaeed4f9478c3d5cfc020ed52380d5c8efe6)

## 화면 연결과 팀 통합

고객 상세 화면에서 최근 방문, 전체 방문 횟수, 포인트 잔액·내역, 보유 쿠폰을 조회합니다. 폼 입력이 잘못됐거나 잔액이 부족하면 사장님이 같은 고객 화면에서 사유를 확인할 수 있습니다. 화면 컨트롤러와 템플릿 렌더링도 테스트했습니다. [상세 조회 서비스](src/main/java/com/team1/crm/loyalty/LoyaltyDetailService.java) · [화면 테스트](src/test/java/com/team1/crm/loyalty/LoyaltyViewControllerTest.java)

팀 통합 단계에서는 팀원이 방문 요청 재전송 처리를 추가했습니다. 최종 버전은 같은 고객의 동일 요청 키와 동일 내용이면 기존 결과를 돌려주고, 같은 키로 내용을 바꾸면 HTTP 409를 반환합니다. [팀 통합 커밋](https://github.com/sm-k-dev/team1crm/commit/d08f1caa864c76d9cc9fe8f35e53f48a79b38ced) · [재전송 통합 테스트](src/test/java/com/team1/crm/loyalty/VisitReplayIntegrationTest.java)

## 빌드와 테스트

2026년 11월 30일, 팀 `main`의 `9928cc3`에서 JDK 25로 Gradle 전체 빌드에 성공했습니다. **전체 408건 중 399건 통과, 9건 건너뜀, 실패 0건**입니다. 방문·포인트·쿠폰 패키지의 **60건은 모두 통과**했습니다. 건너뛴 9건은 전용 MySQL 검증 환경을 명시적으로 활성화해야 실행되는 테스트입니다. [C파트 테스트](src/test/java/com/team1/crm/loyalty) · [MySQL 검증 조건](src/test/java/com/team1/crm/verification/ProdMysqlVerificationTest.java)

Windows PowerShell에서 전체 빌드와 담당 패키지 테스트를 각각 실행할 수 있습니다.

```powershell
.\gradlew.bat clean build
.\gradlew.bat test --tests "com.team1.crm.loyalty.*"
```

서비스를 로컬에서 실행하려면 JDK 25와 MySQL 8을 준비하고 DB 접속 정보와 인증 환경변수를 설정한 뒤 `.\gradlew.bat bootRun`을 실행합니다. [환경설정 안내](docs/ENVIRONMENT_SETUP.md)

