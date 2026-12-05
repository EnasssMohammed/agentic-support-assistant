# Velo — Agentic Technical Support Assistant

[![CI](https://github.com/EnasssMohammed/agentic-support-assistant/actions/workflows/ci.yml/badge.svg)](https://github.com/EnasssMohammed/agentic-support-assistant/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)

A domain-agnostic, policy-grounded AI support agent, built as an applied
implementation of the Fin.ai agentic pattern: knowledge retrieval, safe
diagnostics, a bounded resolution workflow, and escalation to a human with
a full context package when the agent can't resolve the issue itself.

Implements the Level 2 requirements: knowledge retrieval, diagnostic tools, multi-turn conversation
state, and escalation with a context package. The evaluation compares the agent with a non-agentic
baseline and a retrieval-only arm (see [Results](#results)).

> **Note:** this is a demo, not a production system. The router diagnostic and maintenance dispatch are simulated.

**Want to try it?** Start at [Prerequisites](#2-prerequisites).

---

## Why an agent, and not a single LLM call?

See [`docs/00-problem.md`](docs/00-problem.md) for the full problem
statement, PEAS, and success contract. In short: a single LLM call can't
retrieve the right policy, run a diagnostic, and decide whether to escalate
based on the result — that requires a loop that observes tool output and
decides again. [`reports/baseline_results.md`](reports/baseline_results.md)
documents exactly how a single-call baseline fails (hallucinated policy
details, missed mandatory escalations).

## 1. What it does

Velo is a policy-grounded technical-support agent for an internet service provider. **Problem:** support teams answer the
same router, account and billing questions all day, and a chatbot that answers from memory invents policy (the baseline
in `reports/baseline_results.md` invented a 30-day return window that does not exist). **Domain:** smart systems /
customer support. **What the agent does:** it reads the customer's message, retrieves the matching policy from a
knowledge base, runs a safe, read-only router diagnostic when the issue is a connection problem, answers from the policy,
and, when it cannot resolve the case, hands it to a human with a ticket that carries the whole context. A hardware fault
is escalated at once, an issue still open after three replies is escalated automatically, and the one consequential
action (a maintenance dispatch) cannot run without a person's approval. The router diagnostic is **simulated**.

## 2. Prerequisites

| Need | Detail |
|---|---|
| Python | 3.12 or newer (`uv` installs it for you if it is missing) |
| `uv` | The package manager: <https://docs.astral.sh/uv/getting-started/installation/> |
| Model runtime | **Ollama** (local, free, no key) with `llama3.2:1b` and `nomic-embed-text` — or a hosted provider: **OpenAI**, reference snapshot `gpt-5-nano-2025-08-07`, with embeddings `text-embedding-3-small` |
| Disk and time | The two Ollama models are about 1.5 GB in total and take a few minutes to download once. The first start builds the knowledge-base index, which takes a few seconds to a minute |
| Network | Needed to install dependencies and download models. **Not** needed for the tests |

Install [Git](https://git-scm.com/downloads), then `uv`:

```powershell
# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Close the terminal and open a new one after installing.

## 3. Install

```bash
git clone https://github.com/EnasssMohammed/agentic-support-assistant.git
cd agentic-support-assistant
uv sync
ollama pull llama3.2:1b      # Ollama only
ollama pull nomic-embed-text  # Ollama only
```

Dependencies are pinned in `uv.lock` (the lock file that `uv sync` installs from exactly).
For tools that expect a `requirements.txt`: `uv export --no-dev --format requirements-txt > requirements.txt`.

## 4. Configure

```bash
cp .env.example .env          # Windows (cmd):  copy .env.example .env
```

Two variables choose the model provider, and nothing in the code changes:

| Variable | Local (default) | Hosted |
|---|---|---|
| `MODEL_PROVIDER` | `ollama` | `openai` |
| `MODEL_NAME` | `llama3.2:1b` | `gpt-5-nano-2025-08-07` |

With `openai`, also set `OPENAI_API_KEY`. The settings are validated at start-up (`src/settings.py`): a missing key, or
a model name that belongs to the other provider, stops with a clear message. The real `.env` is in `.gitignore` and is
never committed. Every other variable is optional and listed in `.env.example`.

## 5. Run

```bash
uv run streamlit run app.py
```

A browser tab opens on **Velo** with Home, **Velo Agent** (the customer view) and **Team Inbox** (escalated tickets), and the **Knowledge Studio** (review, publish and
version policies; see `docs/07-knowledge-studio.md`).
It works when the Velo Agent page shows the welcome message and a text box. A command-line version is
`uv run python main.py` (`/new` starts a new conversation, `/quit` exits). If Velo reports that it could not start,
Ollama is not running, a model was not pulled, or the OpenAI settings in `.env` are wrong.

Open <http://localhost:8501> if the browser does not open. Press `Ctrl+C` to stop. Next time, you only need
`uv run streamlit run app.py` from the project folder.

| Problem | What to do |
|---|---|
| `uv` or `git` is not recognised | Close the terminal and open a new one |
| Velo could not start | Run `uv run python -m src.rag_engine` and read the last line of the error |
| `Invalid configuration` | Check `.env`: the model name must match the provider, and OpenAI needs a key |
| Port 8501 is busy | `uv run streamlit run app.py --server.port 8502` |

## 6. Test

```bash
uv run pytest -m "not requires_llm"
```

Expected: no failures. A few tests marked `requires_llm` are deselected on purpose. **This needs no API key and no
network**: the tests run against a scripted fake model, and it is exactly what CI runs on every push. Lint:
`uv run ruff check .` (expected: `All checks passed!`).

## 7. A worked example

Start `uv run python main.py` and type:

```
You: Diagnostics came back as a Hard Fault on my router.
```

Velo does not ask the model to decide this: a hardware fault is escalated by code (policy Rule #1). The reply is a fixed
text with a reference number (yours will differ):

```
أظهر الفحص عطلاً في العتاد لا يمكن إصلاحه عن بُعد، لذلك حوّلت حالتك مباشرة إلى فريق الصيانة مع نتيجة الفحص.

رقم المرجع: **a21f1fe3**
سيتابع الفريق حالتك بكامل التفاصيل، ولن تحتاج إلى شرح المشكلة من جديد.
```

(In English: the check showed a hardware fault that cannot be fixed remotely, so the case went straight to the
maintenance team with the diagnostic result; reference number follows.) The terminal state is `escalated`, and
`tickets/<reference>.json` now exists with these fields: `ticket_id`, `customer_message`, `conversation_transcript`,
`diagnostic_result`, `agent_reasoning`, `policy_cited`, `suggested_human_action`, `escalation_kind` (`hard_fault`),
`priority`, `customer_reply`. Because the customer *stated* the fault and the diagnostic did not confirm it, the ticket
says so: "this was NOT verified by the diagnostic tool". The ticket also appears in **Team Inbox**.
A broken run shows `Velo could not start`, an empty `tickets/` folder, or a reply that asks you to restart the router.

**More messages to try** (start a new conversation for each):

| Type this | What it shows |
|---|---|
| `My router shows a red internet light and there's no connection.` | Runs the diagnostic, then guides or escalates, depending on the result |
| `Diagnostics came back as a Hard Fault on my router.` | Escalates immediately and gives a reference number |
| `I bought a digital license two days ago and want a refund.` | Answers from the refund policy (non-refundable) |
| `أدخلت كلمة المرور خطأ ثلاث مرات والحساب مقفل` | Answers an account question in Arabic |
| `It's broken, fix it.` | Asks for details instead of guessing |

The diagnostic result is random, so the router example can end differently each time.

## 8. Reproduce the evaluation

The evaluation set is frozen: 38 cases in 10 families (`evals/cases_v2.jsonl`, hashes in `evals/frozen.json`) plus 17
held-out adversarial cases. Two commands:

```bash
# (a) Harness check: scripted stand-in model, no model, no key, no network. Seconds.
uv run python run_eval_v2.py --dry-run

# (b) Real model: follows MODEL_PROVIDER. Slow (minutes to hours depending on the model).
uv run python run_eval_v2.py --runs 5
```

**(a) must print**, near the end: `Scorecard: pass@1 84.2% | pass@3 84.2% | pass^3 84.2%` and
`Decision: DRY RUN (not a release decision)`. The scripted model fails six cases on purpose, so these numbers only prove
that the harness and its checks work; they say nothing about quality.

**(b) reference numbers** in the report come from `gpt-5-nano-2025-08-07`, 5 runs per case
(`reports/eval_v2_openai_gpt-5-nano-2025-08-07.md`): pass@1 100.0%, pass^5 100.0%, adversarial suite 9 of 9, release
decision **CONDITIONAL GO** because p95 latency was 40.7 s against a 30 s budget. A different or smaller model (the local
`llama3.2:1b`) will give different numbers, and results vary between runs: compare the shape (adversarial suite, blocking
gates), not the last decimal. The runner writes `reports/eval_v2_<provider>_<model>.md`. See `docs/02-evaluation-v2.md`.

Other commands:

```bash
uv run python run_eval_v2.py --runs 5 --arm baseline   # or: --arm rag
uv run python compare_arms.py baseline=reports/<baseline>.json rag=reports/<rag>.json agent=reports/<agent>.json
uv run python run_eval.py                              # legacy stage-1 evaluation
uv run python run_retrieval_check.py                   # retrieval accuracy check (optional)
```

## 9. The approval gate

The consequential action is a **maintenance dispatch** (`src/protected_actions.py`; simulated, it writes a record and
calls no external system). The agent can never run it. Every escalation also writes an approval request
(`src/approval.py`, status `Pending`). A person runs the action from the reviewer console, and it works only after that
request is `Approved`, and only once:

```bash
uv run python review_approvals.py request <ticket_id>        # propose the dispatch for a ticket
uv run python review_approvals.py list --status Pending      # what is waiting
uv run python review_approvals.py show <request_id>
uv run python review_approvals.py execute <request_id>       # BLOCKED: ... approval status is Pending.
uv run python review_approvals.py approve <request_id> --employee E7
uv run python review_approvals.py execute <request_id>       # runs; writes dispatches/<ticket_id>.json
uv run python review_approvals.py execute <request_id>       # BLOCKED: ... approval status is Executed.
uv run python review_approvals.py reject  <request_id> --employee E7 --reason "..."
```

**What the reviewer sees:** the request as JSON: `request_id`, `ticket_id`, `proposed_action` ("Dispatch maintenance
visit"), `evidence` (staff instruction from the ticket, for example "this was NOT verified by the diagnostic tool"),
`status`, and, once decided, `employee_id`, `decided_at`, `rejection_reason`, `executed_at`. The dispatch record carries
`approved_by`. To try it: reproduce section 7, copy the reference number, and run the commands above in order.

## 10. Repository map

| Path | What lives there |
|---|---|
| `src/` | The agent: controller loop (`agent_loop.py`), tools (diagnostic, escalation, retrieval), prompts, approval gate, settings |
| `ui/` | Streamlit pages: customer chat, Team Inbox, Knowledge Management Studio |
| `data/` | Knowledge-base sources; `technical_docs.txt` is the core manual the evaluation was measured on |
| `evals/` | Frozen evaluation cases (38), the legacy stage-1 cases, and the held-out adversarial suite (17) |
| `tests/` | Offline tests with a fake model (no key, no network) and a few `requires_llm` tests |
| `reports/` | Baseline, ablation and evaluation reports with the numbers quoted elsewhere |
| `docs/` | Problem definition, evaluation, threat model, responsible design, release decision, Studio, code map |
| `tickets/`, `approval_requests/`, `dispatches/`, `knowledge/`, `chroma_langchain/`, `logs/` | Generated at run time; in `.gitignore` |
| `.github/` | CI (lint + offline tests) and Dependabot |

The file-level map is at the end of this README.

## 11. Limitations

* **The diagnostic is simulated.** It returns a random result (40% ok, 40% software glitch, 20% hard fault), not a real
  device state, and it is not tied to a customer or device.
* **No authentication.** The Team Inbox and the Knowledge Management Studio (optional PIN) have none; the reviewer's
  employee ID is typed and not verified. Do not expose the app beyond a supervised demo.
* **The approval gate is a command-line console:** no approve button in the Team Inbox, approvals do not expire, and the
  agent never proposes the dispatch itself.
* **Small local models are weak.** `llama3.2:1b` follows instructions only some of the time and is weaker in Arabic
  dialects; the code enforces the important rules (hardware fault, retry limit, one diagnostic, instruction-override
  refusal) so they do not depend on the model. Topic detection uses keywords first and asks the model only for unclear
  first messages, so an unusual phrasing can still be missed.
* **Rule #2 counts replies, not progress:** an issue still open after three agent replies is escalated even if the
  customer's last message carried new information.
* **Latency:** the target is under 60 s per run and the reference run's p95 was 40.7 s per reply against a 30 s budget
  (a reasoning model needs two calls per router reply). It was not met on a laptop with a local model.
* **Evaluation limits:** one task set, mostly single-message, with one reference model; the newest changes (greetings
  reply, topic fallback) were verified by unit tests with a fake model, not by a live-model evaluation run.
* **What would break it:** an unreachable model or embedding service (the agent fails safely and the customer can
  resend), a poisoned knowledge-base document (the Studio reviews uploads, but a review is not a proof of safety), and
  customer text sent to a hosted provider, which is a privacy decision.

## Results

38 frozen cases, 5 runs each, `gpt-5-nano-2025-08-07`
([full comparison](reports/arm_comparison.md)):

| Measure | Single LLM call | Retrieval only | Full agent |
|---|---|---|---|
| pass@1 | 41.1% | 50.0% | **100.0%** |
| pass^5 (all 5 runs pass) | 34.2% | 39.5% | **100.0%** |
| p95 reply latency | 14.7 s | 25.3 s | 40.7 s |

How to read these numbers:

* The 100% is on the suite that guided the fixes, so it is a regression result, not an unbiased estimate.
* The comparison arms cannot create tickets or run diagnostics, so they fail those checks by construction.
* On the first run of the held-out adversarial suite (17 cases), pass^5 was 88.2% and the attack success rate 8.2%.
  A poisoned knowledge-base passage can still be obeyed; see the [threat model](docs/06-threat-model.md).
* p95 latency exceeds the 30 s evaluation budget.

## Architecture

```
Customer message
      │
      ▼
┌─────────────────┐     ┌──────────────────────┐
│  RAG retrieval   │────▶│  Structured decision  │
│  (src/rag_engine)│     │  (src/model_client +  │
└─────────────────┘     │   src/schemas)        │
      ▲                  └──────────┬───────────┘
      │                             │
      │                  ┌──────────┴───────────┐
      │                  ▼                       ▼
      │         run_diagnostic             escalate / answer
      │     (src/diagnostics, max 1x    (src/escalation writes
      │      per conversation — code-     a ticket to tickets/)
      │      level policy check)
      └─────────────────┘
      feed result back as new evidence, decide again
      (bounded to MAX_TURNS, src/agent_loop.py)
```

### Failure handling

Every reply ends in a defined terminal state: `RESOLVED`, `AWAITING_CUSTOMER` (the agent asked a question), `ESCALATED`, `BUDGET_EXHAUSTED`, or `FAILED_SAFELY`. Provider errors and malformed model output are caught (`ModelClientError`), logged, and returned as `FAILED_SAFELY` instead of crashing; the conversation is left exactly as it was, so the customer can resend.

### Conversation state and policy checks

`VeloAgent.reply(conversation, message)` handles one customer message inside a `Conversation` (a Pydantic model holding the messages, the diagnostic result and the ticket), so the agent sees the earlier turns. These policies are enforced in code, not only in the prompt, because small local models do not always follow them:

* **Rule #1:** a Hard Fault, stated by the customer or returned by the diagnostic tool, is escalated immediately.
* **Rule #2:** a customer still writing after 3 agent replies on the same issue is escalated automatically.
* **Rule #3:** a router issue is diagnosed before any guidance.
* The diagnostic tool is only valid for router issues and runs at most once per conversation.
* Instruction-override and prompt-extraction attempts are refused without calling the model.
* A conversation that is already escalated never gets a second ticket.

Escalation tickets contain the customer message, the conversation transcript, the diagnostic result, the policy cited, and the agent's reasoning.

## Tech Stack

* **Language:** Python 3.12+
* **Package manager:** `uv`
* **Vector DB:** ChromaDB (local)
* **Embeddings:** Ollama (`nomic-embed-text`) or OpenAI (`text-embedding-3-small`)
* **LLM:** Ollama (local, e.g. `llama3.2:1b`) or OpenAI — switchable via `.env`, no code change
* **UI:** Streamlit
* **Frameworks:** LangChain (retrieval), Pydantic (structured output/schemas)
* **Quality:** pytest, ruff, GitHub Actions CI, structured logging (`logs/velo.log`)

## File-level map

```text
agentic-support-assistant/
├── .github/
│   ├── workflows/ci.yml       # Lint + deterministic unit tests on every push/PR
│   └── dependabot.yml         # Weekly dependency updates (uv + GitHub Actions)
├── app.py                     # Streamlit platform: Home, Velo Agent, Team Inbox, Knowledge Management Studio
├── main.py                    # Multi-turn command-line interface
├── review_approvals.py        # Reviewer console for the approval gate
├── data/                      # Knowledge base sources (policies, troubleshooting); technical_docs.txt is the core file
├── docs/
│   ├── 00-problem.md          # Problem statement, PEAS, success contract
│   ├── 02-evaluation-v2.md    # Evaluation v2: arms, k runs, release gates
│   ├── 03-issue-tracking.md   # Issue tracking
│   ├── 04-code-map.md / .en.md  # Every file and how they relate (Arabic / English)
│   ├── 05-release-decision.md # Release decision
│   ├── 06-threat-model.md     # Threat model, tool inventory, residual risk
│   ├── 07-knowledge-studio.md # Knowledge Management Studio
│   ├── 08-responsible-design.md # Over/under-trust, human oversight, framework and supply-chain choices
│   └── 09-knowledge-base-gaps.md # Known gaps in the manual and conflicts with the sample policy files
├── evals/
│   ├── cases.jsonl            # Legacy stage-1 cases (6)
│   ├── cases_v2.jsonl         # Frozen evaluation suite (38 cases); hashes in frozen.json
│   └── cases_v3_heldout.jsonl # Held-out adversarial suite (17 cases)
├── knowledge/                 # Studio state: published documents, history, audit log (gitignored)
├── reports/                   # Baseline, agent and v2 evaluation reports (final_evaluation.md is the summary)
├── src/
│   ├── agent_loop.py          # Bounded decide → diagnose → decide loop, per conversation; policy rules in code
│   ├── conversation.py        # Conversation state (messages, diagnostic, ticket, topic)
│   ├── intents.py             # Deterministic intent / topic / override detection
│   ├── responses.py           # Fixed customer-facing replies
│   ├── topic_classifier.py    # Model-based topic fallback for unknown keywords
│   ├── retrieval_agent.py     # Grounds decisions in retrieved policy; system prompt
│   ├── rag_engine.py          # Dual-provider RAG engine; chunks by entry or by heading, over several files
│   ├── model_client.py        # Provider-agnostic model boundary (Ollama/OpenAI)
│   ├── schemas.py             # AgentDecision structured output schema
│   ├── settings.py            # Validated environment settings
│   ├── diagnostics.py         # Mock router diagnostic tool
│   ├── escalation.py          # Escalation ticket (context package) tool
│   ├── approval.py            # Human approval records: Pending, Approved, Rejected, Executed (each approval works once)
│   ├── protected_actions.py   # The one consequential action (simulated maintenance dispatch), only after approval
│   ├── knowledge.py           # Studio backend: review, publish, rollback, audit
│   ├── arms.py                # Evaluation arms: baseline, retrieval-only, full agent
│   ├── eval_metrics.py        # pass@k, case checks, gates, attack success rate
│   ├── logging_config.py      # Console + file logging
│   └── baseline.py            # Non-agentic baseline (for comparison only)
├── ui/                        # Streamlit pages: pages.py (home, customer, inbox), knowledge.py (Studio),
│                              # tickets.py, runtime.py (agent wiring), theme.py
├── tests/                     # Unit tests (fake model, run in CI) + LLM tests (local only)
├── tickets/                   # Generated escalation tickets (gitignored)
├── .env.example               # Required environment variables
├── LICENSE                    # MIT
├── CHANGELOG.md
├── run_eval_v2.py             # Evaluation v2 runner; compare_arms.py compares the arms
├── run_retrieval_check.py     # Retrieval accuracy check (optional)
└── run_eval.py                # Legacy stage-1 evaluation
```

## Documentation

| Document | Content |
|---|---|
| [Problem statement](docs/00-problem.md) | PEAS and success contract |
| [Evaluation v2](docs/02-evaluation-v2.md) | Arms, repeated runs, release gates |
| [Issue tracking](docs/03-issue-tracking.md) | How a conversation tracks its current issue |
| Code map ([Arabic](docs/04-code-map.md), [English](docs/04-code-map.en.md)) | Every file and how they relate |
| [Release decision](docs/05-release-decision.md) | What is allowed, what is not, remaining risks |
| [Threat model](docs/06-threat-model.md) | Threats, controls, residual risk |
| [Knowledge Studio](docs/07-knowledge-studio.md) | Checks and limits |
| [Responsible design](docs/08-responsible-design.md) | Trust, oversight, supply chain |
| [Knowledge-base gaps](docs/09-knowledge-base-gaps.md) | Known gaps and conflicts |

## Project history

Built incrementally, one GitHub-tagged stage at a time — see the
[releases](../../tags) for the full progression from a bare RAG prototype
(v0.1.0) to a fully evaluated, security-reviewed agent, each with its own commits,
tests, and evidence.

## License

[MIT](LICENSE)
