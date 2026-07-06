---
name: architecture
description: Enforces modular project structure AND the required tech stack for this codebase — Langfuse for all observability, LLM Guard for all guardrails, LangChain/LangGraph/deepagents chosen per use case, and a mandatory plan-then-confirm workflow before any code is written. MUST be consulted before creating any new file, adding any function, or writing any prompt/agent/tool.
---

# Project Architecture — Modular Structure Rules

This project separates concerns strictly by folder. Before writing any code, decide which folder it belongs in. Never mix layers inside a single file.

## Workflow gate — plan first, wait for approval, then build

Before writing or editing any code for a new feature, task, or non-trivial change:

1. **Write a short plan first, in chat, not in a file.** Cover: which folders/files will be touched or created (per the layout below), which agent framework applies (LangChain/LangGraph/deepagents) and why, whether Langfuse tracing/evals or LLM Guard scanners are involved, and any open assumptions.
2. **Stop and ask for confirmation.** Do not create files, run bash, or edit code yet. Ask the user something concrete like "Should I go ahead with this?" or offer 2–3 options if there's a real design choice — don't just narrate the plan and continue unprompted.
3. **Only after the user explicitly confirms** (a yes, a pick between options, or edits to the plan followed by approval), start implementation, following the directory layout and rules below exactly.
4. **Exceptions:** trivial one-line fixes, typo corrections, or a change the user already specified in full detail (exact file + exact code) don't need a fresh plan-and-confirm cycle — use judgment, but default to confirming when a plan would touch more than one file or introduce a new dependency/pattern.
5. If the user's request is ambiguous about scope, the plan step doubles as the clarifying question — don't guess silently on anything structurally significant.

## Required stack — non-negotiable

- **Observability = Langfuse.** No other tracing/observability tool (no raw print-logging, no custom dashboard, no other APM) is used for tracing LLM calls, agent runs, or tool calls. If it's not going through Langfuse, it doesn't count as observability in this project.
- **Application logging = Python's built-in `logging` module.** Separate from Langfuse. Langfuse traces LLM/agent behavior for evaluation and demo purposes; `logging` covers ordinary application concerns — startup/shutdown, request lifecycle, errors, exceptions, guardrail blocks, warnings. Never use bare `print()` for anything beyond quick local debugging you intend to remove.
- **Guardrails = LLM Guard.** All input/output scanning (PII, prompt injection, toxicity, secrets) goes through LLM Guard scanners. Do not hand-roll regex-based PII detection or bring in a different guardrails library unless explicitly told to add one alongside it.
- **Agent code = LangChain / LangGraph / deepagents**, chosen per component based on the rule below — not mixed arbitrarily, and not substituted with a different agent framework.

### Which agent framework for which use case

- **LangChain** — use for a single, mostly-linear chain: one prompt → one or a few tool calls → one output. No branching state machine needed. Good for simple retrieval-then-answer flows, single-purpose tools, or utility chains called by an agent.
- **LangGraph** — use whenever the flow needs explicit state, branching, loops, or multiple cooperating nodes (e.g., a router that hands off between a retrieval agent, a validation agent, and a response agent; anything with conditional edges or retries). This is the default for anything you'd call "the agent system" in your presentation — it belongs in `/graph/`.
- **deepagents** — use for a task that needs a planner-executor pattern with its own sub-task decomposition, longer-horizon autonomy, or file-system/workspace-style state across many steps (e.g., a research or multi-step build agent that plans, executes, and revises its own plan). Don't reach for deepagents for something a single LangGraph node already handles — only bring it in when the task genuinely needs autonomous multi-step planning.
- If unsure which of the three a new feature needs, default to the simplest (LangChain first, then LangGraph, then deepagents) rather than over-engineering.

## Directory layout

```
/prompts/           # ALL prompt text lives here. Nothing else.
    system/         # system prompts, one .md or .txt per agent
    templates/       # reusable prompt fragments / few-shot examples
    __init__.py     # loader functions only (load_prompt(name) -> str)

/agents/            # one file per agent/node. No prompt text, no tool logic.
    base.py         # shared agent base class/interface
    <agent_name>.py # imports its prompt from /prompts, its tools from /tools

/tools/             # one file per tool (or tightly related tool group)
    <tool_name>.py  # pure function/class, no agent logic, no prompt text

/graph/             # LangGraph assembly ONLY — wiring, not logic
    state.py        # shared state schema (TypedDict/Pydantic)
    build_graph.py  # nodes + edges assembly, imports from /agents
    routing.py      # conditional edge / router logic if complex enough to isolate

/rag/                # retrieval-specific code, kept separate from agents
    ingest.py
    retriever.py
    vectorstore.py

/observability/      # ALL Langfuse tracing, metrics, and evaluation code lives here
    langfuse_client.py   # single shared Langfuse client instance, read from /config
    callbacks.py         # LangChain/LangGraph CallbackHandler wiring, attached once at graph build time
    decorators.py        # @observe decorators for tracing individual functions/tools
    evaluators.py        # LLM-as-judge + deterministic scorers, run against Langfuse traces/datasets
    metrics.py           # KPI aggregation (latency, cost/token usage, error rate) read by the dashboard

/guardrails/         # Basic guardrails layer — built on LLM Guard (open source, Protect AI)
    llm_guard_config.py  # scanner configuration (which scanners are enabled, thresholds)
    input_guard.py       # wraps LLM Guard input scanners: PromptInjection, Anonymize (PII), TokenLimit
    output_guard.py       # wraps LLM Guard output scanners: Toxicity, Secrets, Sensitive (PII), Relevance
    rbac.py               # role-based access checks, independent of LLM Guard
    validators.py         # any custom regex/schema checks not covered by LLM Guard scanners

/api/                # FastAPI/Node routes — THIN. No business logic here.
    routes/
    dependencies.py
    middleware.py

/config/             # settings, env loading, constants, logging setup
    settings.py
    logging_config.py   # single place that configures Python's logging module (handlers, formatters, log level from env)

/schemas/            # Pydantic/Zod models shared across layers
    <domain>.py

/tests/              # mirrors the top-level structure 1:1
    test_agents/
    test_tools/
    test_graph/
    test_api/
```

