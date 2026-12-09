# 주문마다 호스팅 체크아웃을 만들고 결제 상태 확인하기

[English](checkout-sessions.md)

앱에서 상품 가격을 정하고 주문별 결제 상태를 추적하거나 구매 권한을 자동 지급한다면, 주문마다 호스팅 체크아웃을 만드세요. 고정 가격 상품을 판매하고 주문을 수동으로 처리하는 경우에는 재사용 결제 링크로 시작할 수 있습니다. 장바구니나 고객 계정이 있는 앱에서는 자체 데이터베이스에 주문을 저장하고 결제 서비스가 발급한 식별자를 연결합니다. 구매자가 호스팅 결제창으로 이동한 동안에도 주문 상태는 가맹점 서버에서 관리합니다.

## 체크아웃 생성부터 결제 확인까지

1. **가맹점 서버에서 주문을 확정합니다.** 사용자가 주문을 진행할 권한이 있는지 확인하고, 상품과 가격을 자체 상품 카탈로그에서 불러옵니다. 서버 설정에서 통화와 결제 네트워크를 선택합니다. 구매 건마다 고유한 주문 참조값을 부여하고, 결제 서비스에 요청하기 전에 체크아웃 요청의 멱등성 키를 저장합니다.
2. **결제 세션을 만듭니다.** 서버 자격증명으로 HTTPS 요청을 보냅니다. 응답의 결제 ID를 주문에 연결해 저장한 다음 구매자를 받은 체크아웃 URL로 보냅니다. 요청 성공 여부가 불분명해 다시 호출할 때는 처음과 같은 요청 본문과 멱등성 키를 사용합니다.
3. **가맹점 서버에서 결제를 확인합니다.** 복귀 URL은 구매자를 앱으로 돌려보냅니다. 주문 상태를 바꾸거나 권한을 지급하기 전에 결제 서비스에서 결제 상태를 조회하거나 서명이 확인된 웹훅을 처리합니다. 결제 결과를 확인하는 동안에는 주문을 대기 상태로 유지하고, 검토가 필요한 경우에는 해당 상태를 표시합니다.

## 0to1pay Sandbox 예제

Base Sepolia 수취 주소를 검증한 가맹점 테스트 프로젝트와 `payments:write`, `payments:read` 권한이 있는 테스트 서버 키를 준비합니다. 구매자는 지갑과 테스트 토큰을 사용합니다. 아래의 `10000`은 이 네트워크의 테스트 USDC 0.01개를 최소 단위로 나타낸 값입니다. `sample-order-101`은 가맹점 서버에 저장한 실제 주문 참조값으로 바꿉니다.

```sh
curl --fail-with-body https://api.0to1pay.com/v1/checkout-sessions \
  -H "Authorization: Bearer ${ZERO_TO_ONE_PAY_API_KEY}" \
  -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: checkout:sample-order-101' \
  --data '{"order_ref":"sample-order-101","title":"Sample field guide","network_id":"eip155:84532","amount_atomic":"10000"}'
```

응답의 `payment_id`를 저장하고 구매자를 `checkout_url`로 보냅니다. 구매자가 돌아오면 가맹점 서버에서 저장된 결제 ID로 상태를 조회합니다.

```sh
curl --fail-with-body "https://api.0to1pay.com/v1/payments/${PAYMENT_ID}" \
  -H "Authorization: Bearer ${ZERO_TO_ONE_PAY_API_KEY}"
```

응답의 `funding_status`와 `decision.status`를 확인합니다. Sandbox에서 정확한 금액을 결제한 경우에는 저장된 주문, 예상 체인·토큰을 결제 정보와 영수증에 대조합니다. 입금이 확인되고 지급할 수 있는 상태로 판단된 주문만 가맹점 정책에 따라 처리합니다. 그 외 결과는 필요에 따라 대기 또는 검토로 보냅니다. 생성과 조회 요청은 모두 서버에서 실행하며, Go·Java·.NET·PHP 등 HTTPS 클라이언트를 지원하는 환경에서도 같은 흐름을 구현할 수 있습니다.

[결제 상태와 영수증](https://0to1pay.com/docs/lifecycle?lang=ko) · [0to1pay OpenAPI 명세](https://api.0to1pay.com/openapi.json) · [Python SDK](https://pypi.org/project/0to1pay/) · [가맹점 Sandbox 설정](https://0to1pay.com/merchant?lang=ko) · [결제 확인 후 접근 권한이나 크레딧 지급하기](payment-fulfillment.ko.md)

[Express 예제 (ZIP)](https://0to1pay.com/examples/express.zip) · [FastAPI 예제 (ZIP)](https://0to1pay.com/examples/fastapi.zip)
