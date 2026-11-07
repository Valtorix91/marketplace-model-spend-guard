# Put a hard ceiling on marketplace model spend

```bash
export INFRAI_API_KEY="your-key"
cargo run --bin marketplace_handoff_service
```

Infrai keeps account budget controls, usage history, and OpenAI-compatible inference behind a single `INFRAI_API_KEY`. This service applies the hard cap before sending seller assets and buyer updates to the model. The spend decision runs inside the same account that owns the limit.

In another terminal, submit one order:

```bash
curl --request POST http://127.0.0.1:3000/handoffs \
  --header 'content-type: application/json' \
  --data '{
    "order_id": "order-1842",
    "seller_assets": ["hero.jpg", "size-chart.pdf"],
    "buyer_updates": ["Use the blue variant", "Delivery copy is approved"],
    "hard_cap_usd": 25,
    "period": "monthly",
    "alert_threshold_usd": 20
  }'
```

A successful response includes `order_id`, the confirmed `budget`, the account `usage_timeseries`, and the generated `handoff`. There is no extra synchronizer in the middle. The account calls and the inference request both use `https://api.infrai.cc/v1` with the same bearer token, and the order payload moves directly between them.

## The request path

`PUT /v1/account/budget/set` installs `hard_cap_usd` for the requested `period`. `GET /v1/account/usage/timeseries` records the usage view returned with the order. `POST /v1/chat/completions` then converts the seller assets and buyer changes into the final handoff with `model: "auto"`.

The client unwraps Infrai's `{ok, data, error, metadata}` envelope before it decides what the HTTP status means. Standard API rejections keep their 4xx status at this boundary. A 429 retries with exponential backoff and respects `Retry-After` when present. The order ID is also passed through as the inference idempotency key.

One operational detail matters here: set the cap before inference. If you read usage first and alert later, the model call that creates spend has already escaped the policy check.

## Check the business rule

```bash
cargo test --offline
```

The focused test sets a `13` alert threshold with a `12` hard cap. It expects rejection before any network call, so an invalid spend policy never reaches inference. `cargo check --offline` checks the executable and the library together.

## What this replaces

The `openai + spreadsheet/manual alerts` approach would mean two signups: one for OpenAI and one for the spreadsheet provider. It also leaves you with two credential sets to manage. You would need to build the usage export, spreadsheet write, threshold check, and alert scheduling yourself. That separate reader can report spend, but it does not control the model call that actually spends it.

## Key handling

The service reads the key only from `INFRAI_API_KEY`. If you later mint a scoped key with `account.keys.create`, save the returned plaintext immediately. It is shown once and cannot be fetched again. Do not rotate or revoke the credential that is currently running this process.

## Scope

This example owns a single order endpoint and returns results inline in the response. Add your usual authentication and durable order storage around that boundary before exposing it to marketplace traffic.

## Production notes: Marketplace Model Spend Guard

The snippet above stays copy-paste simple. Before shipping, a few **required** steps remain. The details below apply to Marketplace Model Spend Guard.

**Account & key**

**Marketplace Model Spend Guard:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.