## Observability, evaluations & guardrails — mandatory for this project

**Observability (Langfuse):**
- Every LangGraph run must attach the Langfuse `CallbackHandler` from `/observability/callbacks.py` — never instantiate a Langfuse client or handler inline inside an agent or route.
- Every tool call and agent node should be wrapped or decorated so it shows up as its own span in the trace, not just one big blob per request. Use `/observability/decorators.py`'s `@observe` for this.
- Session IDs and user IDs must be passed into every trace so you can filter by session in the Langfuse UI during the demo.

**Application logging (Python `logging` module):**
- Logging is configured once, in `/config/logging_config.py` (handlers, formatter, level from an env var like `LOG_LEVEL`). Every other file calls `logging.getLogger(__name__)` — never configures handlers itself.
- Use levels correctly: `DEBUG` for verbose dev detail, `INFO` for normal lifecycle events (server start, agent run started/finished), `WARNING` for recoverable issues (a guardrail flagged but didn't block, a retry), `ERROR`/`EXCEPTION` for failures — use `logger.exception(...)` inside `except` blocks so the stack trace is captured.
- `/api/` middleware should log every request in and response out (status, latency, route) at `INFO`, and log unhandled exceptions at `ERROR` before returning a clean error response.
- Guardrail blocks and evaluation failures get **both**: a Langfuse score/event (for the demo dashboard) and a `logging` line (for debugging/ops) — the two are complementary, not a replacement for each other.
- Never log raw PII, secrets, or full prompts containing user data at `INFO` or above — if you need that detail for debugging, log it at `DEBUG` and make sure `DEBUG` isn't enabled in anything you'd screen-share.

**Evaluations:**
- `/observability/evaluators.py` holds both deterministic evaluators (schema validity, required-field checks, exact-match where applicable) and an LLM-as-judge evaluator for open-ended quality checks (helpfulness, groundedness against retrieved context).
- Evaluations run against Langfuse datasets/traces, not ad hoc — this is what lets you show "Agent KPI Dashboard" numbers that are actually backed by logged runs instead of eyeballed examples.
- At minimum: log a groundedness score for every RAG-backed response (does the answer track the retrieved context) and a task-success score for every agent run.

**Guardrails (LLM Guard):**
- Input scanning happens once, at the `/api/` boundary, via `/guardrails/input_guard.py` — before anything reaches an agent. Minimum scanners: `PromptInjection`, `Anonymize` (PII), `TokenLimit`.
- Output scanning happens once, before a response leaves `/api/`, via `/guardrails/output_guard.py` — minimum scanners: `Toxicity`, `Secrets`, `Sensitive` (PII on the way out too, in case a model echoes retrieved PII).
- Guardrail results (blocked/flagged/passed + which scanner triggered) get logged to Langfuse as scores on the trace, so a blocked request is visible in the same dashboard as everything else — don't let guardrail events disappear into a separate log file.
- Never call LLM Guard scanners inline inside an agent or tool file — always through the `/guardrails/` wrappers so scanner config stays in one place.

## Hard rules

1. **Prompts never live inline in code.** If you're about to write a multi-line string that's a system prompt, few-shot example, or instruction block — stop, put it in `/prompts/`, and import it with a loader function instead.
2. **Route handlers in `/api/` may only:** parse the request, call into `/agents` or `/graph`, and return the response. No prompt construction, no LLM calls, no business logic directly in a route.
3. **`/graph/build_graph.py` only wires nodes and edges.** It should read like a table of contents. If a routing function is more than ~10 lines, move it to `/graph/routing.py`.
4. **Each agent file in `/agents/` imports its prompt and tools — it does not define them.** An agent file should mostly be: load prompt → bind tools → define node function.
5. **Tools are single-purpose.** If a tool file is doing more than one distinct capability, split it.
6. **Observability code never gets duplicated per-agent.** All Langfuse callback handlers, tracing decorators, and eval hooks live in `/observability/` and get imported wherever needed.
7. **Guardrails (PII, RBAC) are middleware/decorators applied at the `/api/` or `/graph/` boundary, not scattered inline inside agent logic.**
8. **No bare `print()` statements in committed code.** Use `logging.getLogger(__name__)` from the module you're in; configuration lives only in `/config/logging_config.py`.
9. **Schemas are defined once in `/schemas/` and imported everywhere** — never redefine the same shape in two files.
10. **One new capability = one new file**, not a new function bolted onto an existing unrelated file. If unsure where something goes, ask which folder above it fits before writing it.

## Self-check before writing any file

Ask in this order:
- Is this prompt text? → `/prompts/`
- Is this a tool (does one thing, callable)? → `/tools/`
- Is this an agent/node definition? → `/agents/`
- Is this graph wiring (nodes/edges/state)? → `/graph/`
- Is this retrieval-specific? → `/rag/`
- Is this tracing/eval? → `/observability/`
- Is this validation/PII/access-control? → `/guardrails/`
- Is this a route? → `/api/` (thin only)
- Is this a shared data shape? → `/schemas/`

If code doesn't cleanly fit one of these, flag it to the user rather than guessing a location.
