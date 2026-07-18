# PayPal — Payments for "The Complete Trip"

Research notes for the DeepLearning.AI "Complete Trip" Voice AI Hackathon.
PayPal is a **sponsor providing sandbox credits** — not a minimum qualifying requirement
(that's Sabre APIs + Vocal Bridge). But **PayPal is awarding a special category award on
Saturday**, so a good PayPal integration has its own prize track independent of the main one.

**Nothing here is set up yet.** This is a document-collection pass — decisions and
credentials come later.

## Signup: two options, both valid

The kickoff PDF (pages 6–7) says *"Both options work independently, pick whichever fits
your workflow."*

| Option | What you do | When it's right |
|---|---|---|
| **1. Your own app** | Sign up / log in at [developer.paypal.com/dashboard](https://developer.paypal.com/dashboard) → create REST apps → create your own sandbox accounts → view API call logs | You want more test accounts than provided, or access that outlives the hackathon |
| **2. Organizer sandbox** | React to the message on Discord → receive `client_id` + `client_secret` + merchant & buyer sandbox logins | You want to skip signup entirely. **No developer.paypal.com account needed.** |

**Recommendation: Option 1**, and request Option 2 on Discord as a backup. Same five
minutes of work, but you own the credentials, you get the **API call log viewer** (genuinely
useful when a capture silently fails at 2am), and you can mint extra sandbox buyers to test
decline paths. Option 2's only advantage is skipping signup.

Either way, both sides of a transaction are visible at `sandbox.paypal.com`:
- **Business (merchant)** login → Activity → funds received
- **Personal (buyer)** login → Activity → payments sent

## Credentials & auth

### Base URLs

| Environment | REST base | Web/checkout |
|---|---|---|
| Sandbox | `https://api-m.sandbox.paypal.com` | `https://www.sandbox.paypal.com` |
| Production | `https://api-m.paypal.com` | `https://www.paypal.com` |

The `api-m.` prefix is current. Older `api.paypal.com` hostnames still resolve; use `api-m.*`.

### Dashboard layout

Dashboard → **Apps & Credentials** → there's a **Sandbox / Live toggle** at top right.
This toggle is the most important control on the page: sandbox and live apps are entirely
separate objects with different IDs and secrets. A live `client_id` against the sandbox host
returns `401 invalid_client` with no useful detail — **check the toggle first whenever you
see `invalid_client`.**

Each app exposes a **Client ID** (public — safe in the browser JS SDK), a **Client Secret**
(server-side only), and **feature/scope checkboxes** (Vault, Payouts, Invoicing…). Enable
the scopes you need *before* debugging a 403.

Sandbox test accounts live under **Testing Tools → Sandbox Accounts**. Set memorable
passwords on both default accounts immediately — the generated ones are unusable — and give
the buyer account a balance.

### OAuth2 — client credentials

There's no authorization-code flow for standard merchant integrations. Basic auth, one call:

```bash
curl -v -X POST "https://api-m.sandbox.paypal.com/v1/oauth2/token" \
  -u "$PAYPAL_CLIENT_ID:$PAYPAL_CLIENT_SECRET" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials"
```

```json
{ "access_token": "A21AAF...", "token_type": "Bearer", "expires_in": 32400, "app_id": "APP-80W..." }
```

Read `expires_in` — don't hardcode it. PayPal's docs say tokens live "15 minutes or eight
hours depending on scopes"; sandbox `client_credentials` tokens commonly come back at 32400s
(9h). **Cache and reuse the token.** Minting one per API call is the #1 hackathon
anti-pattern and the fastest route to a 429. There is no refresh token — just call again.

The server SDKs handle all of this for you; you only write this curl if you're going raw.

## Taking a payment — Orders v2

### The flow

```
BROWSER                          YOUR SERVER                     PAYPAL
   |                                  |                             |
   | click PayPal button              |                             |
   |--- POST /api/orders ------------>|                             |
   |                                  |-- POST /v2/checkout/orders ->|
   |                                  |<-- 201 { id } --------------|
   |<-- { id } -----------------------|                             |
   |                                                                |
   | SDK opens PayPal popup, buyer approves ------------------------>|
   |<-- onApprove({ orderID }) -------------------------------------|
   |                                                                |
   |--- POST /api/orders/:id/capture ->|                            |
   |                                  |-- POST /orders/{id}/capture ->|
   |                                  |<-- 201 COMPLETED -----------|
   |                                  | write booking to LOCAL DB   |
   |<-- capture result ---------------|                             |
                                      |<== webhook PAYMENT.CAPTURE.COMPLETED
```

**The rule:** every call needing `client_secret` is server-side. The browser sees only the
public `client-id` and an `orderID`. And **always compute the price server-side from your own
DB** — a `POST /api/orders` that trusts an `amount` from the browser is a free-flights exploit.

(`api-m.*.paypal.com` sends no permissive CORS headers, so direct browser `fetch()` to it
fails preflight anyway. That's by design, not a bug to work around.)

### Create order

```bash
curl -X POST "https://api-m.sandbox.paypal.com/v2/checkout/orders" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H "PayPal-Request-Id: booking-QT7X92-attempt-1" \
  -d '{
    "intent": "CAPTURE",
    "purchase_units": [{
      "reference_id": "BOOKING-QT7X92",
      "invoice_id": "QT7X92",
      "custom_id": "user_8891|trip_4432",
      "soft_descriptor": "QUTRAVEL",
      "amount": {
        "currency_code": "USD",
        "value": "742.60",
        "breakdown": {
          "item_total": { "currency_code": "USD", "value": "680.00" },
          "tax_total":  { "currency_code": "USD", "value": "62.60" }
        }
      },
      "items": [
        { "name": "SFO-NRT 2026-09-14 Economy", "sku": "FLT-UA837", "quantity": "1",
          "unit_amount": { "currency_code": "USD", "value": "540.00" },
          "tax": { "currency_code": "USD", "value": "52.60" }, "category": "DIGITAL_GOODS" },
        { "name": "Hotel Gracery Shinjuku - 2 nights", "sku": "HTL-GRACERY", "quantity": "1",
          "unit_amount": { "currency_code": "USD", "value": "140.00" },
          "tax": { "currency_code": "USD", "value": "10.00" }, "category": "DIGITAL_GOODS" }
      ]
    }],
    "payment_source": { "paypal": { "experience_context": {
      "brand_name": "QuTravel",
      "shipping_preference": "NO_SHIPPING",
      "user_action": "PAY_NOW",
      "return_url": "https://example.com/return",
      "cancel_url": "https://example.com/cancel"
    }}}
  }'
```

Returns `201` with an `id` and a `payer-action` link (the checkout URL).

Things that bite:
- **`amount.value` must equal the sum of `breakdown`**, and `item_total` must equal
  `Σ(unit_amount × quantity)`. Mismatch → `422 AMOUNT_MISMATCH`. This is the most common
  first-call failure.
- All money values are **strings**: `"742.60"`, not `742.6`. Zero-decimal currencies
  (JPY, KRW, VND) reject `"12000.00"` — use `"12000"`.
- Orders expire from `CREATED` after **3 hours**. Fine for a hackathon.
- `application_context` is the legacy location for experience settings — use
  `payment_source.paypal.experience_context` in new code.

### Capture

```bash
curl -X POST "https://api-m.sandbox.paypal.com/v2/checkout/orders/{id}/capture" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H "PayPal-Request-Id: capture-QT7X92-1" \
  -d '{}'
```

**Save `purchase_units[0].payments.captures[0].id`** — that capture ID is what you refund
against. Persist it on the booking row.

### CAPTURE vs AUTHORIZE

| | `CAPTURE` | `AUTHORIZE` |
|---|---|---|
| Money moves | Immediately | Only on a later capture call |
| Calls | create → capture | create → authorize → capture |
| Window | n/a | ~3 day honor, valid to **29 days** |
| Travel fit | Instant-confirm bookings | Hold funds while the GDS confirms inventory, then capture or void |

`AUTHORIZE` is the genuinely correct model for travel — you can't confirm a seat until Sabre
confirms it, and that call can fail *after* the buyer has paid. But it doubles the state
machine. **Build `CAPTURE` for the demo and articulate `AUTHORIZE` as the production path.**
That contrast shows domain understanding, not just API familiarity, and costs zero build time.

### SDK versions (verified against npm/PyPI, July 2026)

| Package | Version |
|---|---|
| `@paypal/paypal-server-sdk` | 2.4.0 |
| `paypal-server-sdk` (PyPI) | 2.3.0 |
| `@paypal/react-paypal-js` | 10.1.2 |
| `@paypal/paypal-js` (vanilla) | 10.0.3 |

Python's pip package is `paypal-server-sdk` but the **import name is `paypalserversdk`**.
Don't use `paypalrestsdk` — that's the deprecated legacy SDK.

Canonical working samples for Node, Python and React live in
[paypal-examples/docs-examples](https://github.com/paypal-examples/docs-examples/tree/main/standard-integration).
Two things to fix in them before shipping: the amount is hardcoded to `"100.00"` and ignores
the cart, and there's no `PayPal-Request-Id`.

### ⚠️ react-paypal-js v10 version trap

v10 ships **two APIs** and the README documents only the newer one:

- Root import `@paypal/react-paypal-js` → `PayPalScriptProvider` / `PayPalButtons` — this is
  the **V5** API and it is still present in v10.
- Subpath `@paypal/react-paypal-js/sdk-v6` → `PayPalProvider` /
  `PayPalOneTimePaymentButton` / `usePayPal` hooks — the **V6** API.

PayPal's own sample app still uses V5. **Use V5 for the hackathon** — every tutorial and
StackOverflow answer targets it, so you unblock faster at 2am. The signature that silently
breaks when copying between versions: V5 `createOrder` returns a bare order-ID string, V6
returns `{ orderId }`.

`client-id=test` in the JS SDK script tag works for a credential-free smoke test.

## Webhooks

Not optional even in a demo: **if the buyer's browser dies between approval and your capture
response, the synchronous path never tells you the payment succeeded.** The webhook does.
Worth saying out loud to judges.

| Event | Act on it? |
|---|---|
| `CHECKOUT.ORDER.APPROVED` | Informational — money hasn't moved. **Don't fulfill here.** |
| `PAYMENT.CAPTURE.COMPLETED` | ✅ **Fulfillment trigger.** Issue the ticket. |
| `PAYMENT.CAPTURE.PENDING` | Hold the booking |
| `PAYMENT.CAPTURE.DENIED` / `.DECLINED` | Release inventory |
| `PAYMENT.CAPTURE.REFUNDED` | Cancel booking, update ledger |
| `PAYMENT.AUTHORIZATION.CREATED` / `.VOIDED` | Only if using AUTHORIZE |

Listener must be **HTTPS on 443**, respond **2xx**; PayPal retries non-2xx **up to 25 times
over 3 days**. Use ngrok/cloudflared locally plus the
[webhooks simulator](https://developer.paypal.com/api/rest/webhooks/simulator/) (simulator
events don't pass postback verification).

Two verification methods: **postback** to
`/v1/notifications/verify-webhook-signature` (simpler, one extra API call) or
**self-verification** against the cert at `paypal-cert-url` (PayPal's preferred, faster).

Both depend on the raw bytes. PayPal's docs are emphatic that the payload must be posted back
*"exactly as received, with no deviations"* — if your framework re-serializes JSON, key
reordering breaks verification. **Capture the raw body** (`express.raw({type:'application/json'})`)
before any JSON middleware touches it. And validate that `paypal-cert-url` is on a
`*.paypal.com` host before fetching it, or an attacker points you at their own cert.

ACK fast, process async, and **dedupe on `event.id`** — with 25 retries you will get
duplicates, and a duplicate `PAYMENT.CAPTURE.COMPLETED` that double-books a seat is exactly
what a judge will poke at.

## Idempotency & errors

Send a unique **`PayPal-Request-Id`** on every POST. PayPal stores it 6 hours and returns the
original result on replay: **`201` = executed, `200` = replayed**. Derive the key from your
own domain object (`capture-{bookingRef}-{attempt}`) — a random `uuid()` regenerated on retry
defeats the whole mechanism. Serialize retries; two simultaneous requests with the same ID
may fail the second.

Errors carry a **`debug_id`** — always log it, it's the only thing PayPal support can act on.

| Status | Common issues |
|---|---|
| 401 | Bad token — or sandbox/live credential mixup |
| 409 | Idempotency key reused with a *different* payload |
| 422 | `AMOUNT_MISMATCH`, `INSTRUMENT_DECLINED`, `PAYER_ACTION_REQUIRED`, `ORDER_ALREADY_CAPTURED`, `DUPLICATE_INVOICE_ID` |
| 429 | Rate limited (see below) |

Worth handling explicitly: **`INSTRUMENT_DECLINED`** is recoverable — call `actions.restart()`
to reopen the popup so the buyer picks another funding source (nice demo moment).
**`ORDER_ALREADY_CAPTURED`** usually means a double-submit; treat as success and look up the
existing capture. **`DUPLICATE_INVOICE_ID`** is a real travel risk if a buyer retries a failed
booking with the same PNR — suffix it (`QT7X92-2`).

### Refunds

`POST /v2/payments/captures/{capture_id}/refund` — empty body for full, or
`{"amount": {...}, "note_to_payer": "..."}` for partial. Multiple partials allowed up to the
captured total. Note PayPal **doesn't return the processing fee** on refunds in most regions.

### Rate limits

PayPal publishes no numeric thresholds — you get a **429 `RATE_LIMIT_REACHED`**, temporarily.
Their two official mitigations: **cache OAuth tokens** and **use webhooks instead of polling**.
Sandbox is throttled more aggressively than production; a tight loop hammering
`/v1/oauth2/token` will trip it.

## Sandbox testing

**Negative testing** (sandbox only) via the `PayPal-Mock-Response` header:

```bash
-H 'PayPal-Mock-Response: {"mock_application_codes": "INSTRUMENT_DECLINED"}'
```

Useful codes: `INSTRUMENT_DECLINED`, `TRANSACTION_REFUSED`, `DUPLICATE_INVOICE_ID`,
`PERMISSION_DENIED`, `INTERNAL_SERVER_ERROR`. Card declines use a case-sensitive trigger in
the **cardholder name** field, e.g. `CCREJECT-EXPIRED`.

Other sandbox facts:
- Sandbox emails **never leave the sandbox** — they land on the receiving sandbox account's
  Notifications page. Don't wait for real email.
- Use an **incognito window** for `sandbox.paypal.com` — sandbox and live PayPal cookies
  fight each other, and this causes a lot of "why am I logged out" confusion.
- **Country/currency mismatch** is a classic trap: a business account domiciled in one
  country may reject another currency (`CURRENCY_NOT_SUPPORTED`). Create both test accounts
  in the **same country**; US/USD is the path of least resistance.
- Custom sandbox buyers can be created with zero balance and no funding instrument, which
  produces confusing checkout failures. Give the buyer a balance.
- The sandbox is genuinely flakier than production — intermittent 500s happen. Build
  retry-with-backoff early rather than debugging code that was fine.

## PayPal's agentic tooling — relevant to the special award

This is where the PayPal prize probably lives. Three layers:

### 1. Agent Toolkit

[github.com/paypal/agent-toolkit](https://github.com/paypal/agent-toolkit) — wraps PayPal REST
APIs as LLM function-calling tools. `npm install @paypal/agent-toolkit` /
`pip install paypal-agent-toolkit`.

Frameworks (from the source tree, which covers more than the README claims): Vercel AI SDK,
LangChain, OpenAI Agents SDK, Amazon Bedrock, MCP, CrewAI (Python).

**TypeScript: 32 tools. Python: 27.** Invoices, Payments (`create_order`, `get_order`,
`pay_order`, `create_refund`), Disputes, Shipment tracking, Catalog, Subscriptions, Reporting.

⚠️ **The Python build is missing 5 tools TypeScript has** — `create_refund`, `get_refund`,
`update_product`, `update_subscription`, `update_plan`. **If refunds matter to the demo, use
TypeScript.** There is **no Payouts tool** in either — call that REST API directly.

📄 **See [`agent-toolkit.md`](./agent-toolkit.md)** in this folder for the full index: complete
tool catalog, the real `actions` config map (the one in PayPal's own README is wrong), verbatim
per-framework code, and the `PROMPTS.md` voice-intent → tool mapping table.

### 2. Remote MCP server

Endpoints: `https://mcp.paypal.com` (prod), `https://mcp.sandbox.paypal.com` (sandbox).

⚠️ **PayPal's own quickstart is wrong.** Live endpoint probes (18 Jul 2026):

| Path | Result |
|---|---|
| `/mcp` | 401 — **live**, streamable HTTP, wants auth |
| `/sse` | 401 — **live**, SSE |
| `/http` | **404 — dead, despite being documented** |

Use `/mcp`. (401 is the good outcome — the endpoint exists and is demanding a token.)

Discovery shows full OAuth 2.1 with PKCE and a `registration_endpoint`, meaning Claude Code
should do the browser handshake automatically rather than needing a pasted token:

```sh
claude mcp add --transport http paypal https://mcp.sandbox.paypal.com/mcp
```

The server also does **restricted tool visibility** — the model only sees tools your token is
scoped for. That's a real answer if a judge asks how you stop an agent doing something it
shouldn't.

### 3. Agentic commerce protocols

PayPal has deliberately spread across several standards rather than betting on one:

- **AP2 (Agent Payments Protocol)** — Google-originated, PayPal announced support Sept 2025.
  Three **mandates** as W3C Verifiable Credentials: **Cart Mandate** (human-present, both
  parties sign), **Intent Mandate** (human-not-present pre-authorization with budget/timing
  conditions), **Payment Mandate** (signals agent presence to the issuer). The pitch is
  cryptographically verifiable consent. **No shipping mandate API and no announced date** —
  anything mandate-shaped in a demo is your own simulation, and you should say so.
- **ACP** — OpenAI/Stripe checkout protocol; PayPal + OpenAI announced Oct 2025 that PayPal's
  merchant network connects to ChatGPT in 2026.
- **Agent Ready** / **Store Sync** — PayPal's own products (announced Oct 2025).
- **PYUSD** — ~$3.9B market cap Q1 2026; PayPal markets it for agentic use (instant
  settlement, no chargebacks, cross-border).
- **x402** — Coinbase-originated, Linux Foundation. **Not a PayPal protocol.** The adjacency
  is PYUSD being x402-compatible. Don't tell a judge PayPal "supports x402."

## Where this fits "The Complete Trip"

Only one data point exists on PayPal's actual judging taste: **Dev Days 2025**, judged by
three PayPal executives on an agentic-commerce theme. Winners were **CrawlerPal** ($5K, a
paywall AI agent that pays autonomously), **Codebusters** ($3K, a Shopware integration
modernization), and **Rosen** ($2K, PYUSD social trading). Read the signal — PayPal rewarded
**agentic payment plumbing over polished consumer UI**, and PYUSD punched above its weight.

**The angle nobody else will have: voice is the hardest modality for proving consent**, and
consent is exactly what AP2's mandates exist to solve. Capture the user's spoken confirmation,
hash it with the cart contents, timestamp and sign it, attach it to the order as an
Intent/Cart Mandate analogue. Even simulated, it shows you understood PayPal's roadmap rather
than just calling an API.

A demo arc touching four distinct PayPal products in one continuous voice thread:

1. *"Book me the Lisbon flight under €400"* → agent searches Sabre, reads options back
2. Spoken budget constraint captured as an **Intent Mandate** (human-not-present pre-auth)
3. `create_order` → spoken confirmation → `pay_order` (human-present **Cart Mandate**)
4. `generate_invoice_qr_code` → hold the phone up and scan it live on camera — turns an
   invisible voice transaction into something visible on stage
5. *"Split this with my three friends"* → **Referenced Payouts** against the captured txn
6. *"Cancel the second night"* → `create_refund`

**Payouts** (`POST /v1/payments/payouts`) is worth knowing for steps 5–6: up to 15,000
payments per call, recipients can be PayPal *or* Venmo, and **reusing a `sender_batch_id`
from the last 30 days is rejected** — free idempotency, which matters enormously for a voice
agent where a mis-heard confirmation could otherwise double-pay. Wire the batch ID to the
conversation/booking ID. **Referenced Payouts** (`/v1/payments/referenced-payouts`) disburses
against an existing captured transaction — the natural fit for splitting a hotel bill.

Barge-in and mis-transcription are the real failure modes of a voice payment agent. Lean on
`PayPal-Request-Id` and the Payouts batch dedupe, and **say out loud during the demo that you
did** — judges who work on payments will notice.

## Travel-specific notes

**Model a multi-leg trip as one purchase unit with multiple `items`**, not multiple purchase
units. Multiple units mean multiple payees and separate captures — that's a marketplace
pattern requiring Multiparty onboarding, far too much scope here.

| Field | Use for |
|---|---|
| `reference_id` | Your booking/cart ID (addressable in PATCH) |
| `invoice_id` | **PNR / booking reference** — surfaces on the buyer's statement |
| `custom_id` | Internal correlation (`user_id\|trip_id`), opaque, echoed in webhooks |
| `soft_descriptor` | Card statement name — reduces "who is this charge?" chargebacks |
| `items[].category` | `DIGITAL_GOODS` for e-tickets — avoids shipping logic |
| `amount.breakdown.tax_total` | Airline taxes are large; itemize or the total looks wrong |

Experience context for travel: `shipping_preference: "NO_SHIPPING"` (skips address
collection), `user_action: "PAY_NOW"` (button reads "Pay Now", one less step — only when the
total is final).

Currency is per-purchase-unit and an order can't mix currencies. Travel is inherently
multi-currency — decide the settlement currency at quote time and lock it.

`PATCH /v2/checkout/orders/{id}` works while `CREATED` or `APPROVED` — useful if the fare
changes between quote and payment.

## Suggested build order

1. Sandbox app → client ID + secret → sandbox buyer with a balance
2. Server with `/api/orders` and `/api/orders/:id/capture`, **priced from your own DB**, one
   purchase unit, itemized
3. V5 `PayPalButtons` wired to those routes → end-to-end sandbox payment ← *demo works here*
4. Add `PayPal-Request-Id` on create + capture
5. Webhook listener with signature verification + `event.id` dedupe; move fulfillment to
   `PAYMENT.CAPTURE.COMPLETED`
6. Refund route
7. If time: `INSTRUMENT_DECLINED` → `actions.restart()`

The two things that cost the most time if skipped: **raw-body capture for webhook
verification** (silent, maddening failures) and the **`amount` vs `breakdown` arithmetic**
(a 422 on your very first create call).

## Open questions / unverified

- `docs.paypal.ai/developer/tools/ai/agent-tools` returns **404**; the 32-tool list comes
  from the repo, last pushed **2025-11-21** (~8 months stale). **First action once
  credentials exist: connect the MCP server and run `tools/list`** — that resolves the
  staleness question definitively and may reveal newer tools.
- The relationship between `paypal/paypal-mcp-server` and the agent-toolkit's MCP module is
  undetermined. Treat `agent-toolkit` as canonical.
- No 2026 PayPal judging criteria published — the Dev Days reading above is informed
  inference from one data point judged by different people.
- Whether the organizer-provided Option 2 sandbox has the scopes needed for Payouts /
  Invoicing. Worth asking on Discord before building a demo that depends on them.

## Sources

**Setup & auth**
- [Get Started with PayPal REST APIs](https://developer.paypal.com/api/rest/)
- [Authentication](https://developer.paypal.com/api/rest/authentication/) · [Get an access token](https://developer.paypal.com/reference/get-an-access-token/)
- [Sandbox test accounts](https://developer.paypal.com/tools/sandbox/accounts/) · [Sandbox environment](https://developer.paypal.com/api/rest/sandbox/)
- [Negative testing](https://developer.paypal.com/tools/sandbox/negative-testing/request-headers/) · [Card testing](https://developer.paypal.com/tools/sandbox/card-testing/)
- [Rate limiting](https://developer.paypal.com/api/rest/reference/rate-limiting/)

**Orders & checkout**
- [Orders v2 API reference](https://developer.paypal.com/docs/api/orders/v2/) · [Orders v2 errors](https://developer.paypal.com/api/rest/reference/orders/v2/errors/)
- [Standard Checkout — Integrate](https://developer.paypal.com/studio/checkout/standard/integrate)
- [Authorize now, capture later](https://developer.paypal.com/docs/checkout/standard/customize/authorization/)
- [Handle funding failures](https://developer.paypal.com/docs/checkout/standard/customize/handle-funding-failures/)
- [Idempotency guidelines](https://developer.paypal.com/reference/guidelines/idempotency/)
- [Payments v2 (refunds, authorizations)](https://developer.paypal.com/docs/api/payments/v2/)
- [paypal-examples/docs-examples](https://github.com/paypal-examples/docs-examples/tree/main/standard-integration) — working Node/Python/React samples

**Webhooks**
- [Webhooks guide](https://developer.paypal.com/api/rest/webhooks/) · [Verification](https://developer.paypal.com/api/rest/webhooks/rest/) · [Event names](https://developer.paypal.com/api/rest/webhooks/event-names/) · [Simulator](https://developer.paypal.com/api/rest/webhooks/simulator/)

**Agentic**
- [github.com/paypal/agent-toolkit](https://github.com/paypal/agent-toolkit) (README, PROMPTS.md)
- [MCP server quickstart](https://docs.paypal.ai/developer/tools/ai/mcp-quickstart) · [Remote MCP tool expansion](https://developer.paypal.com/community/blog/mcp-server-toolexpansion/)
- [Agent Payments Protocol](https://developer.paypal.com/community/blog/PayPal-Agent-Payments-Protocol/) (16 Sep 2025)
- [PayPal Launches Agentic Commerce Services](https://newsroom.paypal-corp.com/2025-10-28-PayPal-Launches-Agentic-Commerce-Services-to-Power-AI-Driven-Shopping) (28 Oct 2025)
- [Dev Days 2025 hackathon winners](https://developer.paypal.com/community/blog/winners-dev-days-hackathon/)
- [Payouts v1](https://developer.paypal.com/docs/api/payments.payouts-batch/v1/) · [Referenced Payouts](https://developer.paypal.com/docs/api/referenced-payouts/v1/)
