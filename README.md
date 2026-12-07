## Team

Four-person team project: Akram Ehab Abdelhakam, Youssef Magdy, Ahmed Abdelfattah and Soliman Alamary.

My part was the retrieval pipeline, and I produced the team's presentation and report.

---

# QuantRAG

QuantRAG answers questions about quantitative finance from a curated
knowledge base and cites the passages the answer was built from. Retrieval and
answering live in one pipeline, `quantrag.service.RagService`, which two
transports share: an MCP server exposing the tools `ask_quant_question` and
`search_quant_kb`, and a FastAPI app exposing `POST /ask`, `POST /search` and
`GET /health`, with the MCP endpoint mounted at `/mcp`. When `QUANTRAG_API_KEYS`
is set, `/ask`, `/search` and `/mcp` require an `X-API-Key`.

Retrieval runs in three modes over the chunk corpus: BM25, vector search by
cosine similarity, and a hybrid that min-max normalises both candidate pools
and fuses them with one `alpha` weight. The BM25 side tokenises with an
awareness of mathematical notation, so symbols and expressions survive as
searchable tokens. Every result carries the chunk's title, section and source
URL, which is what the answer prompt uses to cite it.

Embeddings come either from OpenRouter's `/embeddings` API or from a
deterministic offline TF-IDF embedder. The repository ships a prebuilt index in
`data/index` (377 chunks, local TF-IDF, 6809 dimensions), so the service starts
without embedding anything.

The knowledge base is built offline by `quantrag.ingest` from two source CSVs
plus manually downloaded PDFs, recording a reason code for every source it
skips. Retrieval quality is scored by `scripts/evaluate_retrieval.py` against
ground truth derived from per-query content rules, never from retriever output.

`Dockerfile` builds a two-stage image containing the prebuilt index and runs the
REST app as a non-root user.

---

## Architecture

Both transports are thin: they parse the request and hand it to the same
`RagService`, so `/ask` and `ask_quant_question` cannot drift apart.

```
MCP client  --stdio / streamable-http-->  quantrag.server  --+
                                                             +--> quantrag.service.RagService
HTTP client ---------X-API-Key-------->  quantrag.api     --+          |
                                                                       +--> quantrag.hybrid_retriever --> data/index
                                                                       +--> quantrag.rag --> quantrag.providers --> OpenRouter
```

| Module | Responsibility |
|---|---|
| `src/quantrag/config.py` | Environment variables and `.env` into validated, frozen settings for retrieval, answering and auth. |
| `src/quantrag/service.py` | `RagService`: picks the retrieval mode, fuses the candidate pools, builds the prompt and returns the answer with its sources. |
| `src/quantrag/server.py` | FastMCP server with the two tools; stdio by default, `--transport streamable-http` for HTTP. |
| `src/quantrag/api.py` | FastAPI app: `/health`, `/ask`, `/search`, the MCP app mounted at `/mcp`, and `X-API-Key` validation. |
| `src/quantrag/hybrid_retriever.py` | Vector, BM25 and hybrid search over the chunk corpus, with metadata filters and deterministic ordering. |
| `src/quantrag/bm25.py` | BM25 index and scoring. |
| `src/quantrag/retriever.py` | `Chunk`, `InMemoryVectorStore`, cosine search, `chunks.jsonl` loading. |
| `src/quantrag/embeddings.py` | OpenRouter `/embeddings` client. |
| `src/quantrag/local_embeddings.py` | Offline TF-IDF embedder, selected only by name. |
| `src/quantrag/index_build.py` | Builds `data/index` from a `chunks.jsonl`. |
| `src/quantrag/rag.py` | Prompt construction, grounding and citation mapping. |
| `src/quantrag/context.py` | The `title / section` header prepended to a chunk at index time. |
| `src/quantrag/formula.py` | Formula-aware tokenisation and normalisation. |
| `src/quantrag/evaluation.py` | Relevance rules, ground-truth derivation and ranking metrics. |
| `src/quantrag/providers/` | LLM provider interface and factory. |
| `src/quantrag/openrouter.py`, `src/quantrag/errors.py` | HTTP client; error hierarchy plus `redact()` so credentials never reach a message. |
| `src/quantrag/ingest/` | Offline ingestion: sources, fetch, extract, chunking, reports. |

The retrieval layer only depends on small protocols (an embedder, a chat
completer), so either side can be swapped or mocked without touching the
service. That is what keeps the test suite offline.

## Knowledge-base ingestion (offline)

The ingestion pipeline is separate from the server runtime (`server.py` never
imports it). It turns the source CSVs into `data/chunks.jsonl`.

