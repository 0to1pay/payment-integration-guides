# 호스팅 체크아웃과 서명 웹훅으로 선불 크레딧 판매하기

[English](prepaid-credits.md)

구매자가 정해진 수량의 크레딧을 산 뒤 앱에서 사용하는 흐름입니다. AI 도구나 API가 고객별 크레딧 잔액을 자체 관리하는 상황에 맞습니다. 구매자가 USDC·USDT 지갑을 사용한다면 호스팅 스테이블코인 결제창을 크레딧 팩의 결제 수단으로 검토할 수 있습니다.

## 크레딧 팩과 결제를 주문에 연결하기

1. 구매자, 크레딧 수량, 가격, 예상 자산과 네트워크를 서버 주문에 저장합니다. 같은 주문의 결제창을 만들기 위해 재시도할 때는 같은 멱등성 키를 사용합니다.
2. [호스팅 체크아웃 세션](checkout-sessions.ko.md)을 만들고 결제 ID를 저장한 뒤 구매자를 호스팅 URL로 보냅니다. 돌아온 화면에는 서버가 확인한 주문 상태를 표시합니다.
3. 원본 요청으로 웹훅 서명을 검증한 뒤 전달 기록을 저장합니다. 확정된 결제와 서버 주문의 프로젝트, 환경, 구매자 연결, 금액, 자산을 대조합니다. 결과가 확정되지 않은 결제는 대기 또는 검토로 보냅니다.
4. 주문 ID를 기준으로 크레딧 지급 기록 한 건을 추가합니다. 별도로 잔액을 캐시한다면, 새 지급 행이 추가된 경우에만 같은 데이터베이스 트랜잭션에서 잔액을 갱신합니다.

## 로컬에서 재전송 확인하기

이 SQLite 예제는 **가상 결제가 이미 검증됐다고 가정**합니다. 같은 데이터베이스에 `INSERT`를 두 번 실행하고 원장을 조회하면 **10크레딧 지급 1건**이 반환됩니다. 실제 서비스에서는 재처리 요청의 구매 계정이나 지급 수량이 저장된 기록과 다르면 검토할 수 있게 처리하세요.

```sql
CREATE TABLE credit_grants (
    order_id TEXT PRIMARY KEY NOT NULL,
    account_id TEXT NOT NULL,
    credits INTEGER NOT NULL CHECK (credits > 0)
);

INSERT INTO credit_grants (order_id, account_id, credits)
VALUES ('order-fixture-101', 'buyer-fixture-01', 10)
ON CONFLICT (order_id) DO NOTHING;

SELECT COUNT(*) AS grants, COALESCE(SUM(credits), 0) AS credits_granted
FROM credit_grants
WHERE account_id = 'buyer-fixture-01';
```

검증된 결제, 동일 전달의 재전송, 같은 주문에 대한 별도 이벤트, 금액이 다른 결제를 각각 시험합니다. 조건에 맞는 결제에서만 크레딧이 늘어야 합니다. 환불과 조정은 앱 정책에 따라 별도 식별 키를 갖는 원장 항목으로 기록합니다.

0to1pay Sandbox에서는 지갑 결제창과 결제 이벤트를 체험할 수 있습니다. 크레딧 원장과 지급 로직은 가맹점 앱에서 관리합니다.

[0to1pay Sandbox 시작하기](https://0to1pay.com/docs/quickstart?lang=ko) · [서명 웹훅과 상품 지급](payment-fulfillment.ko.md) · [주문과 결제 대사](payment-reconciliation.ko.md)

[결제 대사와 크레딧 지급을 Python 예제로 재현하기](replay-checkout-fixture.ko.md)
