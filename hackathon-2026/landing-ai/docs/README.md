# LandingAI docs — local mirror

Fetched 2026-07-18 from https://docs.landing.ai/

| File | What it is | Size |
|---|---|---|
| `llms.txt` | Index of every doc page with one-line descriptions + links | 17 KB |
| `llms-full.txt` | **Entire documentation site as one Markdown file** | 1.1 MB |
| `openapi-ade-v2.json` | OpenAPI spec, **v2 / DPT-3** — `https://api.ade.landing.ai` | 92 KB |
| `openapi-ade-v1.json` | OpenAPI spec, v1 / legacy — `https://api.va.landing.ai` | 100 KB |

## How to use these

`llms-full.txt` is 1.1 MB — **do not read it whole into a context window.** Grep it:

```bash
grep -n -A 30 "Credit Consumption" docs/llms-full.txt
grep -n -i -A 20 "rate limit" docs/llms-full.txt
```

Or point a subagent at it with a specific question. `llms.txt` is small enough to read
directly and is the fastest way to find *which* page answers a question — each entry
links to a `.md` version of the page you can fetch individually.

## Confirmed API surface (from the OpenAPI specs)

**v2 / DPT-3** — server `https://api.ade.landing.ai`

```
POST /v2/parse
POST /v2/parse/jobs
GET  /v2/parse/jobs/{job_id}
POST /v2/extract
POST /v2/extract/jobs
GET  /v2/extract/jobs/{job_id}
```

**v1 / legacy** — server `https://api.va.landing.ai`

```
POST /v1/ade/parse                    POST /v1/ade/split
POST /v1/ade/extract                  POST /v1/ade/section
POST /v1/ade/extract/jobs             POST /v1/ade/classify
GET  /v1/ade/extract/jobs/{job_id}    POST /v1/ade/parse/jobs
POST /v1/ade/extract/build-schema     GET  /v1/ade/parse/jobs/{job_id}
```

Note v1 has `classify`, `section`, `split`, and `build-schema`; **v2 has only parse and
extract**. If you need page classification or document splitting, that's a v1 call.

## Refresh

```bash
cd "$(dirname "$0")"
curl -sL https://docs.landing.ai/llms.txt              -o llms.txt
curl -sL https://docs.landing.ai/llms-full.txt         -o llms-full.txt
curl -sL https://docs.landing.ai/dpt3/openapi-adev2.json -o openapi-ade-v2.json
curl -sL https://docs.landing.ai/ade/va_openapi_ade2.json -o openapi-ade-v1.json
```

Any individual page is also fetchable as Markdown by appending `.md` to its URL —
e.g. https://docs.landing.ai/dpt3/parse-response.md
