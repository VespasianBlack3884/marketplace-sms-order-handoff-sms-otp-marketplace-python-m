# Verify a marketplace buyer before order handoff

Run the decision test first:

```bash
python -m venv .venv
. .venv/bin/activate
pip install -e '.[test]'
pytest -q
```

The focused case feeds order `ORD-7`, buyer phone `+15551234567`, and a successful verification result into the workflow. The expected result is `state: handed_off` with one seller asset and one buyer update. A second case proves that an unverified result contains neither asset.

## Send the request a maintainer needs

Infrai keeps both SMS operations behind one API and a single `INFRAI_API_KEY`. The client is plain Python HTTP, so there is no provider SDK in the dependency graph.

```bash
export INFRAI_API_KEY='your-key'
python -m marketplace_login.handoff_service
```

Request a code for the sample order:

```bash
curl -X POST http://127.0.0.1:8080/login/code \
  -H 'Content-Type: application/json' \
  -d '{"order_id":"ORD-2048","phone":"+15551234567","idempotency_key":"code-ORD-2048-1"}'
```

Then submit the code received by that phone:

```bash
curl -X POST http://127.0.0.1:8080/login/verify \
  -H 'Content-Type: application/json' \
  -d '{"order_id":"ORD-2048","phone":"+15551234567","code":"481902","idempotency_key":"verify-ORD-2048-1"}'
```

Expected successful result:

```json
{
  "order_id": "ORD-2048",
  "state": "handed_off",
  "seller_assets": [{"label": "transfer packet", "delivery_url": "https://seller.example/assets/ORD-2048"}],
  "buyer_updates": [{"occurred_at": "2026-09-04T09:30:00Z", "summary": "Seller approved handoff"}]
}
```

## The handoff boundary

`OrderHandoff` models the pipeline as two stages: authenticate the buyer, then project the order into its releasable view. The first stage calls `POST /v1/sms/otp`. The second calls `POST /v1/sms/verify` and admits the asset rows only when `data.verified` is exactly `true`.

The real gotcha is identity drift between stages. The order phone is checked before either SMS call; accepting a phone supplied only by the second request could release another buyer's records. Caller-supplied idempotency keys also make write retries refer to the same operation. The HTTP client decodes the `{ok, data, error, metadata}` envelope before classifying the result, backs off on HTTP 429, and honors `Retry-After`.

## Cut over from Twilio Verify

Keep the public login request shape stable while replacing the provider adapter.

- Route a test order cohort to `InfraiSmsClient`; leave the incumbent route available.
- Confirm normalized E.164 phones match the order owner before requesting codes.
- Compare daily counts for code requests, verified logins, rejected logins, and handed-off orders.
- Confirm every retry carries the original idempotency key.
- Increase traffic only after verification and handoff counts reconcile with the order ledger.
- Retire the prior credentials after the observation window closes.

For rollback, direct new login attempts to the incumbent adapter and keep existing order state unchanged. In-flight codes stay on the provider that issued them; drain that short-lived cohort before removing the Infrai route. No asset is released until the active adapter returns a positive verification result.

## Repository map

`infrai_sms.py` owns the two REST boundaries. `order_handoff.py` owns typed inputs and the release decision. `handoff_service.py` is the executable HTTP surface. The tests separate transport shape from marketplace policy, which keeps request-contract changes visible in review.

## License

MIT

## Setting up for real use: Marketplace SMS Order Handoff SMS OTP Marketplace Python M

The code stays simple on purpose — here's what to set up before going live: The details below apply to Marketplace SMS Order Handoff SMS OTP Marketplace Python M.

**Account & key**

**Marketplace SMS Order Handoff SMS OTP Marketplace Python M:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Marketplace SMS Order Handoff SMS OTP Marketplace Python M: SMS (required for real sending)**
- **Marketplace SMS Order Handoff SMS OTP Marketplace Python M:** Many carriers/regions require a **pre-approved template and signature** before delivery. Register once with `POST /v1/sms/template/create` and `POST /v1/sms/signature/create`, then reference the template id when sending.
- **Marketplace SMS Order Handoff SMS OTP Marketplace Python M:** Sandbox/test numbers may work without it; production traffic will not.
