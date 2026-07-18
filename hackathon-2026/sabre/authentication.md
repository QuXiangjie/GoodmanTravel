# Sabre — Authentication (hackathon)

Source: https://developer.sabre.com/product-collection/hackathon-2026/v1/index.html#tab-authentication (login-gated)

## The short version

**There is no OAuth token exchange to implement.** The hackathon hands you a pre-generated
bearer token. You do not have a `client_id` / `client_secret`, and you never call a
`/v2/auth/token` endpoint. You just attach the token to every request:

```
Authorization: Bearer <SABRE_TOKEN>
```

That is the entire authentication flow. The page's "Step 1: Get your credentials /
Step 2: Use the token in API calls" reduces to: copy token → send header.

## Facts

| Item | Value |
|---|---|
| Environment | **CERT / Test only** |
| Token | pre-generated, in `.env` as `SABRE_TOKEN` (396 chars, starts `T1RLAQ`) |
| Validity | **7 days from 13 July 2026** → expires ~**20 July 2026** |
| PCC | **`$SABRE_PCC`** — uppercase letter **O**, not zero |
| Base URL | `https://api.cert.platform.sabre.com` |
| Sharing | Do not share outside the hackathon |

⚠️ **PCC gotcha:** the PCC's 3rd character is the **uppercase letter O**, not the digit zero.
In the Dev Hub's font the two are indistinguishable, and the page explicitly calls this out.
Confirmed from the DOM text, not the rendered pixels. Real value is in `.env` as `SABRE_PCC`.

## One token covers everything

The same token and PCC work across **all** Sabre APIs used in the solution — air *and*
hotel. Per the page: "You can use this PCC across Sabre APIs used in your solution."
Both the Air Search and Hotel Search tabs begin with an identical "Step 1: Authenticate"
that is just the `Authorization: Bearer` header. There is no per-product credential.

## Entitlements — verified by live call

Tested against CERT on 18 July 2026:

- `403 ERR.2SG.SEC.NOT_AUTHORIZED` on generic utility endpoints
  (`/v1/lists/supported/countries`, `/v1/lists/supported/shop/themes`)
- This is **not** an auth failure. A bad/expired token returns `401`. A `403
  NOT_AUTHORIZED` means the token was accepted and the *endpoint* isn't entitled.

So: the token works; entitlement is scoped to the hackathon's air/hotel/agentic surface.

## Flows the collection documents

**Air:** Sabre Flight Shop (multi-source, broader coverage) *or* Flight Shop Lite
(cached, faster, lightweight) → Sabre Flight Check → Create booking → Manage booking.
Key params: origin/destination codes, dates, passenger count + cabin class, optional fare
filters and source preferences.

**Hotel:** search → refine with hotel details → confirm price → create booking → manage booking.

**MCP Server:** authenticate → list tools → connect your agent → try scenarios.
There's also an agentic-skills flow: authenticate → discover skills → load a skill → call a business tool.

## Links

- Authentication skill guide: `product-collection/hackathon-2026/v1/examples/authentication-skills.html`
- Postman: https://www.postman.com/sabre/workspace/sabre-developer-hub-postman-collections
- Discord: https://discord.com/invite/Taqjf6pJ4k
- VocalBridge+Sabre demo video: https://vimeo.com/1210815152

## FAQ (verbatim-ish)

- **New to Sabre?** Start with the New to Sabre Product Collection, then follow its workflow links.
- **Agentic workflows?** Use the Agentic API Product Collection and the Sabre MCP Server.
- **Air + hotel in one project?** Yes — combine both, then add servicing/orchestration.
- **Credentials needed?** Developer Hub account + API token + PCC `$SABRE_PCC` in CERT.
- **Stuck on setup/auth?** Ask a Sabre colleague in the room, or Discord.