```bash
# install the optional heavy dependencies (pypdf, trafilatura, tiktoken, ...)
uv sync --extra ingest

# preview selection without any network access
uv run python -m quantrag.ingest --dry-run --profile core
uv run python -m quantrag.ingest --dry-run --profile all

# real run (respects robots.txt, caches downloads under data/raw/)
uv run python -m quantrag.ingest --profile core --max-tier 1 --limit 10
```

Key flags: `--profile {core,all}` (default `core`: tier <= 2 or a core
finance category), `--max-tier N`, `--limit N`, `--only-category TEXT`,
`--include-unreviewed`, `--target-tokens`, `--max-tokens` (hard cap, default
900), `--manual-csv`, `--manual-dir`.

Outputs: `data/chunks.jsonl`, `data/ingest_report.json`,
`data/ingest_report.csv`. A `--dry-run` writes
`data/ingest_report.dryrun.json` / `.dryrun.csv` instead, so previewing a
profile never overwrites the artifacts of the last real run. The report records a reason code for every skipped
or failed source (`not_extractable`, `access_blocked`,
`unsupported_resource_type`, `unsupported_content_type`, `needs_review`,
`needs_manual_review`, `landing_or_marketing`, `outside_core_profile`,
`duplicate_url`, `not_found`, `thin_page`, `empty_extraction`, `http_*`,
`robots_disallowed`, `extract_error: ...`, `manual_file_missing`).

### Manually downloaded sources

Some sources block crawlers via `robots.txt`. Download those by hand and list
them in `data/manual_sources.csv`:

```csv
title,url,category,file,priority_tier
Black-Scholes Notes,https://www.columbia.edu/~ks20/6712-14/6712-14-Notes-B-Scholes.pdf,Black–Scholes and Option Pricing,6712-14-Notes-B-Scholes.pdf,1
```

`file` is resolved relative to `data/manual/`. Manual files go through the
same extract/chunk path and are cited by their original `url`; no network
request is made for them. The manual directory is git-ignored except for its
README.

---

## Requirements

