# 결제 연동 가이드

[English](README.md)

결제 링크, 호스팅 체크아웃, 서명 웹훅으로 유료 다운로드·이용권·선불 크레딧을 판매하는 단계별 가이드입니다. 정적 사이트, Node.js·Python 백엔드, HTTP API를 호출할 수 있는 서버에서 적용할 수 있습니다.

카드 결제 연동이 어렵다면 [구매자에게 맞는 결제 방식부터 고릅니다](guides/choose-payment-integration.ko.md). 구매자가 사용할 결제수단과 서버에서 주문별 상태를 관리할지부터 확인하세요.

**스테이블코인 결제를 검토 중이라면** 구매자가 이미 지갑을 쓰는지 확인하세요. 고정 가격 상품에는 USDC·USDT 결제 링크를, 구매 건마다 별도 주문을 관리할 때는 호스팅 체크아웃 API를 검토할 수 있습니다. 상품을 지급하기 전에 서버에서 결제 상태를 확인합니다.

| 하고 싶은 일 | 가이드 |
| --- | --- |
| 정적 웹사이트·상점·앱에 구매 버튼 달기 | [웹사이트에 결제 링크 추가하기](guides/payment-links.ko.md) |
| 주문마다 결제창을 만들고 상태 확인하기 | [서버에서 주문별 체크아웃 생성하고 조회하기](guides/checkout-sessions.ko.md) |
| 결제를 원래 주문과 대조하고 금액·자산 불일치를 처리하기 | [호스팅 체크아웃 주문과 결제 대사](guides/payment-reconciliation.ko.md) |
| 웹훅이 다시 와도 다운로드 권한 한 번만 지급하기 | [서명 웹훅을 확인하고 디지털 상품 지급하기](guides/payment-fulfillment.ko.md) |
| 선불 크레딧을 팔고 주문당 한 번 적립하기 | [호스팅 체크아웃으로 선불 크레딧 판매하기](guides/prepaid-credits.ko.md) |
| 결제 대사, 웹훅 중복·순서 역전, 지급 결과 확인하기 | [오프라인 Python 결제 재처리 예제](guides/replay-checkout-fixture.ko.md) |

0to1pay 팀이 관리하는 가이드입니다. 일반적인 결제 연동 방식과 **0to1pay Sandbox** 예제를 담았습니다. Sandbox 구매자는 지갑과 테스트 토큰을 사용합니다. 구매자가 카드나 간편결제를 써야 한다면 해당 결제수단을 지원하는 링크부터 검토하세요.

공개 Base Sepolia 예제에서는 **0.01 테스트 USDC 결제, 같은 웹훅 이벤트의 서명 검증 2회, 이용권 지급 1회**를 확인했습니다. 이 기록은 결제 링크 흐름이며, [호스팅 체크아웃 API 가이드](guides/checkout-sessions.ko.md)는 주문별 HTTP 연동을 다룹니다.

[테스트 결제 영수증과 재전송 검증 기록](https://github.com/0to1pay/nextjs-usdc-access-pass/blob/main/docs/hosted-payment-link-receipt.md)

## Python과 Node.js 예제

Python 호스팅 체크아웃은 [PyPI SDK](https://pypi.org/project/0to1pay/), [FastAPI 예제](https://0to1pay.com/examples/fastapi.zip), [Python·SQLite 재처리 실습](guides/replay-checkout-fixture.ko.md)을 참고하세요. Node.js에서는 [Express 예제](https://0to1pay.com/examples/express.zip)를 볼 수 있습니다. 오프라인 실습에는 잘못된 체인·금액, 웹훅 재전송·순서 역전, 조정 보류 사례가 들어 있습니다. HTTP 연동은 [OpenAPI](https://api.0to1pay.com/openapi.json)를 참조하세요.

[공식 시작 가이드](https://0to1pay.com/docs/quickstart?lang=ko) · [API 레퍼런스](https://0to1pay.com/docs/api-reference?lang=ko) · [Base Sepolia 체험](https://0to1pay.com/demo/base-usdc?lang=ko)
