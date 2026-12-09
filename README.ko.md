# 결제 연동 가이드

[English](README.md)

웹사이트나 앱에 결제를 붙일 때 필요한 단계별 가이드입니다. 가격이 고정된 상품은 결제 링크로 시작할 수 있습니다. 주문마다 가격과 상태가 다르면 서버에서 체크아웃을 생성합니다. 다운로드·이용권·크레딧은 서버에서 결제를 확인한 뒤 지급합니다.

| 하고 싶은 일 | 가이드 |
| --- | --- |
| 정적 웹사이트·상점·앱에 구매 버튼 달기 | [웹사이트에 결제 링크 추가하기](guides/payment-links.ko.md) |
| 주문마다 결제창을 만들고 상태 확인하기 | [서버에서 주문별 체크아웃 생성하고 조회하기](guides/checkout-sessions.ko.md) |
| 웹훅이 다시 와도 이용권이나 크레딧 한 번만 지급하기 | [서명 웹훅을 확인하고 디지털 상품 지급하기](guides/payment-fulfillment.ko.md) |

0to1pay 팀이 관리하는 가이드입니다. 일반적인 결제 연동 방식과 **0to1pay Sandbox** 예제를 담았습니다. Sandbox 구매자는 지갑과 테스트 토큰을 사용합니다. 결제 방식을 고르기 전에 실제 구매자가 어떤 수단을 쓰는지 확인하세요.

[공식 시작 가이드](https://0to1pay.com/docs/quickstart?lang=ko) · [API 레퍼런스](https://0to1pay.com/docs/api-reference?lang=ko) · [Base Sepolia 체험](https://0to1pay.com/demo/base-usdc?lang=ko)
