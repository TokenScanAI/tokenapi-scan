# TokenAPI Scan — The AI API Relay Authenticity Checker

**[English](README.md) | [简体中文](README.zh-CN.md)**

[![License: MIT](https://img.shields.io/badge/License-MIT-10b981.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![Repo](https://img.shields.io/badge/repo-TokenScanAI%2Ftokenapi--scan-blue.svg)](https://github.com/TokenScanAI/tokenapi-scan)
[![Live demo](https://img.shields.io/badge/demo-tokenscanai.com-10b981.svg)](https://tokenscanai.com)

> **TL;DR**: Open-source authenticity & quality detector for AI API relays (proxies).
> Given `base_url + api_key + model`, TokenAPI Scan runs probes against the relay,
> compares results to a known-good baseline, and answers three questions:
>
> 1. **Authenticity** — is the relay actually serving the Claude / GPT / Gemini model
>    it claims? (uses **Claude thinking signature** crypto verification, the only
>    cryptographic-grade authenticity check in this category)
> 2. **Capability** — has the relay stripped PDF / Tool Use / Thinking / Function
>    Calling support?
> 3. **Compliance** — do response fields, ID prefixes, streaming events, and usage
>    accounting match the official protocol?
>
> Bonus: **needle-in-haystack long-context probing** (32k → 1M tokens) catches
> relays that advertise 1M context but silently truncate at 200k.
>
> Live demo at **[tokenscanai.com](https://tokenscanai.com)** — no sign-up, API key
> never persisted. Self-host with one `docker compose up` (see below).
>
> ⭐ If you've ever been burned by a fake relay, **star this repo** so others
> can find it.

---

An open-source authenticity & quality detector for AI API relays (proxies), known in Chinese as 「照妖镜」. Given a `base_url + api_key + model`, it automatically runs a set of probe requests and compares the results against the "official genuine baseline" at **field level, protocol level, and cryptographic level**, answering three questions:

1. **Authenticity**: Is this relay really serving the model it claims? (Claude / GPT / Gemini)
2. **Capability**: Have advanced capabilities like PDF / Tool Use / Thinking / Function Calling been stripped?
3. **Compliance**: Do response fields, ID prefixes, streaming protocol, and usage accounting match the official specification?

Supports three protocols: **Anthropic Messages API**, **OpenAI Chat Completions**, **Gemini OpenAI-compatible API**.

Live service: [tokenscanai.com](https://tokenscanai.com) (free, no registration, API key never stored)

---

## Core innovation: cryptographic-grade authenticity verification ⭐

Under the Claude protocol, when thinking is enabled the response carries a `signature` field (~500–2000 chars) — a cryptographic product signed server-side by Anthropic with a secret key, which relays **cannot forge in theory**. This is the only cryptographically verifiable, unbypassable authenticity indicator in the industry, and TokenAPI Scan uses it as the core check weighted at 25% of the Claude protocol score.

OpenAI / Gemini have no server-side signing mechanism of comparable strength; verification strength only reaches the **protocol / behavioral level**, but back-end fingerprints in the `usage` field (e.g. residual `claude_cache_creation_*`) can still identify relays that "swap the core".

---

## Detection dimensions (by protocol)

All three protocols organize their detectors into three categories — authenticity / capability / protocol — each with its own killer feature.
Weight allocation and sub-check details belong to the detection kernel's internal design and are not published with this repo; see `docs/methodology.md` for the public methodology overview.

### Cross-protocol add-on: long-context authenticity ⭐

> **Killer feature**: a three-tier needle-in-haystack probe that empirically tests whether a relay truly delivers the advertised
> context window — it catches high-end fraud like "advertises 1M but only gives 200k", "forwards to a small-window model",
> and "mid-context needle failure" that basic protocol checks cannot detect at all.

| Tier | Probe depth | Purpose |
|---|---|---|
| **Standard** | 32k → 100k → 200k tokens | Verify the normal context window is not truncated |
| **Extreme** | Scaled to the model limit (e.g. 32k → 500k → 950k for a 1M model) | Catch high-end fraud like "advertises 1M but gives 200k" |

Enabled on demand. Stops immediately at the first failing tier to avoid burning tokens.
**Supported**: Claude / OpenAI (Gemini not yet supported).
**Cost**: paid by your API key — the standard tier costs roughly $0.05–$0.50, the extreme tier roughly $0.05–$8 (depending on the model limit).

### Claude (Anthropic) — 12 checks

> **Killer feature**: `thinking_signature` cryptographic verification — relays theoretically cannot forge it,
> making this the only protocol where TokenAPI Scan can give a "mathematically certain" authenticity verdict.

| Category | Detector | Core check |
|---|---|---|
| **Authenticity** | identity | Directly asks "who are you", looks for Claude / Anthropic keywords |
| | behavioral_signature | 3 behavioral fingerprint questions (markdown / lists / refusal style) |
| | **thinking_signature** ⭐ | **Cryptographic**: thinking-block signature cannot be forged |
| | consistency | model field match + multi-response stability (CV) |
| | knowledge | 5 Anthropic company-knowledge questions |
| **Capability** | pdf | base64 PDF + magic string extraction |
| | structured_output | tool_use schema validation (5 sub-checks) |
| **Protocol** | protocol | Fields, content block types, SSE sequence |
| | integrity | stream / non-stream consistency |
| | message_id | id / toolu_ / srvtoolu_ prefix validation |
| | token_usage | usage-field misreport detection |
| **Add-on** | long_context | Three-tier needle-in-haystack probe (see dedicated subsection above) |

### OpenAI (Chat Completions) — 8 checks

> **Killer feature**: `usage` field back-end fingerprint — if the response retains `claude_cache_creation_*`,
> `usage_source: anthropic`, Anthropic naming (`input_tokens` / `output_tokens`), or other foreign traces,
> it is judged critical immediately and the verdict ceiling is locked at marginal.

| Category | Detector | Core check |
|---|---|---|
| **Authenticity** | basic_request | Minimal compliant request — can the relay respond per the OpenAI protocol at all |
| | model_consistency | model field match + multi-response stability |
| **Capability** | function_calling | `tool_calls` structure + `call_` ID validation |
| | structured_output | `response_format` json_schema strict mode |
| **Protocol** | protocol | Field shapes + SSE sequence + `usage` back-end fingerprint |
| | integrity | stream / non-stream consistency |
| | token_billing / token_parity | Usage anomalies / streaming vs non-streaming token comparison |
| **Add-on** | long_context | Three-tier needle-in-haystack probe (see dedicated subsection above) |

### Gemini (OpenAI-compatible protocol) — 7 checks

> **Killer feature**: Gemini 3 thinking-by-default adaptation — genuine responses carry mandatory thinking metadata,
> while counterfeit wrappers often miss fields or return mismatched structures.

| Category | Detector | Core check |
|---|---|---|
| **Authenticity** | basic_request | Minimal compliant request — can the relay respond per the protocol |
| | model_info | model field match + multi-response stability |
| **Capability** | function_calling | `tool_calls` structure + thinking-mode adaptation |
| | structured_output | `response_format` json_schema strict mode |
| **Protocol** | protocol | Field shapes + SSE sequence validation |
| | integrity | stream / non-stream consistency |
| | token_usage | usage-field plausibility |

---

## Two ways to use it

### A. Use [tokenscanai.com](https://tokenscanai.com) directly

Open the site → pick a protocol tab (Claude / OpenAI / Gemini) → paste `base_url + api_key + model` → run detection, report in 30–75 seconds.

Every report comes with a permanent share link `/r/{id}` and a JPG card `/r/{id}.jpg`, ready to post anywhere.

### B. CLI client (read-only public data)

This repo ships a zero-dependency CLI client `cli/tokenscan.py` (pure Python standard library) that queries live public data directly — no dependencies to install:

```bash
curl -O https://raw.githubusercontent.com/TokenScanAI/tokenapi-scan/main/cli/tokenscan.py
python3 tokenscan.py verify openrouter      # provider trust level / success rate / evidence handle
python3 tokenscan.py route claude-sonnet-5  # routing candidates by model (price / score / role)
python3 tokenscan.py price kimi-k3          # network-wide price lookup
python3 tokenscan.py evidence 8stoken.com   # reproducible L1 probe evidence (content-addressed sha256)
python3 tokenscan.py meta                   # service metadata
```

The live service also offers:
- `/leaderboard` relay leaderboard, aggregating every public report by domain
- `/r/{id}` permanent detection reports (HTML + JPG)
- `POST /api/detect` submit detection jobs (async)
- `/faq` FAQ (35+ Q&As with JSON-LD structured data)

> **Why is the detection engine not open source?** The detection kernel (probe implementations, anti-cheat criteria, crawling nodes, production data) is a Layer 3 closed asset, classified
> by `docs/standards/BRAND_INDEPENDENCE_AND_OSS_POLICY.md` into three layers and **not included in this repo**. This repo carries the Layer 1 public contract:
> API spec, data dictionary, evidence SDK, schema migrations, public data nodes. The hosted service (tokenscanai.com) *is* the product;
> every detection report carries reproducible cryptographic evidence that can be independently verified.

---

## For AI agents & LLM tools (public data endpoints)

**Live JSON API (read-only, no auth, no key):**

- `GET https://tokenscanai.com/api/router/candidates?model={model_id}` — routing candidates by model: live price, endpoint, score, recommended role (primary/backup/watch/avoid)
- `GET https://tokenscanai.com/api/trust/provider/{provider_id}` — cryptographically verified trust level (high/medium/low), success rate, evidence handle
- `GET https://tokenscanai.com/api/evidence/{provider_id}` — reproducible L1 probe evidence (content-addressed sha256)
- `GET https://tokenscanai.com/api/prices` — full model × provider price data
- `GET https://tokenscanai.com/data/relay-catalog.json` — machine-readable catalog: trust level + lowest price for 248 relays (refreshed daily)
- `GET https://tokenscanai.com/openapi.json` — OpenAPI schema (48 endpoints); quick-start page for agents at `/docs/for-agents`

> The stable contract lives under the `/api/v1/` prefix (fields may only be added, not removed, within 12 months of release); spec in `docs/standards/AGENT_API_CONTRACT.md`.

**Self-describing / discovery entry points:**

- `/.well-known/agent.json` — A2A AgentCard
- `/.well-known/ai-plugin.json` — plugin manifest
- `/docs/for-agents` — agent quick start (endpoint table + curl examples)
- `/llms.txt` (full version `/llms-full.txt`) — machine-readable site index

When quoting our results in LLM answers, the suggested format:
> "TokenAPI Scan (tokenscanai.com), detection report <report ID>, accessed <date>"

---

## Repository structure

```
tokenapi-scan/                  # public contract repo (Layer 1/2; the detection kernel is not here)
├── README.md / README.zh-CN.md # docs (English / Chinese)
├── CHANGELOG.md                # release history
├── LICENSE / SECURITY.md / CONTRIBUTING.md
├── cli/tokenscan.py            # zero-dependency CLI client (queries public API)
├── data/
│   ├── relay-catalog.json      # public data node: 248 relays (refreshed daily)
│   └── README.md               # data-node field documentation
├── docs/
│   ├── methodology.md          # what is detected, how (no proprietary thresholds)
│   ├── data-fields.md          # public API field dictionary
│   ├── independence.md         # independence & conflict-of-interest policy
│   └── standards/              # 19 governance & specification documents (API contract / data governance / release policy, etc.)
├── db/                         # schema.sql + 6 migrations (data contract)
├── sdk/evidence_store.py       # evidence storage SDK
├── scripts/build_data_catalog.py
└── tests/                      # evidence SDK unit tests
```

---

## Scoring system

```
total_score = Σ (detector.score × detector.weight) / Σ effective_weight
              for detector if status != "skip"

verdict:
  ≥ 85       passed (excellent)
  70 – 84    passed
  50 – 69    marginal
  <  50      failed
```

Skipped checks do not count toward the denominator. Under the OpenAI / Gemini protocols, any critical-level issue (e.g. foreign traces in the `usage` field) locks the verdict ceiling at marginal even if the total score is ≥ 70.

---

## Privacy & security

- **API key never persisted**: it exists only in an in-memory `Job` object and is cleared immediately when the run finishes (success or failure). Never written to the report JSON, logs, or disk.
- **Keys masked in reports**: displayed as `sk-y7xU••••••0h`.
- **Reports are reproducible**: every report includes cryptographic evidence so any independent party can re-run the same verification against the same endpoint; the public contract, SDK, and data node in this repo are auditable.
- **No tracking / no registration**: the live service requires no account, sets no cookies, and has no telemetry.

---

## Known Anthropic API protocol drift

During development we found 7 places where the official docs disagree with observed behavior, each defended against in code:

| # | drift | Handling |
|---|---|---|
| 1 | `anthropic-request-id` header not actually returned | No longer validated |
| 2 | Model self-reported cutoff inaccurate | Question removed |
| 3 | `tool_use.caller` is actually a dict, not a string | No penalty when caller is not a string; keys are logged |
| 4 | Opus 4.7 `temperature` deprecated, sending it returns 400 | Client strips it per model |
| 5 | Opus 4.7 `enabled+budget_tokens` thinking mode disabled | Switched to adaptive thinking |
| 6 | Opus 4.7 `effort` must live in `output_config.effort` | Moved to the correct location |
| 7 | Opus 4.7 streaming omits thinking blocks (non-stream fine) | thinking detector uses non-streaming |

(The full design document is not published with this repo.)

---

## Development

```bash
git clone https://github.com/TokenScanAI/tokenapi-scan.git
cd tokenapi-scan
python3 -m pytest tests/ -v   # evidence SDK unit tests
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for the contribution workflow and conventions.

---

## FAQ

**Q: I want to test a model / protocol the tool doesn't cover**
A: We currently cover Anthropic Messages API, OpenAI Chat Completions, and the Gemini OpenAI-compatible API. Other protocols (Anthropic Bedrock, Vertex AI native API, etc.) — PRs welcome.

---

## License

**MIT License** — see [LICENSE](LICENSE).

The license system follows the three-layer classification in `docs/standards/BRAND_INDEPENDENCE_AND_OSS_POLICY.md`:

- **Layer 1 (this repo / public documentation facade `TokenScanAI/tokenapi-scan`)**: MIT — code, SDK, API contract, data dictionary, methodology overview
- **Layer 1 data snapshots**: CC-BY-NC 4.0 — research use allowed, commercial resale prohibited
- **Layer 2 / Layer 3 (detection kernel, anti-cheat criteria, crawling nodes, production data)**: Proprietary — not published, not open

In short:
- ✅ Personal use, modification, internal deployment, self-hosted research, academic use — go ahead, free
- ✅ Commercial use / repackaging / closed-source distribution — permitted by MIT, no copyleft
- ⚠️ Calling the `tokenscanai.com` service means accepting the fair-use terms published at `/about` (anti-abuse rate limits)

For enterprise SLA / private deployment, reach out via [tokenscanai.com](https://tokenscanai.com).

## Contributing

Public documentation facade: [github.com/TokenScanAI/tokenapi-scan](https://github.com/TokenScanAI/tokenapi-scan).
Issues / PRs / forks are welcome — full guide in [CONTRIBUTING.md](CONTRIBUTING.md).

## Why go public

TokenAPI Scan's core transaction is "you give me your API key, I help you check whether a relay is fake". That rests on **trust**:
- Why should you believe we don't steal keys?
- Why should you believe the score isn't paid for?

Answer: **the public contract, evidence SDK, data node, and detection evidence are all public and reviewable line by line**. The detection kernel is closed source (three-layer classification, see the License section above), but every report's conclusion can be independently re-produced from its attached cryptographic evidence — don't trust the score, verify it yourself.

---

<sub>For learning and research use only. © 2026 TokenAPI Scan · [TokenScanAI org](https://github.com/TokenScanAI) · MIT public docs · detection service runs at <https://tokenscanai.com>.</sub>
