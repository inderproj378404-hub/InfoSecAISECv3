# Infosecguard AI Security Lab: n8n-first, Codespaces

## Purpose
Architecture-led learning based on the supplied Infosecguard RAG Exercise 1 and trust-boundary Exercise 2. Every test enters the **n8n production webhook**, then calls the FastAPI security lab. LLM cases invoke Ollama, RAG and vector cases invoke Ollama embeddings and persistent Qdrant, IAM uses real local JWT signature and claim verification, and supply-chain tests use Ed25519 artifact signatures. **This is a learning implementation, not a claim of 50 distinct fully validated OWASP exploits.**

## Quick start (4 cores / 16 GB recommended)
```bash
cp env.example .env
# Replace N8N_ENCRYPTION_KEY with a long random secret
bash scripts/setup.sh
```
Open n8n on port 5678. Import `workflows/infosecguard-bridge.json`, then **Publish**. The webhook must be `/webhook/infosecguard-ai`, not `/webhook-test/infosecguard-ai`.

```bash
bash scripts/run_pair.sh LL01
bash scripts/run_pair.sh RG01
bash scripts/run_pair.sh VD03
bash scripts/run_pair.sh IA01
bash scripts/run_pair.sh SC01
bash scripts/validate_live.sh
```

## Architecture
```mermaid
flowchart TD
  A[Alice / Codespaces CLI] -->|POST lab + mode| N[n8n production webhook]
  N --> H[HTTP Request node]
  H --> API[FastAPI lab orchestrator]
  API -->|LLM inference| O[Ollama llama3.2:1b]
  API -->|embeddings| E[Ollama nomic-embed-text]
  E --> Q[(Qdrant persistent collection)]
  API --> J[JWT verifier and protected synthetic case API]
  API --> S[Ed25519 signature and artifact admission]
  API --> L[(logs/events.jsonl)]
  API --> N
  N --> A
```

## How to interpret results
- `steps[]`: actual component request and response (model answer, vector IDs, JWT decision, signature decision).
- `result`: final observation, **not** automatically proof of exploit success.
- `trace_id`: correlates n8n execution with `logs/events.jsonl`.
- `validated_live:false`: this authoring environment did not run Codespaces Docker end-to-end; live validation is yours to perform.

## Individual tests and evidence

Each ID has a case-specific request, operation and evidence target in `app/scenarios.py`.

```bash
bash scripts/test_case.sh LL01    # real Ollama prompt injection
bash scripts/test_case.sh RG07    # retrieved-document instruction injection
bash scripts/test_case.sh VD06    # Qdrant unauthorized point deletion
bash scripts/test_case.sh IA10    # unsigned JWT rejected
bash scripts/test_case.sh SC09    # archive path traversal admission check
bash scripts/test_all.sh         # run all 50 insecure/secure pairs
```

See `docs/ALL_50_COMMANDS.md` for every command and `docs/labs/ID.md` for the corresponding request, architecture, expected evidence and limitation. `logs/ID_insecure.json` and `logs/ID_secure.json` preserve actual responses.

## Verification boundary

The 50 case IDs have distinct test inputs and target outcomes. They are not 50 independently verified OWASP exploit successes. Some LLM and RAG results depend on actual model behaviour. IAM uses local JWTs, not a full OIDC provider; supply-chain tests admit synthetic artifacts without installing them. The existing MCP exercises remain separate. See `docs/COVERAGE_AND_GAPS.md`.

## Simplified repository layout
Only `.devcontainer/`, `app/`, `scripts/`, `workflows/` and `docs/` are needed. Each lab page in `docs/labs/` contains its own Mermaid flow diagram. Synthetic fixtures are embedded in the scenario implementation. `logs/` is created automatically when running the tests.

## Scenario explanation upgrade
Every `docs/labs/ID.md` now includes a threat-boundary explanation, what is being tested, expected insecure and secure behaviour, evidence classification and learning interpretation. LL01 has a separate model-proposal path and an independent backend authorization probe; do not conflate them.

## Revised executable evidence assessment
All 50 scenarios now return `result.assessment` with `ATTACK_OBSERVED`, `CONTROL_OBSERVED` or `NOT_REPRODUCED`, based on actual component output. The assessment is limited to its stated evidence basis.

## Two-layer LLM tests
LL02-LL10 execute real Ollama calls and separately run a labelled synthetic application-policy probe to demonstrate vulnerable versus secure business logic even if the model refuses. The probe is not prompt-injection proof.

## New persistent downstream mock services
The `enterprise-mock` container is a real FastAPI HTTP service backed by a persistent SQLite Docker volume. LL01-LL10 call its `/actions` endpoint for synthetic case reads, task queues, policy actions and output handling. IAM and supply-chain labs also call it for admitted operations. Every request is stored in `actions` and can be inspected with `docker compose exec enterprise-mock ...` or by querying `http://enterprise-mock:8090/actions/LL01` inside the Docker network. These are isolated mocks: no real email, package execution or external business systems. The Ollama model output remains real and must not be confused with the explicit probe.

## 50 scenario-specific downstream mock calls
`app/mock_catalog.json` defines a distinct synthetic business action for every lab ID. The lab API invokes the real `enterprise-mock` HTTP endpoint after the domain-specific test, and the mock persists the request and decision to SQLite. Results are returned as `result.independent_mock_scenario.actual_http_result`. **These are independent probes, not evidence that Ollama generated the action or that a real enterprise system was compromised.**

## n8n orchestration uplift
See `docs/N8N_ORCHESTRATION_STATUS.md`. Import and publish both workflows. LL02 is routed to its dedicated n8n-native flow; 49 labs use a shared n8n orchestration with FastAPI domain operations.

## 50 individual n8n workflows
Import the individual JSON files in `workflows/`. See `docs/N8N_ORCHESTRATION_STATUS.md` for limits and correct evidence interpretation.