* Python >= 3.12
* [uv](https://docs.astral.sh/uv/) (recommended; a plain `pip` install works too)
* An OpenRouter API key and a model id that is available on your account

---

## Installation

```bash
# from the repository root

# with uv (creates .venv and installs the project in editable mode)
uv sync --extra dev

# or, with plain pip
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
```

---

## Configuration

Configuration comes from environment variables. For local development, put them
in a `.env` file (git-ignored) — copy the template:

```bash
cp .env.example .env
```

| Variable | Required | Default | Purpose |
|---|---|---|---|
| `OPENROUTER_API_KEY` | yes | — | OpenRouter API key, sent as `Authorization: Bearer …` |
| `OPENROUTER_MODEL` | yes | — | Model id, e.g. `openai/gpt-4o-mini` (never hardcoded) |
| `OPENROUTER_BASE_URL` | no | `https://openrouter.ai/api/v1` | API base URL (proxy/testing) |
| `OPENROUTER_TIMEOUT_SECONDS` | no | `60` | Per-request timeout |
| `OPENROUTER_MAX_TOKENS` | no | `1024` | Cap on the completion length; bounding it caps the credit reserved per request |
| `OPENROUTER_APP_NAME` | no | `QuantRAG` | Sent as `X-Title` |
| `OPENROUTER_APP_URL` | no | — | Sent as `HTTP-Referer` |

Real environment variables always take precedence over the `.env` file.

> `.env` is excluded by `.gitignore`; only `.env.example` (placeholders) is
> committed. API keys are never written to logs or error messages — upstream
> payloads are passed through `redact()` before being surfaced.

---

## Running the server

The server uses **stdio** transport, so it is normally launched by an MCP
client rather than by hand:

```bash
uv run quantrag            # console script
# or
uv run python -m quantrag  # module entry point
```

For a quick manual smoke test (the server waits for MCP messages on stdin):

```bash
OPENROUTER_API_KEY=sk-or-... OPENROUTER_MODEL=openai/gpt-4o-mini uv run quantrag
```

`stdout` is reserved for the MCP protocol; all diagnostics are written to
`stderr`.

---

## Connecting an MCP client

### Claude Desktop / Claude Code (stdio)

Add to your client configuration (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "quantrag": {
      "command": "uv",
      "args": [
        "--directory", "/path/to/quantrag-rag",
        "run", "quantrag"
      ],
      "env": {
        "OPENROUTER_API_KEY": "sk-or-...",
        "OPENROUTER_MODEL": "openai/gpt-4o-mini"
      }
    }
  }
}
```

### Any MCP client (generic JSON)

```json
{
  "mcpServers": {
    "quantrag": {
      "command": "/path/to/quantrag-rag/.venv/bin/python",
      "args": ["-m", "quantrag"],
      "env": {
        "OPENROUTER_API_KEY": "sk-or-...",
        "OPENROUTER_MODEL": "openai/gpt-4o-mini"
      }
    }
  }
}
```

After connecting, the client can:

1. discover the tool — `tools/list` returns `ask_quant_question` with schema
   `{ "question": { "type": "string" } }`;
2. call it — `tools/call` with `{"question": "How do I compute a rolling Sharpe ratio?"}`
   returns the model's text answer.

`tests/test_integration_stdio.py` performs exactly this handshake against a
local mock OpenRouter, so the flow is verified offline.

---

## Tests, linting and type checks

The whole suite is offline and credential-free by default:

```bash
uv run pytest -q            # full suite (includes an end-to-end stdio MCP test)
uv run ruff check .         # lint
uv run ruff format --check .
uvx pyright                 # type check (pyright is run through uvx, not installed in .venv)
```

Optional live smoke test against the real OpenRouter API — never run by
default, and skipped unless explicitly enabled *and* credentials are present:

```bash
QUANTRAG_SMOKE=1 uv run pytest -m smoke -q
```

It reads the same `.env` as the server. Two account-side conditions make it
skip or fail even though the code is fine:

* **Free models** (`…:free`) are limited to 50 requests/day on a free-tier
  account; once exhausted the API answers `429` until the daily reset at
  00:00 UTC.
* **Paid models** reserve credit against `max_tokens`. With a near-empty
  balance OpenRouter answers `402`; keep `OPENROUTER_MAX_TOKENS` low.

What each layer covers:

| Area | File |
|---|---|
| Environment / `.env` configuration | `tests/test_config.py` |
| Error classes and credential redaction | `tests/test_errors.py` |
| OpenRouter HTTP client (mocked) | `tests/test_openrouter.py` |
| MCP tool handler (mocked backend) | `tests/test_server.py` |
| MCP protocol over stdio (real subprocess, mock backend) | `tests/test_integration_stdio.py` |
| Live OpenRouter round-trip (opt-in) | `tests/test_smoke_openrouter.py` |

The suite covers configuration validation, request construction (model id,
auth header, payload), and every failure mode: 401/403, 429 (with
`Retry-After`, including a non-numeric header), 4xx/5xx, timeouts, connection
errors, malformed JSON, missing `choices`, missing `content`, and credential
redaction in both exceptions and log records. The stdio tests additionally
assert that every line the server writes to stdout is a valid JSON-RPC
message and that the API key never appears on stdout or stderr.

---

## Project layout

```
quantrag-rag/
├── .env.example               # placeholder configuration
├── Dockerfile                 # two-stage image: REST + MCP, prebuilt index
├── pyproject.toml
├── README.md
├── RETRIEVER_HANDOFF.md
├── data/
│   ├── quant_finance_kb_cleaned.csv      # source list
│   ├── quant_finance_50_new_sources.csv
│   ├── manual_sources.csv
│   ├── manual/README.md
│   └── index/                 # manifest, chunks, vectors, embedder
├── docs/
│   ├── corpus.md
│   └── phase1_audit.md
├── scripts/
│   ├── build_ground_truth.py
│   ├── evaluate_retrieval.py
│   └── try_rag.py
├── src/quantrag/
│   ├── api.py                 # FastAPI app
│   ├── server.py              # MCP server
│   ├── service.py             # shared retrieval + answering pipeline
│   ├── rag.py                 # prompt, grounding, citations
│   ├── hybrid_retriever.py    # vector + BM25 + hybrid
│   ├── bm25.py
│   ├── retriever.py
│   ├── embeddings.py
│   ├── local_embeddings.py
│   ├── index_build.py
│   ├── context.py
│   ├── formula.py
│   ├── evaluation.py
│   ├── config.py
│   ├── errors.py
│   ├── openrouter.py
│   ├── providers/
│   └── ingest/
└── tests/
```

## Limitations

* The index committed here was built with the offline TF-IDF embedder, not a
  neural one. It is a working baseline, not the best retrieval this corpus can
  give; rebuilding with `--embedder openrouter` needs an OpenRouter key and
  costs embedding calls.
* No streaming, tool-calling or multi-turn conversation state in the upstream
  request.
* The model id must exist on your OpenRouter account. This project does not
  provision or assume a particular model.
* The upstream request has a single system prompt; prompt versioning is not
  implemented.
* Authentication is a static list of keys in `QUANTRAG_API_KEYS`. There are no
  per-user accounts, quotas or rotation.
* Licences of the crawled sources have not been checked, so the corpus is
  treated as a build artefact rather than something redistributed (see
  `docs/corpus.md`).
