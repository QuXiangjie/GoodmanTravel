# LandingAI — Agentic Document Extraction (ADE)

Research notes for the DeepLearning.AI "Complete Trip" Voice AI Hackathon.
LandingAI is a **sponsor providing credits** — not a minimum qualifying requirement
(that's Sabre APIs + Vocal Bridge). Use it to make the trip experience end-to-end.

> The organizers' framing, verbatim from the kickoff PDF: *"Many creative use cases
> exist at the intersection of voice and documents."* They also offer **expert help
> from the team at LandingAI** on site — go use the mentors, that's free signal on
> what the judges find impressive.

**📁 Full docs mirrored locally in [`docs/`](docs/)** — `llms-full.txt` is the entire
documentation site in one file, plus both OpenAPI specs. Grep it instead of guessing
(or searching the web, which surfaces a lot of stale v1 material). See [`docs/README.md`](docs/README.md).

## What it is

**LandingAI** is a document-AI company (founded by Andrew Ng — same orbit as
DeepLearning.AI, which is why it's sponsoring). Its current flagship product is
**Agentic Document Extraction (ADE)**: an API that turns visually messy documents —
scanned PDFs, photos of paper, multi-page forms, nested tables, charts, checkboxes —
into **structured, grounded JSON**.

The pitch vs. plain OCR: OCR gives you a soup of characters. ADE gives you
hierarchical structure (this is a table, this cell belongs to that header) plus a
**bounding box + page number for every block**, so you can point at where an answer
came from. That traceability is the actual selling point — it's what makes the
output safe to feed into an LLM or a booking action.

Under the hood is **DPT-3** on the current v2 API (**DPT-2**, introduced September 2025,
powers v1). LandingAI claims 99.16% accuracy on DocVQA. Treat vendor benchmarks as
vendor benchmarks.

Compliance: SOC 2 Type II, GDPR (EU-hosted deployment available). ⚠️ **Zero Data
Retention and HIPAA/BAA are Team-and-Enterprise only — not available on the Explore
plan you'll be on.** Don't claim ZDR in the pitch on a hackathon account. (Where ZDR
*is* available, it consumes no extra credits on v2.)

## The two-step mental model

Everything in ADE is **parse → extract**:

1. **Parse** — document in; `markdown` + a hierarchical `structure` tree + `metadata`
   out, with grounding (1-indexed page, `xmin/ymin/xmax/ymax` box) on every block.
   Foundational, schema-free.
2. **Extract** — parsed Markdown + *your schema* in, typed fields out, each with
   source metadata pointing back to where it came from.

You can run parse alone (great for RAG) or chain both (great for "read this
passport / receipt / itinerary and give me fields").

`classify` (label each page by type), `section` (build a table of contents), `split`
(separate a file into sub-documents), and `build-schema` also exist — but are
**v1-only**, confirmed by the OpenAPI specs in `docs/`. v2 has *only* parse and
extract. So "is this a passport or a boarding pass?" routing means a v1 call
alongside your v2 pipeline. Parse v2 output is not compatible with v1 Extract/Section.

## Signup & credits (hackathon)

- Sign up at **http://ade.landing.ai** with **the same email you registered for the
  event with**.
- **1,000 free credits** on the default *Explore* (pay-as-you-go) plan, no card.
- Hackathon bonus: **+10,000 credits** for accounts registered before 7/16.
- API key: https://ade.landing.ai/settings/api-key
- ⚠️ The PDF flags this as **critical** (highlighted in the original): the credits are
  matched against your registration email. Wrong email = no bonus credits.

### Organizers' recommended on-ramp (from the kickoff PDF)

1. **Visual Playground UI** in the ADE dashboard — drag a document in and see what
   comes back before writing any code. Fastest way to find out whether a phone photo
   of a passport actually works.
2. **The Claude Code plugin** (see below) or [the docs](https://docs.landing.ai/ade/build-with-ai-agents).

## Claude Code plugin ⭐

LandingAI ships official **ADE skills for AI coding agents** (Claude Code, Cursor,
anything supporting the Agent Skills convention). Two skills: `document-extraction`
(core parse/extract ops) and `document-workflows` (end-to-end pipeline patterns).
Once installed, the agent picks up ADE patterns automatically instead of guessing
at the SDK.

Install — type these in Claude Code (not yet installed on this machine as of 7/18):

```
/plugin marketplace add landing-ai/ade-document-processing-skills
/plugin install ade-document-processing@ade-document-processing-skills
/reload-plugins
```

The third step is required to activate it — easy to miss.

Doing this **before** we start building is worth the two minutes — it means the
code we generate follows LandingAI's own idioms rather than my reconstruction of
them from docs.

### Docs MCP server

There's also an MCP server, though note it serves **documentation**, not document
processing — it "connects AI tools to ADE documentation and ADE skills":

```bash
claude mcp add --transport http ade-docs https://docs.landing.ai/mcp
```

Lower value for us than it looks, since `docs/llms-full.txt` in this folder is
already the whole doc set offline and greppable. Useful mainly to stay current if
LandingAI ships another change like the 17 July one.

## Credit consumption (v2 / DPT-3) — exact formulas

All totals round up to the nearest 0.1 credit.

| API | Cost |
|---|---|
| **Parse v2** (sync) | `1 credit/page` + `0.5 credits per 1,000 output chars` |
| **Parse Jobs v2** — standard tier *(default)* | `0.5 credits/page` + `0.25 per 1,000 output chars` |
| **Parse Jobs v2** — priority tier | same as sync |
| **Extract v2** (sync) | input `1 credit / 2,500 chars` + output `1 credit / 500 chars` |
| **Extract Jobs v2** — standard tier *(default)* | input `1 / 5,000 chars` + output `1 / 1,000 chars` |
| **Extract Jobs v2** — priority tier | same as sync |

### 💰 The async job API on standard tier is exactly half price

That's the single biggest cost lever. Sync parse of a 10-page itinerary at ~3,000
chars/page costs `10 × (1 + 1.5)` = **25 credits**; the same job on standard tier
costs `10 × (0.5 + 0.75)` = **12.5 credits**. Use jobs unless you need the answer
inside a live voice turn.

Realistic budget against ~11,000 credits:
- **One passport photo** (1 page, ~800 chars out): parse ≈ 1.4 + extract ≈ 0.8 → **~2.2 credits**.
  That's roughly **5,000 passport reads**. You will not run out on this path.
- **A 10-page PDF itinerary**: ~12.5–25 credits depending on tier. Still ~500 runs.

So don't over-engineer for credit thrift — but *do* log spend from every response,
because a retry loop over a large PDF is the one way to burn it. On **v2 read
`metadata.billing.total_credits`** (`metadata.billing` also carries `service_tier`).
The `credit_usage` field is **v1-only**.

Credits are only charged on HTTP 200/206 — **failed jobs cost nothing.**

## Rate limits & hard size limits

Rate limits are **page-throughput based, not QPS**, and the actual numbers aren't
published — the pricing table just names tiers (Explore = "Base", Team = "Enhanced",
Enterprise = "Custom"). Limits apply at the *organization* level, and hourly limits
are distributed per minute.

Async jobs do **not** get a higher rate limit for Parse: *"Both service tiers share
the same hourly limit; the tier affects turnaround time and credit consumption only."*
**Extract Jobs is the exception** — submissions are always accepted (HTTP 202), never
rate-limited, paced internally, with no input size cap.

Hard limits that *are* published, and will reject your request outright:

| | Parse v2 (sync) | Parse Jobs v2 |
|---|---|---|
| Max document size | **50 MiB** | 1 GiB (PDF), 50 MiB (images) |
| Max pages per request | **100 per PDF** (an image = 1 page) | **6,000 per PDF** |

Extract v2 input size: **no limit.**

> **Concurrency:** the docs *recommend* fanning out with a client-side limiter —
> `aiolimiter` in Python, `p-limit` in TS — alongside `AsyncLandingAIADE`. So
> parallelism is fine; just bound it and handle 429s.

## Quickstart

### Python

```bash
pip install landingai-ade
export VISION_AGENT_API_KEY=<your-api-key>
```

> The env var must be **exactly `VISION_AGENT_API_KEY`** (legacy name from LandingAI's
> VisionAgent product). No `LANDINGAI_API_KEY` / `ADE_API_KEY` alias exists.

This is the shape the **docs** show — note methods are top-level (`client.parse`),
and Pydantic models go through a `pydantic_to_json_schema` helper rather than
straight into `schema=`:

```python
from pathlib import Path
from pydantic import BaseModel, Field
from landingai_ade import LandingAIADE
from landingai_ade.lib import pydantic_to_json_schema

class BoardingPass(BaseModel):
    passenger_name: str = Field(description="Passenger full name as printed")
    record_locator: str = Field(description="6-character PNR / booking reference")
    flight_number: str = Field(description="Marketing flight number, e.g. AA1234")
    departure_airport: str = Field(description="IATA code of origin")
    seat: str | None = Field(description="Seat assignment if present")

client = LandingAIADE()  # reads VISION_AGENT_API_KEY

parsed = client.parse(document=Path("boarding-pass.pdf"), model="dpt-2-latest")
result = client.extract(
    schema=pydantic_to_json_schema(BoardingPass),   # or json.dumps(schema_dict)
    markdown=parsed.markdown,
    model="extract-latest",
)
print(result.extraction)
```

**Field `description`s are the prompt.** Vague description = vague extraction. That's
where to spend your effort, not on the code.

### ⚠️ Unresolved: does the SDK expose a `.v2` namespace?

The two authoritative sources disagree, and I have not run either:

- **docs.landing.ai** shows `client.parse(...)` / `client.extract(...)` and
  `client.parse_jobs.create/get/list`. Every documented Python example targets
  `model="dpt-2-latest"` — **the docs contain no Python or TS example for v2/DPT-3
  at all.** The dpt3 quickstart is curl-only.
- **The `ade-python` GitHub README** shows `client.v2.parse(...)` /
  `client.v2.extract(...)` and `client.v2.parse_jobs`.

Most likely the SDK added a `.v2` namespace for DPT-3 and the docs site lags. **Resolve
it empirically in ten seconds** before writing real code:

```bash
python3 -c "from landingai_ade import LandingAIADE; c=LandingAIADE(apikey='x'); print([a for a in dir(c) if not a.startswith('_')])"
```

If `v2` is in that list, use `client.v2.*` for DPT-3. If not, use `client.*` and pass
the v2 model string. Until then, **curl against `/v2/parse` is the only path I can
vouch for** — it's confirmed by the OpenAPI spec in `docs/`.

Also real: `AsyncLandingAIADE` (async mirror), `save_to=` (on `parse`, `extract`,
`split`). The `wait` method on jobs and an `extract_jobs` SDK namespace appear in the
GitHub README but not the docs — same caveat.

### TypeScript

```bash
npm install landingai-ade
```

Same `parse()` / `extract()` shape, async/await. Same v2-namespace uncertainty.

### REST

**Current (v2 / DPT-3)** — note the host is `api.ade.landing.ai`, not `api.va.landing.ai`:

```bash
curl -X POST 'https://api.ade.landing.ai/v2/parse' \
  -H 'Authorization: Bearer YOUR_API_KEY' \
  -F 'document_url=https://docs.landing.ai/examples/kyc-form.pdf'
```

Returns `markdown`, `structure` (pages → blocks → table cells, each with its own
grounding), and `metadata`.

**Model strings** — Parse and Extract have separate model families:

| | Values |
|---|---|
| Parse v2 | `dpt-3-pro-latest` *(default)*, `dpt-3-pro`, dated snapshots e.g. `dpt-3-pro-20260710` |
| Extract v2 | `extract-latest` *(default)*, `extract`, `extract-20260710` |

`extract-20250930` and `extract-20251024` are deprecated and now **error**.

Useful v2 options worth knowing: `options.pages` (1-indexed page selection — parse
only page 2 of the passport instead of the whole scan), `options.inline_markdown`,
`options.blocks.table.format`, `options.strict` on Extract, and `output_save_url` on
Parse Jobs.

Inputs can be a local file upload **or** a `document_url` — the URL path is handy
if the user's document already lives in S3/GCS or a public link.

**Supported inputs on v2: PDFs and images ONLY** — PDF, JPEG/JPG, PNG, GIF, BMP,
TIFF/TIF, WEBP. (The Playground accepts only PDF/JPEG/JPG/PNG.) Office formats are
*not* supported — convert to PDF, or fall back to Parse v1. Password-protected files
return **HTTP 422**; decrypt first, or use v1, which accepts a document password.

## Version note ⚠️ — read this before writing code

Two generations are live and the docs are split across `/ade/` (v1) and `/dpt3/` (v2).
**Build on v2.** The differences are breaking, not cosmetic:

| | v1 (DPT-2) | v2 (DPT-3) |
|---|---|---|
| Endpoint | `api.va.landing.ai/v1/ade/parse` | `api.ade.landing.ai/v2/parse` |
| Model string | `dpt-2-latest` | `dpt-3-pro-latest` |
| Python pkg | `agentic-doc` *(deprecated 31 Mar 2026)* | `landingai-ade` |
| Parsed units | flat `chunks` array | hierarchical `structure` tree of **blocks** |
| Grounding | separate top-level map | self-contained per block, + `atomic_grounding` (line-level) |
| Page index | 0-indexed | **1-indexed** |
| Box coords | `left/top/right/bottom` | **`xmin/ymin/xmax/ymax`** |
| Figures | custom `<:: ::>` syntax | HTML `<figure type="CHART">` |
| File types | PDFs, images, Office, spreadsheets | **PDFs + images only** |
| `confidence` | present | **removed** |

LandingAI calls v2 "a complete rethink of document parsing for the era of AI agents"
— agent-first, with semantic block IDs and Markdown range offsets for source mapping.

To be precise about what's deprecated: the **legacy** `v1/tools/agentic-document-analysis`
endpoint, the `agentic-doc` library, and the DPT-1 model were deprecated **31 March
2026** — already past. But the current **ADE v1 API (`/v1/ade/parse`, DPT-2) is still
supported**, and is the documented fallback for Office formats, password-protected
files, and the `classify`/`section`/`split` operations v2 doesn't have.

### 🚨 v2 changed again on 17 July 2026 — yesterday

A breaking change landed one day before the hackathon: the separate top-level
`grounding` field is gone, Extract gained `warnings` and `schema_violation_error`,
sync partial success now returns **HTTP 206**, and errors use a unified
`{"code","message"}` shape with 422 for validation failures. **Any v2 snippet written
before 17 July is stale** — including most of what a search engine or an LLM will
hand you. The mirrored `docs/` in this folder was fetched 18 July, so it's current.

### 🚨 `confidence` is gone in v2

v1 returned `confidence` and `low_confidence_spans`. **v2 removes both.** If you want
a "I'm not sure, let me confirm that with you" behavior in the voice agent, you have
to build it yourself — e.g. re-extract and compare, validate against a checksum
(passport MRZ has one), or cross-check the field against Sabre data. Do not design a
demo that promises a confidence number the API no longer returns.

Docs: https://docs.landing.ai/dpt3/overview · [migration guide](https://docs.landing.ai/dpt3/migration-guide) · SDK: https://github.com/landing-ai/ade-python

## Where this fits "The Complete Trip"

The voice agent (Vocal Bridge) + booking (Sabre) + payment (PayPal) leaves an
obvious gap: **the traveler's paper**. ADE fills it. Ideas that use it non-trivially:

- **Passport / ID capture** — user photographs their passport, ADE extracts
  surname/given names/DOB/nationality/document number/expiry, which prefills the
  Sabre passenger record instead of spelling it out over voice. Voice is *terrible*
  at alphanumerics; this is the strongest use case.
- **Existing itinerary ingest** — user forwards a PDF confirmation from another
  airline/hotel; parse it, extract flight numbers, dates, PNR, and build the trip
  context so the agent can say "I see you land at 6pm, want a hotel near LAX?"
- **Expense reconciliation** — hotel folios and receipts → structured line items →
  PayPal reimbursement or split.
- **Visa / entry-requirement docs** — parse dense government PDFs into a retrievable
  chunk store, then let the voice agent answer "do I need a visa for Brazil?" **with
  a citation** (page + bounding box). The grounding is what makes this defensible
  rather than a hallucination machine.

Judge-facing framing: **grounding** means the agent can show its work — highlight the
exact box on page 2 of the passport it read the number from, rather than asserting a
value. On v2, lean the pitch on *visual* traceability (bounding boxes, `atomic_grounding`
down to the line), **not** on a confidence number — v2 removed `confidence`. A UI that
draws the box over the user's uploaded photo while the voice agent reads the value back
is the demo-able version of this, and it's cheap to build.

## Practical gotchas

- Env var is `VISION_AGENT_API_KEY`, not what you'd guess.
- **Don't mix v1 and v2.** Different host, different endpoint, different response
  shape. Half the blog posts and LLM-generated snippets you'll find are v1.
- **No `confidence` field in v2** — build your own uncertainty signal if you need one.
- **v2 takes PDFs and images only.** A user forwarding a `.docx` confirmation will
  fail — convert to PDF first, or route to v1.
- Page numbers are 1-indexed and boxes are `xmin/ymin/xmax/ymax` in v2. If you're
  drawing overlays and they're off by a page or transposed, this is why.
- **Sync parse hard-rejects >100 pages or >50 MiB** — it's an error, not a timeout.
  Use Parse Jobs for anything bigger (up to 6,000 pages / 1 GiB).
- Parallelism is fine — the docs recommend `aiolimiter` (Py) / `p-limit` (TS) with
  `AsyncLandingAIADE`. Bound it and handle 429s; don't assume a fixed QPS.
- Async jobs on standard tier cost **half** what sync costs. Default to jobs.
- Log `metadata.billing.total_credits` per call from day one (**not** `credit_usage`,
  which is v1-only).
- Failed calls cost nothing — but don't retry in a tight loop anyway.
- Field `description`s are the prompt. Spend your effort there, not on the code.
- Photos from phones (skew, glare, shadow) are the realistic input for a travel
  demo — test with an actual phone photo, not a clean scan, before demo day.

## Sources

- [LandingAI — homepage](https://landing.ai/)
- **[ADE docs — DPT-3 / v2 overview](https://docs.landing.ai/dpt3/overview)** ← current
- [DPT-3 quickstart](https://docs.landing.ai/dpt3/quickstart) · [migration guide](https://docs.landing.ai/dpt3/migration-guide) · [v2 credit consumption](https://docs.landing.ai/dpt3/credit-consumption)
- [ADE docs — v1 overview (legacy)](https://docs.landing.ai/ade/ade-overview)
- [ADE docs — pricing & billing](https://docs.landing.ai/ade/ade-pricing)
- [ade-python SDK (current)](https://github.com/landing-ai/ade-python)
- [agentic-doc (legacy, do not use)](https://github.com/landing-ai/agentic-doc)
- [ADE docs — build with AI agents (skills/plugin)](https://docs.landing.ai/ade/build-with-ai-agents)
- [DeepLearning.AI — Document AI: From OCR to Agentic Doc Extraction](https://www.deeplearning.ai/courses/document-ai-from-ocr-to-agentic-doc-extraction)
- `../Kickoff _ Instructions for Hackathon.pdf`, p.5 (LandingAI section)
- **`docs/llms-full.txt`** — the authoritative source; every factual claim above was
  verified against it on 2026-07-18. Where this README and `docs/` disagree, `docs/` wins.
- [Towards AI — LandingAI's DPT-2 in 2026](https://pub.towardsai.net/landingais-dpt-2-in-2026-why-agentic-document-extraction-finally-makes-sense-629a5115b80f)
