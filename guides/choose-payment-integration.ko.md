# 유료 다운로드나 앱 크레딧의 결제 방식 고르기

[English](choose-payment-integration.md)

카드 결제 연동이 어렵다면 구매자가 실제로 사용할 수 있는 결제수단부터 확인하세요. 그런 다음 결제를 원래 주문에 연결하고 다운로드 권한이나 크레딧을 지급하는 방법을 정합니다.

| 구매자 또는 주문 조건 | 검토할 방식 |
| --- | --- |
| 구매자에게 카드나 현지 결제수단이 필요하다 | 구매자가 쓸 결제수단과 사업자 소재지를 지원하는 서비스의 호스팅 결제 링크를 검토합니다. [Stripe Payment Links](https://docs.stripe.com/payment-links)가 한 예입니다. |
| 구매자가 이미 지갑을 쓰고 상품 가격이 고정돼 있다 | 호스팅 스테이블코인 결제 링크를 검토합니다. 구매자가 지정 자산과 네트워크를 사용할 수 있는지 확인하고 구매 버튼에 링크를 붙입니다. [결제 링크 방식](payment-links.ko.md) |
| 백엔드가 가격, 장바구니, 크레딧 팩을 결정한다 | 주문마다 호스팅 체크아웃 세션을 만듭니다. 구매자를 결제 페이지로 보내기 전에 서비스가 발급한 결제 ID를 원래 주문에 연결해 저장합니다. [체크아웃 세션 방식](checkout-sessions.ko.md) |

## 주문 대사를 어디서 처리할지 정하기

가끔 판매하고 매번 입금의 수취인과 네트워크, 자산, 금액을 원래 주문과 대조할 수 있다면 지갑 간 직접 송금도 가능합니다. 호스팅 체크아웃에서는 결제 ID와 서명 웹훅을 사용해 상품 지급을 자동화할 수 있습니다. 이벤트를 검증한 뒤 [영수증을 원래 주문과 대조](payment-reconciliation.ko.md)하고, 상품 지급이나 [크레딧 적립](prepaid-credits.ko.md)을 주문별 고유 키로 기록하세요. 구매자가 브라우저로 돌아오면 서버가 확인한 주문 상태를 보여줍니다.

## 0to1pay가 맞는 조건

구매자가 스테이블코인 지갑을 사용하고 호스팅 결제 페이지, 서버 결제 조회, 서명 웹훅을 시험하려면 0to1pay Sandbox를 평가할 수 있습니다. [Node.js·Express 예제](https://0to1pay.com/examples/express.zip), [Python·FastAPI 예제](https://0to1pay.com/examples/fastapi.zip) 또는 [HTTP API](https://api.0to1pay.com/openapi.json)에서 환경에 맞는 자료를 고르세요. 실결제 도입 전에는 프로젝트에서 이용 가능한 자산과 네트워크를 확인합니다.

Base Sepolia 공개 시험에서는 0.01 테스트 USDC 결제, 동일 이벤트의 웹훅 검증 두 번, 이용권 지급 한 번을 기록했습니다. 이 검증은 호스팅 결제 링크를 대상으로 진행했습니다. [공개 테스트 영수증](https://github.com/0to1pay/nextjs-usdc-access-pass/blob/main/docs/hosted-payment-link-receipt.md) · [0to1pay Sandbox 시작하기](https://0to1pay.com/docs/quickstart?lang=ko)
