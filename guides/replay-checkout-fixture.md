# Replay hosted checkout callbacks without granting credits twice

[한국어](replay-checkout-fixture.ko.md)

This **runnable Python and SQLite fixture** models order reconciliation and idempotent fulfillment after a verified payment webhook. It uses synthetic snapshots and an in-memory database. It needs no provider account, API key, test tokens, or running web server.

Use it when evaluating hosted checkout for USDC or USDT, a prepaid credit top-up, or a paid download. A checkout return URL shows status to the buyer. A verified event triggers a server-side payment and receipt lookup. Your application grants credits or access only after that lookup agrees with the saved order.

## Run the synthetic test

Save the code block as `replay_fixture.py` and run `python3 replay_fixture.py`. Fields in the fixture represent data your backend has already normalized from a trusted provider lookup. The fixture exercises order decisions and writes. It assumes the HTTP handler has verified the webhook signature before fetching the snapshot.

```python
import sqlite3

ORDER = "order-101"
BUYER = "buyer-01"
CREDITS = 10
SCOPE = ("merchant-test", "project-test", "test", "payment-101", ORDER)
TERMS = ("base-sepolia", "test-usdc", 10_000)

db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE order_state (
    order_id TEXT PRIMARY KEY NOT NULL,
    last_version INTEGER NOT NULL
);
CREATE TABLE grants (
    order_id TEXT PRIMARY KEY NOT NULL,
    buyer_id TEXT NOT NULL,
    credits INTEGER NOT NULL
);
""")
with db:
    db.execute("INSERT INTO order_state VALUES (?, 0)", (ORDER,))


def apply_snapshot(version, funding, decision, receipt, scope=SCOPE):
    if scope != SCOPE:
        return "ignored scope"

    with db:
        updated = db.execute(
            "UPDATE order_state SET last_version=? "
            "WHERE order_id=? AND last_version < ?",
            (version, ORDER, version),
        )
        if updated.rowcount == 0:
            return "stale or duplicate"
        if funding == "unfunded" and decision == "pending":
            return "pending"
        if funding != "funded" or decision != "eligible" or receipt != TERMS:
            return "review"

        grant = db.execute(
            "INSERT INTO grants VALUES (?, ?, ?) ON CONFLICT(order_id) DO NOTHING",
            (ORDER, BUYER, CREDITS),
        )
        return "granted" if grant.rowcount == 1 else "already granted"


assert apply_snapshot(1, "unfunded", "pending", None) == "pending"
assert apply_snapshot(2, "funded", "eligible", ("wrong-chain", "test-usdc", 10_000)) == "review"
assert apply_snapshot(3, "funded", "eligible", ("base-sepolia", "test-usdc", 9_999)) == "review"
assert db.execute("SELECT COUNT(*) FROM grants").fetchone() == (0,)
assert apply_snapshot(4, "funded", "eligible", TERMS) == "granted"
assert apply_snapshot(4, "funded", "eligible", TERMS) == "stale or duplicate"
assert apply_snapshot(1, "unfunded", "pending", None) == "stale or duplicate"
assert apply_snapshot(5, "funded", "eligible", TERMS) == "already granted"
assert apply_snapshot(6, "funded", "held", ("base-sepolia", "test-usdc", 9_999)) == "review"
assert apply_snapshot(
    999, "funded", "eligible", TERMS,
    ("merchant-test", "other-project", "test", "payment-101", ORDER),
) == "ignored scope"
assert db.execute("SELECT last_version FROM order_state").fetchone() == (6,)
assert db.execute("SELECT buyer_id, credits FROM grants").fetchall() == [(BUYER, CREDITS)]
print("PASS: mismatched, pending, and stale snapshots did not grant extra credits.")
print("Result: one 10-credit grant against the original order.")
```

## Connect the provider boundary

1. Create a [hosted checkout session](checkout-sessions.md) from your server and save the provider payment ID against the original order.
2. [Verify and save the raw webhook](payment-fulfillment.md) before acknowledging receipt. Fetch the provider's current payment and finalized receipt. [Reconcile the scope, order, amount, network, asset, and decision](payment-reconciliation.md) before applying any grant.
3. Keep the order-level unique key when adding an entitlement or [prepaid credit grant](prepaid-credits.md). Handle later adjustments through your order policy. Recheck access before serving downloads.

For a real testnet exercise, 0to1pay offers a Python package and FastAPI or Express examples. A separate public **hosted payment-link** receipt documents one test payment, two verified webhook deliveries, and one access grant. This SQLite fixture models the **order-specific** credit decision locally.

[Python package](https://pypi.org/project/0to1pay/) · [FastAPI example](https://0to1pay.com/examples/fastapi.zip) · [Express example](https://0to1pay.com/examples/express.zip) · [Public testnet receipt](https://github.com/0to1pay/nextjs-usdc-access-pass/blob/main/docs/hosted-payment-link-receipt.md)
