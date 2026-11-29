# Agent Operating Guide

## Project identity

Guided Agent OS is a reusable, form-driven controlled agent platform. It validates structured intake, asks clarification questions, normalizes input, persists runs, retrieves local knowledge through ChromaDB, generates grounded answers through an optional local OpenAI-compatible model, creates deterministic tool plans, and routes sensitive work to human review. Only after explicit, digest-bound human approval can the backend execute one of two repository-owned, allowlisted, read-only fixture tools (`legacy_db_lookup`, `policy_lookup`).

The platform does **not** execute SQL, unregistered or per-run unauthorized tools, write/destructive tools, external APIs, account actions, payments, submissions, or email. The LLM never invokes tools directly. Do not overstate planned output or fixture lookups as real customer-system execution.

## Current implemented scope

- FastAPI API server and browser Operator Workspace
- Freelance, public-enterprise, and controlled-RAG templates
- SQLite/SQLAlchemy run persistence with append-only audit events and run evidence bundles
- deterministic normalization and clarification
- LangGraph controlled workflow selected by template `execution_profile`
- local Markdown knowledge base and persistent ChromaDB index
- multilingual SentenceTransformers embeddings (deterministic hash embeddings are for tests only)
- optional Ollama/OpenAI-compatible grounded answer generation
- graceful retrieval-only fallback when the model is unavailable
- deterministic tool planning with risk/policy-based human-review routing
- approval-gated execution of two allowlisted read-only fixture tools with strict per-tool parameter contracts
- guarded human approve/reject decisions bound to reviewer identity and the reviewed execution-input digest

Keep README, API descriptions, tests, and deployment reports aligned with this actual scope.

## Repository workflow

1. Inspect `main`, open PRs, relevant routes, workflow nodes, persistence models, RAG services, tests, and CI before editing.
2. Work on a dedicated branch and preserve unrelated worktree changes.
3. Implement the smallest complete change without activating planned features early.
4. Run narrow tests first, then the full required verification.
5. Open a Draft PR, inspect GitHub Actions, fix failures from logs and artifacts, and report exact validation boundaries.
6. Merge only when authorized and all required checks are successful.

## Required verification

```bash
python -m pytest tests
python -m unittest discover -s tests
python -m compileall app tests scripts
git diff --check
```

Container or deployment changes must additionally prove:

- production image build
- non-root container startup
- SQLite and ChromaDB readiness
- RAG query with non-empty retrieved context
- graceful behavior without Ollama
- agent-run persistence after container recreation
- image version and revision metadata

## Safety and truthfulness

- Never commit `.env`, `.env.firebat`, credentials, API keys, private data, database files, ChromaDB state, or model artifacts.
- Do not add automatic email, applications, payments, crawling, posting, account actions, direct SQL execution, or tool execution unless explicitly authorized as a separate scoped task.
- Human approval executes only the exact reviewed read-only tool call bound to the reviewed execution-input digest; it never executes anything beyond that reviewed input. When no tool is planned, approval changes status only.
- Do not delete persistent volumes or reset user data without explicit authorization.
- Do not claim Ollama, GPU inference, external integrations, or tool execution were validated unless they were actually exercised.

## Firebat deployment

- Compose file: `compose.firebat.yml`
- host binding: `127.0.0.1:8701`
- Tailnet HTTPS port: `8445`
- API documentation: `/docs`
- health: `/health`
- version: `/version`
- persistent volume: `firebat-guided-agent-os-data`
- deployment: `sh scripts/deploy-firebat.sh`

Firebat is a private Tailnet deployment. The local LLM endpoint is optional. The service must remain usable in retrieval-only mode when Ollama is absent.
