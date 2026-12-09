# 호스팅 체크아웃 웹훅이 다시 와도 크레딧은 한 번만 지급하기

[English and runnable fixture](replay-checkout-fixture.md)

**Python과 SQLite로 실행하는 오프라인 예제**입니다. 서버가 확인한 결제 정보를 가상 데이터로 만들고, 같은 주문의 크레딧이 한 번만 적립되는지 확인합니다. 운영 계정, API 키, 테스트 토큰, 웹 서버 없이 실행할 수 있습니다.

## 실행 순서

1. [영문 가이드의 Python 예제](replay-checkout-fixture.md#run-the-synthetic-test)를 `replay_fixture.py`로 저장합니다.
2. `python3 replay_fixture.py`를 실행합니다.
3. 미확정 입금, 잘못된 체인, 금액 불일치에서 지급이 없는지 확인합니다. 조건에 맞는 결제는 10크레딧을 한 번 지급합니다. 같은 이벤트, 순서가 뒤바뀐 이벤트, 지급 후 조정, 다른 프로젝트의 결제도 추가 지급을 만들지 않습니다.

## 실제 결제와 연결할 때

- 가맹점 서버에서 [주문별 체크아웃](checkout-sessions.ko.md)을 생성하고 발급된 결제 ID를 원래 주문에 저장합니다.
- [웹훅의 원본 바이트로 서명을 검증](payment-fulfillment.ko.md)하고 이벤트를 저장한 뒤, 결제 서비스에서 현재 결제 상태와 확정 영수증을 조회합니다. [주문, 프로젝트, 환경, 금액, 네트워크, 자산을 대조](payment-reconciliation.ko.md)한 뒤 지급합니다.
- [크레딧 원장](prepaid-credits.ko.md)은 앱에서 관리합니다. 결제 후 배송이나 다운로드 권한에도 같은 주문별 고유 키를 적용할 수 있습니다.

0to1pay 연동은 Python 패키지와 FastAPI·Express 예제에서 확인할 수 있습니다. 아래 공개 영수증은 **호스팅 결제 링크**에서 테스트 결제 1건, 서명 웹훅 전달 2회, 이용권 지급 1회를 기록한 별도 검증입니다. 이 페이지의 SQLite 예제는 **주문별 체크아웃의 지급 판단**을 가상 입력으로 재현합니다.

[Python 패키지](https://pypi.org/project/0to1pay/) · [FastAPI 예제](https://0to1pay.com/examples/fastapi.zip) · [Express 예제](https://0to1pay.com/examples/express.zip) · [공개 테스트넷 영수증](https://github.com/0to1pay/nextjs-usdc-access-pass/blob/main/docs/hosted-payment-link-receipt.md)
