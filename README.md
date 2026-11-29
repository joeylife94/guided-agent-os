# Guided Agent OS

[![PR Validation](https://github.com/joeylife94/guided-agent-os/actions/workflows/pr-validation.yml/badge.svg?branch=main)](https://github.com/joeylife94/guided-agent-os/actions/workflows/pr-validation.yml)
[![Firebat Container](https://github.com/joeylife94/guided-agent-os/actions/workflows/firebat-container.yml/badge.svg?branch=main)](https://github.com/joeylife94/guided-agent-os/actions/workflows/firebat-container.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Python 3.11](https://img.shields.io/badge/python-3.11-blue.svg)

**A controlled enterprise AI agent that grounds every answer in internal knowledge and never lets the LLM touch a tool directly.**

- **What it is:** a FastAPI + LangGraph agent with semantic RAG (ChromaDB, multilingual embeddings), a local-first LLM, a browser Operator Workspace, and a human-approval gate in front of every tool call.
- **Why it matters:** it shows how to put an LLM agent inside hard, testable control boundaries: deterministic tool planning, reviewer-bound approval, allowlisted read-only execution, and a persisted audit trail for every decision.
- **Status:** a deployable controlled-agent proof (Proof v1.0 frozen, destinations D1–D6 accepted), verified by CI and a fixed 22-case evaluation suite (22/22 PASS). It is not a production SaaS platform.

![Operator Workspace: the tool plan, exact execution inputs, and their SHA-256 digest are reviewed before an operator can approve read-only execution](docs/images/operator-workspace-approval.png)

<sub>Human approval gate in the Operator Workspace. Captured from a local run; see the note under [Demo walkthrough](#demo-walkthrough).</sub>

---

## Contents

- [Key capabilities](#key-capabilities)
- [Architecture](#architecture)
- [Quickstart](#quickstart)
- [Demo walkthrough](#demo-walkthrough)
- [Deployment architecture](#deployment-architecture)
- [API surface](#api-surface)
- [Testing and CI](#testing-and-ci)
- [Repository layout](#repository-layout)
- [Documentation](#documentation)
- [Governance and evidence](#governance-and-evidence)
- [License](#license)

---

## Key capabilities

| Capability | How it works |
|---|---|
| **Semantic RAG** | Markdown knowledge in `app/knowledge/` is chunked into three persistent ChromaDB collections (`domain_knowledge`, `agent_policy`, `tool_catalog`) with `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (384-dimensional). Korean and English queries are both verified. Each index records its embedding provider, model, and dimension, and retrieval refuses a mismatched index instead of returning wrong results. |
| **Grounded answers with citations** | Answers are built only from retrieved context and carry source citations, so a reviewer can check every claim against the knowledge base. |
| **Local-first LLM, no cloud inference cost** | Answer generation uses an optional local OpenAI-compatible endpoint such as Ollama. No cloud API key is used. When the endpoint is unavailable, the service stays healthy and returns the retrieved context and citations (retrieval-only fallback) instead of inventing an answer. |
| **Rule-based routing and human approval** | Missing fields route to clarification questions. The template's `execution_profile` selects the intake-only or controlled path. A sensitive risk level or template policy, a request for internal system access, or insufficient context routes the run to human review. Approval is bound to a reviewer ID and to a SHA-256 digest of the exact execution inputs. |
| **Controlled read-only execution** | The LLM never invokes tools. After approval, the backend executor runs only registered, per-run-allowlisted, read-only tools with strict parameter contracts: `legacy_db_lookup` (`record_id`) and `policy_lookup` (`policy_id`). Both are deterministic repository-owned fixtures. |
| **Audit and evidence** | Every run and decision is persisted in SQLite with an append-only audit timeline and a deterministic evidence bundle (a SHA-256 integrity checksum, not a signature). |

Routing here is rule-based (validation, execution profile, risk and policy). There is no cost-based or model-selection router.

---

## Architecture

```mermaid
flowchart TD
    UI["Browser Operator Workspace"] --> API["FastAPI"]
    API --> V

    subgraph WF["LangGraph controlled workflow"]
        V["Validate required fields"] -->|missing| C["Clarification questions"]
        V -->|complete| N["Normalize input"]
        N -->|intake-only profile| I["Validated intake"]
        N -->|controlled profile| R["Semantic RAG retrieval"]
        R --> G["Grounded answer + citations"]
        G --> P["Deterministic tool plan"]
        P --> K{"Risk / policy check"}
    end

    R <--> CH[("ChromaDB<br/>domain_knowledge · agent_policy · tool_catalog")]
    G -. optional .-> LLM["Local OpenAI-compatible LLM<br/>(unavailable → retrieval-only)"]
    K -->|not required| DONE["Completed"]
    K -->|approval required| H["Human approval<br/>reviewer ID + input digest"]
    H -->|reject| RJ["Rejected: nothing executes"]
    H -->|approve| X["Tool registry + per-run read-only allowlist"]
    X --> T1["legacy_db_lookup"]
    X --> T2["policy_lookup"]
    API --> DB[("SQLite<br/>AgentRun + append-only RunAuditEvent")]
```

Design rules:

- The LLM does **not** invoke tools. Execution happens only in the backend executor, after approval and allowlist and parameter checks.
- The workflow is template-driven: three templates are registered (`controlled_rag_agent`, `public_enterprise_ai`, `freelance`), and capability selection comes from each template's `execution_profile`, not from its name. Unknown profiles fail closed.
- Reject, no approval, an unregistered tool, a per-run unauthorized tool, invalid parameters, or a changed execution-input digest all block execution.

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for components and boundaries.

---

## Quickstart

Both paths work without an LLM: the service runs in retrieval-only mode until a local model endpoint is reachable. The first start downloads the embedding model (about 0.5 GB) from Hugging Face.

### Option A: Docker Compose (recommended)

Requires Docker with the Compose plugin.

```bash
git clone https://github.com/joeylife94/guided-agent-os.git
cd guided-agent-os
cp .env.firebat.example .env.firebat
docker compose --env-file .env.firebat -f compose.firebat.yml up --build -d
curl http://127.0.0.1:8701/health
```

- Operator Workspace: <http://127.0.0.1:8701/>; API docs: <http://127.0.0.1:8701/docs>
- `/health` reports `healthy` once the database and all RAG collections are ready. On first start this can take a few minutes while the model downloads.
- Keep `--env-file .env.firebat` on every `docker compose` command. Without it, edits to `.env.firebat` (port, model endpoint) are silently replaced by the compose defaults.
- Stop with `docker compose --env-file .env.firebat -f compose.firebat.yml down`. The named volume `firebat-guided-agent-os-data` keeps SQLite, ChromaDB, and the model cache.

### Option B: Local Python

Requires Python 3.11 (the version used by CI and the container image).

```bash
git clone https://github.com/joeylife94/guided-agent-os.git
cd guided-agent-os
python3.11 -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate

# Optional: CPU-only PyTorch. The default PyPI wheel bundles CUDA libraries (a ~6 GB environment).
pip install torch --index-url https://download.pytorch.org/whl/cpu

pip install -r requirements.txt
cp .env.example .env
python -m scripts.bootstrap_firebat  # builds the RAG index in ./data/chroma
uvicorn app.main:app --port 8000
```

Open <http://127.0.0.1:8000/>. `/health` returns `503` until the RAG index exists; you can also rebuild it with `curl -X POST http://127.0.0.1:8000/api/rag/rebuild-index`.

### Optional: local LLM

Install [Ollama](https://ollama.com) and pull the default model:

```bash
ollama pull qwen2.5:7b-instruct
```

Local Python runs use `http://localhost:11434/v1` by default. The container uses `http://host.docker.internal:11434/v1`. On Linux, Ollama listens only on `127.0.0.1` by default, which containers cannot reach; start it with `OLLAMA_HOST=0.0.0.0:11434 ollama serve` (as the D3 CI workflow does) and keep port 11434 firewalled.

### Configuration

All settings are optional; the defaults are listed in [`.env.example`](.env.example) (local) and [`.env.firebat.example`](.env.firebat.example) (Docker). No cloud API key is required.

| Variable | Default (local) | Purpose |
|---|---|---|
| `DATABASE_URL` | `sqlite:///./agent_os.db` | Run and audit persistence |
| `RAG_EMBEDDING_PROVIDER` | `sentence_transformers` | Embedding provider |
| `RAG_EMBEDDING_MODEL` | `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` | Embedding model |
| `RAG_CHROMA_PATH` | `./data/chroma` | ChromaDB location |
| `RAG_REBUILD_ON_START` | `true` | Rebuild the index on every bootstrap |
| `LOCAL_LLM_BASE_URL` | `http://localhost:11434/v1` | OpenAI-compatible endpoint |
| `LOCAL_LLM_MODEL` | `qwen2.5:7b-instruct` | Local model name |
| `LOCAL_LLM_TIMEOUT` | `30` (Docker: `5`) | Seconds before falling back to retrieval-only |
| `APP_ENV` | `development` (Docker: `production`) | Outside production, CORS defaults to `*` |
| `CORS_ALLOW_ORIGINS` | empty | Comma-separated allowed origins |

---

## Demo walkthrough

In the Operator Workspace (`/`), the form is prefilled with a sample controlled request (risk level `internal`, record `LEG-001`).

1. **Clarification:** clear *Business context* and click **Run controlled agent**. The run stops at `needs_clarification` with a question for the missing field.
2. **Grounded answer and plan:** fill the field back in and run again. The run reaches `pending_approval` with the grounded answer, citations, the deterministic tool plan, and the exact execution inputs with their SHA-256 digest.
3. **Approve:** enter a reviewer ID and click **Approve read-only execution**. The backend runs `legacy_db_lookup` against its fixture, the run is archived, and the audit timeline records every step.
4. **Reject (alternative):** a rejection requires a written rationale, is persisted as an audit event, and executes nothing.

![Execution result and persisted audit timeline after approval](docs/images/operator-workspace-audit.png)

<sub>Both screenshots were captured from a local run with no LLM endpoint (retrieval-only fallback) and the deterministic test embedding provider (`hash_test`, visible in the `RAG_RETRIEVED` event), so retrieval scores differ from the default semantic model.</sub>

The same flow over the API:

```bash
curl -s -X POST http://127.0.0.1:8701/api/agents/controlled_rag_agent/runs \
  -H 'content-type: application/json' \
  -d '{
        "user_request": "Look up legacy database record LEG-001 and summarize the access constraints.",
        "business_context": "Internal maintenance operator needs a controlled lookup before reviewing a historical facility record.",
        "data_sources": ["domain_knowledge", "agent_policy", "tool_catalog"],
        "expected_output": "Grounded answer, sources, and controlled lookup result",
        "risk_level": "internal",
        "allowed_tools": ["legacy_db_lookup"],
        "tool_parameters": {"record_id": "LEG-001"}
      }'
```

Approving through the API requires `reviewer_id` and `expected_execution_inputs_digest` (the digest shown to the reviewer); see `/docs`.

---

## Deployment architecture

The reference deployment runs on a private host ("Firebat") and is reachable only over a Tailscale tailnet.

```text
Tailnet HTTPS :8445            (tailscale serve, private)
  → 127.0.0.1:8701             (loopback-only host port)
  → container :8000            (uvicorn, 1 worker, tini as PID 1)
      ├─ /app/data/agent_os.db      ┐
      ├─ /app/data/chroma           ├─ named volume firebat-guided-agent-os-data
      ├─ /app/data/huggingface      ┘  (model cache)
      └─ optional host Ollama :11434 via host.docker.internal
```

| Control | Setting |
|---|---|
| Image | Multi-stage build (`python:3.11-slim-bookworm`); build tools stay in the builder stage |
| User | Non-root `appuser` (uid 10001), `tini` init |
| Filesystem | `read_only: true` root filesystem; writable only the data volume and a 128 MB `noexec,nosuid` `/tmp` |
| Privileges | `cap_drop: [ALL]`, `no-new-privileges:true` |
| Resources | 1536 MiB memory, 1.25 CPU, 256 PIDs |
| Network | Host port bound to `127.0.0.1` only; private access through `tailscale serve` |
| Health | Container healthcheck requires the API, the database, and non-empty RAG collections |
| Traceability | Image labels and `/version` report the version and git revision |
| Deploy | [`scripts/deploy-firebat.sh`](scripts/deploy-firebat.sh): `main` only, clean worktree, fast-forward pull, `build --pull`, post-deploy healthcheck |

Runbook: [`docs/FIREBAT_DEPLOYMENT.md`](docs/FIREBAT_DEPLOYMENT.md).

---

## API surface

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/` | Operator Workspace (browser UI) |
| `GET` | `/health` | Runtime, database, and RAG readiness |
| `GET` | `/version` | Version and git revision |
| `GET` | `/docs`, `/redoc` | OpenAPI documentation |
| `POST` | `/api/agents/{agent_type}/runs` | Create an agent run |
| `GET` | `/api/agents/runs/{run_id}` | Reload a persisted run |
| `GET` | `/api/agents/runs/{run_id}/events` | Persisted lifecycle audit events |
| `GET` | `/api/agents/runs/{run_id}/evidence` | Deterministic run evidence bundle |
| `POST` | `/api/agents/runs/{run_id}/approve` | Approve eligible controlled execution (reviewer ID + execution-input digest) |
| `POST` | `/api/agents/runs/{run_id}/reject` | Reject pending execution (reviewer ID + rationale) |
| `GET` | `/api/agents/runs/recovery-queue` | Runs whose approve/reject decision was interrupted |
| `POST` | `/api/agents/runs/{run_id}/recover-decision` | Quarantine an interrupted decision for operator review |
| `POST` | `/api/rag/rebuild-index` | Rebuild the local knowledge index |
| `GET` | `/api/rag/query` | Query one RAG collection |
| `GET` | `/api/rag/query-all` | Query all RAG collections |
| `POST` | `/api/rag/answer` | Grounded RAG answer with the optional local LLM |

`agent_type` is one of `controlled_rag_agent`, `public_enterprise_ai`, or `freelance`.

---

## Testing and CI

```bash
pip install pytest
python -m pytest tests
python -m unittest discover -s tests
python -m compileall app tests scripts
git diff --check
```

The tests use deterministic hash embeddings and a temporary ChromaDB directory (`tests/conftest.py`), so they need neither the embedding model download nor an LLM.

| Workflow | What it proves |
|---|---|
| [PR Validation](.github/workflows/pr-validation.yml) | The four commands above, on every PR and push to `main` |
| [Firebat Container](.github/workflows/firebat-container.yml) | Production image build, health/docs/version, bilingual semantic retrieval, graceful model fallback, Operator Workspace in headless Chrome, persistence across container recreation, image metadata |
| [Proof Evaluation](.github/workflows/proof-eval.yml) | The fixed 22-case evaluation suite against the built image |
| [D3 positive local LLM](.github/workflows/d3-positive-local-llm.yml) | Real local inference through Ollama (`qwen2.5:1.5b`) on a GitHub-hosted runner |
| P018 / P019 / P024 / P025 | Operator browser contracts: rejection rationale, run binding, retrieval provenance, controlled operator pilot |

---

## Repository layout

```text
app/
  main.py               FastAPI app, health/version, Operator Workspace
  agents/workflow.py    LangGraph nodes and profile-based routing
  api/                  agent-run and RAG routes
  services/             validation, normalization, RAG, local LLM, tool planning and execution
  templates/            registered agent templates
  knowledge/            Markdown knowledge base (domain, policies, tools)
evaluation/cases.json   fixed Proof evaluation suite
scripts/                bootstrap, deploy, healthcheck, verification scripts
tests/                  pytest/unittest suite
docs/                   architecture, deployment, decisions, pilot runbooks
```

---

## Documentation

| Document | Contents |
|---|---|
| [`GUIDED_AGENT_OS_MASTER.md`](GUIDED_AGENT_OS_MASTER.md) | Authoritative Proof contract: status, evidence IDs, accepted risks, next action |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Components, workflow, and control boundaries |
| [`docs/FIREBAT_DEPLOYMENT.md`](docs/FIREBAT_DEPLOYMENT.md) | Private deployment runbook |
| [`docs/CONTROLLED_OPERATOR_PILOT.md`](docs/CONTROLLED_OPERATOR_PILOT.md) | D2 controlled operator pilot runbook |
| [`docs/VERIFIED_LOCAL_LLM_PILOT.md`](docs/VERIFIED_LOCAL_LLM_PILOT.md) | D3 verified local-LLM pilot runbook |
| [`docs/public-enterprise-ai-agent.md`](docs/public-enterprise-ai-agent.md) | Public-sector / enterprise use case |
| [`docs/DECISIONS.md`](docs/DECISIONS.md) | Architectural decision log |
| [`docs/PRODUCT_DIRECTION.md`](docs/PRODUCT_DIRECTION.md) | Product direction beyond the Proof |
| [`docs/PROJECT_STATUS.md`](docs/PROJECT_STATUS.md), [`docs/ROADMAP.md`](docs/ROADMAP.md) | Compatibility pointers to the Master |

---

## Governance and evidence

### Proof status

Proof v1.0 is frozen. D1–D6 are accepted destinations at their documented bounded pilot levels; the accepted D6 pilot adds exactly one second repository-owned read-only tool without changing the frozen Proof v1.0 claim or authorizing write/destructive actions. Any farther destination or expansion beyond the accepted D6 authority envelope requires Human Review under the authoritative [`GUIDED_AGENT_OS_MASTER.md`](GUIDED_AGENT_OS_MASTER.md).

### What is proven

- structured intake with required-field validation
- clarification questions for missing context
- deterministic normalization
- persistent agent runs in SQLite
- semantic RAG with persistent ChromaDB collections
- multilingual embedding with `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`
- Korean and English intended-source retrieval
- grounded answer/citation structure with graceful local-LLM unavailable fallback
- deterministic tool planning and risk routing
- human approval/reject boundary bound to reviewer identity and the reviewed execution-input digest
- deterministic Tool Registry + read-only allowlist
- real approved fixture-tool execution via `legacy_db_lookup` and the D6 `policy_lookup` pilot
- block paths for no approval, reject, unregistered tool, unauthorized tool, and invalid parameters
- browser Operator Workspace served by FastAPI
- persisted execution result, append-only lifecycle audit events, and Audit Timeline
- fixed 22-case evaluation suite with **22/22 PASS**

### Safety boundary

- no direct LLM tool invocation
- exactly two repository-owned deterministic read-only tools in the accepted D6 pilot: `legacy_db_lookup` and `policy_lookup`
- per-run read-only allowlist; registration alone does not grant a run authority to use either tool
- strict per-tool parameter contracts: `record_id` for `legacy_db_lookup`, `policy_id` for `policy_lookup`
- explicit approval for controlled execution; reviewer identity plus reviewed execution-input digest remain bound to approval
- reject/no-approval, unregistered or per-run unauthorized tools, and invalid parameters cannot execute
- no arbitrary SQL execution, no database writes, no real Oracle/customer production integration
- no automatic email, Slack, posting, or external-account actions

Both pilot tools use deterministic repository-owned local fixtures. They demonstrate the **control architecture and policy isolation**, not customer-system integration performance.

### Semantic model selection

The semantic model was selected after `BAAI/bge-m3` proved unstable inside the frozen 1536 MiB Firebat container envelope. `bge_m3` remains an explicit compatibility alias for callers that intentionally select a BGE-family model (for example `RAG_EMBEDDING_PROVIDER=bge_m3` with `RAG_EMBEDDING_MODEL=BAAI/bge-m3`), but persisted semantic provider metadata identifies the actual implementation boundary as `sentence_transformers`.

Positive local-LLM inference evidence is bounded to the accepted controlled-pilot environment and is not silently counted beyond it.

### Evaluation evidence

| Category | Result |
|---|---:|
| Retrieval | 8 / 8 PASS |
| Grounding / citation structure | 4 / 4 PASS |
| Routing / policy | 4 / 4 PASS |
| Tool control | 6 / 6 PASS |
| **Total** | **22 / 22 PASS** |

The first real execution returned 21/22 PASS. The only failure was retrieval case `R03`, where `tools/approved-tools.md` (under `app/knowledge/`) ranked 5 instead of the frozen Top-3 expectation. The expectation was not weakened; the knowledge document was clarified to state its controlled-agent purpose explicitly, and the rerun placed it at rank 1.

Durable evaluation evidence recorded in the Master:

- Proof Evaluation run id: `32177070127`
- tested PR head: `40033b966994dc06332cf858d1b4a781a1168347`
- artifact: `guided-agent-proof-eval`
- artifact id: `9339491975`
- artifact digest: `sha256:ab24f530331d9e90dda4ff4fad552f8e36a3735dbd924e1365002f7819f3935b`
- machine-readable result: `proof-eval-results.json` (inside the artifact)

The grounding/citation cases in GitHub CI used the documented unavailable-local-LLM fallback because no reachable local model endpoint was present in that environment.

### Known limitations

Proof v1.0 deliberately accepts these limitations:

- `legacy_db_lookup` uses a deterministic local fixture rather than a customer system.
- D6 `policy_lookup` is also a deterministic repository-owned read-only fixture and does not represent customer policy-system integration.
- execution result currently shares an existing persisted raw-output field rather than a dedicated execution-result table.
- `bge_m3` remains only as an explicit compatibility alias; the default provider and persisted semantic provider metadata are `sentence_transformers`.
- the CPU-oriented Python image still resolves a relatively large Torch dependency footprint.
- browser CI depends on Chrome + Selenium availability.
- reviewer identity is repository-local attribution, not authentication.
- authentication, OAuth/SSO, multi-tenancy, complex RBAC, destructive tools, external-account actions, Kubernetes, HA, and enterprise observability are outside the frozen Proof v1.0 scope.
- positive local-LLM inference evidence remains bounded to the accepted controlled-pilot environment and is not a production serving/model-quality claim.

---

## License

[MIT](LICENSE) © 2026 Dongyoun Jeon
