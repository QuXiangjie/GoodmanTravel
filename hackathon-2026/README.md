# Voice AI Hackathon — "The Complete Trip"

DeepLearning.AI · Powered by **Sabre** + **Vocal Bridge**
Sponsors: American Airlines, PayPal, LandingAI, AI Fund

> **Minimum qualifying criteria for prizes: use Sabre APIs AND Vocal Bridge.**
> LandingAI and PayPal credits are offered to help build an end-to-end experience.
> PayPal and American Airlines are awarding special category awards on Saturday.

Source: `Kickoff _ Instructions for Hackathon.pdf` (in this folder)

## Folder layout

| Folder | Contents |
|---|---|
| `sabre/` | Sabre — **start at [`sabre/INDEX.md`](sabre/INDEX.md)** (doc map), plus [`sabre/authentication.md`](sabre/authentication.md) |
| `vocal-bridge/` | Vocal Bridge voice agent setup |
| `landing-ai/` | Agentic Document Extraction (ADE) |
| `paypal/` | PayPal sandbox / payments |

## Account setup checklist

- [ ] **Sabre Dev Studio** — sign up at https://developer.sabre.com/ using **the same email you registered for the event with**. Free access lasts **7 days**. Once logged in you get https://developer.sabre.com/product-collection/hackathon-2026
- [ ] **Vocal Bridge** — sign up at https://vocalbridgeai.com/auth/signup → Dashboard → Billing → Developer Plan → Stripe checkout with promo code `VBHACKMONTH` (1 free month). ⚠️ **Auto-renews next month — set a calendar reminder to cancel.**
- [ ] **LandingAI** — sign up at http://ade.landing.ai with **the same registration email** → 1,000 credits. An extra **10,000 credits** land on 7/16 for accounts registered before then. Then try the **Visual Playground UI**, and install the official Claude Code plugin: `/plugin marketplace add landing-ai/ade-document-processing-skills` then `/plugin install ade-document-processing@ade-document-processing-skills`. See `landing-ai/README.md`.
- [ ] **PayPal** — either (Option 1) your own app at https://developer.paypal.com/dashboard, or (Option 2) pre-configured sandbox credentials from the organizers (react on Discord to request). Both work; no developer.paypal.com account needed for Option 2.

## Vocal Bridge quickstart

**Via UI:** Create agent → https://vocalbridgeai.com/agents/new → choose Web only / Phone only / Both → name, style, greeting, system prompt → optionally enable *AI agent integration mode* (if you already have an agent) or *Outbound calling* → Create → use the **Test** tab → grab an API key under **Develop** → share via **Share agent**.

**Via coding assistant:** create an API key, copy the full Developer Guide (https://vocalbridgeai.com/app/developer-guide) into Claude Code/Cursor, then prompt it to build a server-side `/api/voice-token` route and wire up `@vocalbridgeai/react`. Keep the API key server-side only — never expose it in the browser.

## Notes

- `hackathon-2026` on the Sabre Dev Hub is **login-gated** — it can't be fetched anonymously (the API returns `403 Visibility allowance restricts access to this path`). Log in with the browser to read it.
