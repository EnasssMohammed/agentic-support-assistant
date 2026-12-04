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

**Want to try it?** Go to [Quick start](#quick-start).

---

## Why an agent, and not a single LLM call?

See [`docs/00-problem.md`](docs/00-problem.md) for the full problem
statement, PEAS, and success contract. In short: a single LLM call can't
retrieve the right policy, run a diagnostic, and decide whether to escalate
based on the result — that requires a loop that observes tool output and
decides again. [`reports/baseline_results.md`](reports/baseline_results.md)
documents exactly how a single-call baseline fails (hallucinated policy
details, missed mandatory escalations).

## Quick start

You do not need to write any code. Run the commands below in order, in a terminal (PowerShell on Windows).

### 0. Install the tools (once)

Install [Git](https://git-scm.com/downloads), then install `uv`:

```powershell
# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh
```

You also need one model provider: [Ollama](https://ollama.com/download) (runs on your computer, free) **or** an
OpenAI API key (paid). Close the terminal and open a new one after installing.

### 1. Download the project and install its packages

```bash
git clone https://github.com/EnasssMohammed/agentic-support-assistant.git
cd agentic-support-assistant
```

```bash
uv sync
```

`uv sync` installs everything the project needs, including Python 3.12+ if you do not have it.

```bash
cp .env.example .env
```

### 2. Choose a model

**Option A: Ollama (free, no key).** Keep `.env` as it is, make sure Ollama is running, and download the models:

```bash
ollama pull llama3.2:1b
ollama pull nomic-embed-text
```

**Option B: OpenAI.** Open `.env` in a text editor and set:

```
MODEL_PROVIDER=openai
MODEL_NAME=gpt-5-nano-2025-08-07
OPENAI_API_KEY=your-key
```

`gpt-5-nano-2025-08-07` is the model behind the [results](#results) below. The small `llama3.2:1b` model is
easy to run but gives noticeably less consistent answers, so those results do not apply to it.

### 3. Start the app

```bash
uv run streamlit run app.py
```

Open <http://localhost:8501> and choose **Velo Agent**. The first start takes longer because the knowledge base is
being indexed. If Streamlit asks for an email in the terminal, press Enter to skip. Press `Ctrl+C` to stop.

Prefer the terminal? Run `uv run python main.py` (`/new` = new conversation, `/quit` = exit).

**Next time**, you only need:

```bash
cd agentic-support-assistant
uv run streamlit run app.py
```

## Try it

Start a new conversation for each example:

| Type this | What it shows |
|---|---|
| `My router shows a red internet light and there's no connection.` | Runs the diagnostic, then guides or escalates, depending on the result |
| `Diagnostics came back as a Hard Fault on my router.` | Escalates immediately and gives a reference number |
| `I bought a digital license two days ago and want a refund.` | Answers from the refund policy (non-refundable) |
| `أدخلت كلمة المرور خطأ ثلاث مرات والحساب مقفل` | Answers an account question in Arabic |
| `It's broken, fix it.` | Asks for details instead of guessing |

After an escalation, open **Team Inbox** to see the ticket. The diagnostic is simulated and its result is random,
so the router example can end differently each time.

## Troubleshooting

| Problem | What to do |
|---|---|
| `uv` or `git` is not recognised | Close the terminal and open a new one after installing |
| Cannot reach the Ollama model | Start Ollama, then run both `ollama pull` commands |
| `Invalid configuration` | Check `.env`: the model name must match the provider, and OpenAI needs a key |
| Port 8501 is busy | `uv run streamlit run app.py --server.port 8502` |

## The Velo platform

* **Home:** the starting page.
* **Velo Agent:** the customer view.
* **Team Inbox:** escalated tickets.
* **Knowledge Studio:** staff upload, write, review, publish, version and audit policies. Publishing indexes the new
  knowledge base first and undoes itself if that fails. Set `VELO_STUDIO_PIN` in `.env` to protect the page; this is
  not full authentication. See [docs/07-knowledge-studio.md](docs/07-knowledge-studio.md).

## Human approval for protected actions

A maintenance dispatch (simulated) runs only after a person approves it, and each approval works once:

```bash
uv run python review_approvals.py request <ticket_id>
uv run python review_approvals.py approve <request_id> --employee E7
uv run python review_approvals.py execute <request_id>
```

Use the `request_id` printed by the first command. `list`, `show` and `reject` are also available.

## Testing and evaluation

```bash
uv run pytest -m "not requires_llm" -v        # deterministic tests, no model needed (what CI runs)
uv run pytest -v                              # includes tests that call a live model (slow)
uv run ruff check .                           # lint

uv run python run_eval.py                     # legacy stage-1 evaluation
uv run python run_retrieval_check.py          # retrieval accuracy check (optional)

uv run python run_eval_v2.py --dry-run        # check the harness, no model needed
uv run python run_eval_v2.py --runs 5         # full agent on the frozen suite
uv run python run_eval_v2.py --runs 5 --arm baseline   # or: --arm rag

# compare the three arms: pass the JSON report that each run wrote to reports/
uv run python compare_arms.py baseline=reports/<baseline>.json rag=reports/<rag>.json agent=reports/<agent>.json
```

Add `--with-uploads` to evaluate against documents published in the Studio.
See [docs/02-evaluation-v2.md](docs/02-evaluation-v2.md).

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

## Directory Structure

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
│   ├── approval.py            # Human approval records
│   ├── protected_actions.py   # Maintenance dispatch (simulated) behind the approval gate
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
