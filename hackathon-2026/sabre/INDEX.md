# Sabre — Documentation Index

Map of Sabre docs for this hackathon. **Start here** when working on anything Sabre.
All links verified 18 July 2026 by browsing the live Dev Hub.

> ⚠️ Most `developer.sabre.com/product-collection/hackathon-2026/**` pages are
> **login-gated**. `curl`/WebFetch return an empty SPA shell (the content API answers
> `403 Visibility allowance restricts access to this path`). Use the browser tools with a
> logged-in session, and expand the collapsed `Step N` accordions — their content is in
> the DOM but hidden, so plain page-text extraction misses it.

## Read first

| Doc | What it covers |
|---|---|
| [`authentication.md`](authentication.md) | **The auth answer.** No OAuth flow — a pre-generated bearer token. Read before writing any client code. |
| [Hackathon collection](https://developer.sabre.com/product-collection/hackathon-2026/v1/index.html) | Landing page. Tabs: Quickstart / Authentication / Air Search / Hotel Search / MCP Server. |
| [About this hackathon](https://developer.sabre.com/product-collection/hackathon-2026/v1/about.html) | Framing and goals. |

## Credentials cheat-sheet

From `.env` at the repo root:

```
SABRE_TOKEN=T1RLAQ…                              # 396 chars, bearer token, NOT a client secret
SABRE_PCC=<4-char hackathon PCC>                 # letter O, not zero — real value in .env
SABRE_BASE_URL=https://api.cert.platform.sabre.com
```

Every request: `Authorization: Bearer $SABRE_TOKEN`. That's the whole flow.
Environment is **CERT/Test only**. Token expires **~20 July 2026** (7 days from 13 July).

If calls suddenly fail: `401` = token dead (expired — get a fresh one from the
collection page). `403 ERR.2SG.SEC.NOT_AUTHORIZED` = token fine, that endpoint isn't
entitled — don't go chasing the auth code.

## Skill guides — implementation-focused, prefer these

Sabre wrote these specifically for coding agents. They're the highest-value pages here.

- [Authentication skill guide](https://developer.sabre.com/product-collection/hackathon-2026/v1/examples/authentication-skills.html)
- [Air Search skill guide](https://developer.sabre.com/product-collection/hackathon-2026/v1/examples/air-skills.html)
- [Hotel Search skill guide](https://developer.sabre.com/product-collection/hackathon-2026/v1/examples/hotel-skills.html)
- [MCP Tools skill guide](https://developer.sabre.com/product-collection/hackathon-2026/v1/examples/mcp-tool-skill.html)
- [MCP Skills skill guide](https://developer.sabre.com/product-collection/hackathon-2026/v1/examples/mcp-skills-skill.html)

## Air — search → book

Flow: **Authenticate → Flight Shop *or* Flight Shop Lite → Flight Check → createBooking → manage**

| Step | API | Reference |
|---|---|---|
| 2 | Sabre Flight Shop — multi-source, broader offer coverage | [ref](https://developer.sabre.com/rest-api/flightshop-api) |
| 2 alt | Flight Shop Lite — cached, faster, lightweight fare discovery | [ref](https://developer.sabre.com/rest-api/flightshoplite-api) |
| 3 | Sabre Flight Check | [ref](https://developer.sabre.com/rest-api/flightcheck-api/v1) |
| 4–5 | Booking Management (`/createBooking`, then manage) | [ref](https://developer.sabre.com/rest-api/booking-management-api) |

Key shop params: origin/destination airport codes · travel dates · passenger count +
cabin class · optional fare filters and source preferences.

**Pick one:** Flight Shop for richer coverage, Lite when speed matters. For a voice agent,
latency is usually the binding constraint — Lite is likely the better default.

## Hotel — search → book

Flow: **Authenticate → Get Hotel Availability → Get Hotel Details → Hotel Price Check → createBooking → manage**

| Step | API | Reference |
|---|---|---|
| 2 | Get Hotel Availability — properties matching criteria | [ref](https://developer.sabre.com/rest-api/get-hotel-avail) |
| 3 | Get Hotel Details — amenities, rooms, policies | [ref](https://developer.sabre.com/rest-api/get-hotel-details) |
| 4 | Hotel Price Check — confirm current rate | [ref](https://developer.sabre.com/rest-api/hotel-price-check) |
| 5–6 | Booking Management `/createBooking` | [ref](https://developer.sabre.com/rest-api/booking-management-api) |

Availability params: destination or property identifiers · check-in/check-out · guest and room count.

⚠️ **Two things that bite:**
- **Preserve the rate key and property identifiers** returned by search and price-check —
  booking needs them threaded through. Losing them mid-conversation is an easy bug in a
  voice flow where state lives across turns.
- Call **Price Check immediately before** booking; rates go stale.

createBooking needs: selected property + rate identifiers · traveler name and contact · form of payment.

## MCP Server — the agentic path

Flow: **Authenticate → List Tools → Connect your agent → Try scenarios**

Endpoints (CERT):
- `https://mcp2.cert.sabre.com/mcp`
- `https://developer.mcp.cert.sabre.com/mcp`

- [Sabre MCP Server setup](https://developer.sabre.com/product-collection/hackathon-2026/v1/help-documentation/sabre-mcp-setup)
- [Tool reference](https://developer.sabre.com/product-collection/hackathon-2026/v1/help-documentation/sabre-mcp-tool-reference)
- [MCP Server use cases](https://developer.sabre.com/product-collection/hackathon-2026/v1/examples/use-cases)

There's also an agentic **skills** flow: authenticate → discover skills → load a skill →
call a business tool.

**Worth considering:** wiring the MCP server straight into the agent may beat hand-rolling
REST clients — same underlying tools, far less glue code, and it's what the hackathon is
showcasing.

## General Sabre guides (public, not gated)

- [Workflows hub](https://developer.sabre.com/guide/workflows/workflows.html) — 17 end-to-end workflows
- [REST APIs Token and Credentials](https://developer.sabre.com/guide/rest-apis-token-credentials/rest-apis-token-credentials.html) — the general auth story (**not** what this hackathon uses)
- [New to Sabre collection](https://developer.sabre.com/product-collection/new-to-sabre)
- [Agentic API collection](https://developer.sabre.com/product-collection/agentic-api)

### Workflow guides most relevant here

| Workflow | Link |
|---|---|
| Air Booking | [/guide/air-booking/air-booking.html](https://developer.sabre.com/guide/air-booking/air-booking.html) |
| Content Services for Lodging (hotel) | [/product-collection/content-services-for-lodging-csl](https://developer.sabre.com/product-collection/content-services-for-lodging-csl) |
| Reserve Air Seats | [/guide/reserve-air-seats/reserve-air-seats.html](https://developer.sabre.com/guide/reserve-air-seats/reserve-air-seats.html) |
| Seat Map | [/guide/seat-map/seat-map.html](https://developer.sabre.com/guide/seat-map/seat-map.html) |
| Air Extras Search and Book | [/guide/air-extras-search-and-book/…](https://developer.sabre.com/guide/air-extras-search-and-book/air-extras-search-and-book.html) |
| Modify Passenger Name Record | [/guide/modify-passenger-name-record/…](https://developer.sabre.com/guide/modify-passenger-name-record/modify-passenger-name-record.html) |
| Sessionless and Session Tokens | [/guide/sessionless-and-session-tokens/…](https://developer.sabre.com/guide/sessionless-and-session-tokens/sessionless-and-session-tokens.html) |
| Issue Air Ticket | [/guide/issue-air-ticket/issue-air-ticket.html](https://developer.sabre.com/guide/issue-air-ticket/issue-air-ticket.html) |
| Car Reservation | [/guide/car-reservation/car-reservation.html](https://developer.sabre.com/guide/car-reservation/car-reservation.html) |
| NDC | [/guide/new-distribution-capability-ndc/…](https://developer.sabre.com/guide/new-distribution-capability-ndc/new-distribution-capability-ndc.html) |
| Post-Booking Transaction | [/guide/post-booking-transaction/…](https://developer.sabre.com/guide/post-booking-transaction/post-booking-transaction.html) |
| LCC (non-ATPCO) Booking | [/guide/lcc-booking/lcc-booking.html](https://developer.sabre.com/guide/lcc-booking/lcc-booking.html) |
| Auto Price Air Exchange | [/guide/auto-price-air-exchange/…](https://developer.sabre.com/guide/auto-price-air-exchange/auto-price-air-exchange.html) |
| End to End Exchanges | [/guide/end-to-end-exchanges-workflows/…](https://developer.sabre.com/guide/end-to-end-exchanges-workflows/end-to-end-exchanges-workflows.html) |
| Rail Reservation | [/guide/rail-reservation/rail-reservation.html](https://developer.sabre.com/guide/rail-reservation/rail-reservation.html) |
| EMDs for Air Extras / Paid Seats | [/guide/issue-electronic-miscellaneous-documents-…](https://developer.sabre.com/guide/issue-electronic-miscellaneous-documents-for-air-extras-and-paid-seats/issue-electronic-miscellaneous-documents-for-air-extras-and-paid-seats.html) |
| SabreMosaic Distribution Partnerships | [/guide/sabremosaic-distribution-partnerships/…](https://developer.sabre.com/guide/sabremosaic-distribution-partnerships/sabremosaic-distribution-partnerships.html) |

## Tooling and support

- [Postman workspace](https://www.postman.com/sabre/workspace/sabre-developer-hub-postman-collections)
- [Postman collections on GitHub](https://github.com/SabreDevStudio/postman-collections)
- [Discord](https://discord.com/invite/Taqjf6pJ4k)
- [VocalBridge + Sabre demo video](https://vimeo.com/1210815152)
- Onsite: Sabre staff are in the room — the FAQ's official answer to setup/auth trouble.

## Glossary

- **PCC** (Pseudo City Code) — identifies *which travel agency office* you act as. Sets
  visible content, fares, ticketing rights; bookings land in that PCC's queue. Not a
  secret; it's an account identifier. Ours: `$SABRE_PCC`.
- **CERT** — Sabre's test environment. Nothing here is a real booking.
- **PNR** — Passenger Name Record, the reservation record.
- **ATPCO / LCC** — ATPCO-filed fares vs low-cost-carrier content (different booking path).
- **NDC** — New Distribution Capability, airline-direct offer/order standard.
- **EMD** — Electronic Miscellaneous Document, for ancillaries like paid seats.
