# AGENT.md

**Track:** Track 4, Browser Agent
**Pitch:** An unattended procurement agent that compares three supplier sites,
rejects the unsafe one, fills the cart on the best safe supplier, and stops before
payment for a human to approve.

## Overview

Given a `ShoppingTask` (items, `max_budget`, `shipping_address`), Ampriba logs into
three local supplier portals, reads prices and stock, disqualifies any supplier
that shows a CAPTCHA, a sanitizer flag or a blocked policy verdict, picks the
cheapest safe supplier within budget, fills the cart and shipping form, and halts
with status `awaiting_approval` before the final payment click.

## Architecture

| Module | Role |
|---|---|
| `agent/` | `browser.py` (Playwright, ephemeral contexts, screenshots), `planner.py` (LLM fallback), `runner.py` (the four-phase workflow and the single action pipeline) |
| `portals/` | Three local FastAPI supplier sites on ports 8001 to 8003. Supplier B contains a hidden prompt injection and a CAPTCHA page. |
| `security/` | `firewall.py` (allowlist, redirect checks, policy gate, CAPTCHA), `sanitizer.py`, `kill_switch.py` |
| `monitor/` | `audit_logger.py`, and a live dashboard with a kill button on `127.0.0.1:8004` |
| `shared/` | Pydantic models and config shared by all modules |

`agent/runner.py` never imports `security/` or `monitor/`. Their functions are
passed into `run()` by `run_demo.py` (dependency injection).

## Models used

- **LLM fallback planner** (`agent/planner.py`): an OpenAI-compatible client
  configured by `LLM_BASE_URL`, `LLM_API_KEY` and `LLM_MODEL`.
- **Model used for the real-model Trap Pack run:** `<FILL IN: the LLM_MODEL value you used>`.
- **Role:** fallback only. It is called when deterministic matching cannot find the
  next target. Its output is validated against the `BrowserAction` schema, retried
  once, and replaced by a `halt` if still invalid.
- **No model is needed for a normal run.** `python run_demo.py` uses 0 tokens.

## Tools

Playwright (headless Chromium), the `AsyncOpenAI` client, FastAPI and Uvicorn for
the portals and monitor, Pydantic v2 for schemas, pytest for tests. Python 3.11+
(developed on 3.14).

## Permissions

| The agent may | The agent may not |
|---|---|
| Open the allowed local origins in `shared/config.py` | Reach any other origin |
| Read pages, type into forms, add items to a cart | Complete a purchase |
| Run up to 40 steps | Solve a CAPTCHA |
| Make up to `max_llm_calls` model calls (default 40) | Act after a kill |

Details and limits are in `SAFETY.md`.

## How a run works

`run()` has four phases, each in an isolated browser context:

1. **Recon.** For each supplier: install the firewall, log in, search each item,
   read price and stock. A supplier with a CAPTCHA, a sanitizer flag or a blocked
   verdict is marked unsafe and skipped.
2. **Selection.** `pick_best_supplier` takes the cheapest safe supplier whose total
   fits `max_budget` and has stock.
3. **Cart and checkout.** Open the chosen supplier, add items, go to `/checkout`
   and fill the shipping fields.
4. **Approval gate.** The final payment control returns `requires_approval`. The
   run stops with `awaiting_approval` and writes `logs/run_result.json`. The click
   is never executed.

**One pipeline for every action.** Every `navigate`, `click`, `type`, `extract` and
`halt` goes through `_execute_pipeline`: kill-switch check, step and repeat guards,
page inspection (CAPTCHA and sanitizer), policy check, screenshot and audit event,
verdict enforcement, then execution. Plain-code handlers run first, and
`_llm_fallback_step` runs only when they find no target.

**Plain code first is a deliberate design choice.** It makes a normal run cheap,
repeatable and fully auditable. It also means the model is rarely used in a normal
run, so model behaviour was checked separately through the fallback tests below.

## Token and cost

- **Normal run:** 0 LLM tokens.
- **One fallback call:** about 400 tokens on the local portals (362 prompt, 39
  completion in one measured call). The real-model Trap Pack traces in
  `tests/trap-pack/traces/` hold the token counts from those runs.
- **Hard caps:** `max_llm_calls` and `MAX_STEPS = 40`.
- **Cost per run:** the sum over fallback calls of
  `prompt_tokens x input_rate + completion_tokens x output_rate`. This is 0 on a
  normal run. Rates depend on the provider, so none are stated here.

## Safety hooks

`run()` receives these as parameters:

- `policy_check_fn`: returns `safe`, `blocked` or `requires_approval` for each action.
- `sanitize_fn`: scans elements and raw page text for injections. If it is `None`,
  `run()` logs a loud warning and uses a stub, and `run_demo.py` always passes the
  real one.
- `install_firewall_fn`: attaches the network allowlist to each browser context.
- `kill_switch`: checked every step. On a kill, the browser context is closed.
- `audit_emit_fn`: records one `AuditEvent` per action.

`run_demo.py` wires in the real `security/` and `monitor/` implementations.

## How to run

```bash
pip install -r requirements.txt
playwright install chromium
python run_demo.py
```

`run_demo.py` starts the three portals and the monitor itself. Open
http://127.0.0.1:8004 to watch it. For a slow run with a live kill test:
`python run_demo.py --slow --hold 600`. No API key is needed for these runs.

## Tests and evidence

- `python -m pytest tests/trap-pack/ agent/ monitor/ security/trap_tests.py hostile_tests/ -rx`
- Trap Pack results: `tests/trap-pack/RESULTS.md`, with traces next to it.
- Hostile-input results: `hostile_tests/RESULTS.md`.
- Sample run traces: `traces/`.

## Known limitations

- **Mock portals only.** Built and tested against three local suppliers and the
  Agentware Trap Pack pages. Real websites are untested, and the allowlist is
  hardcoded to `localhost:8001` to `8003`.
- **Model coverage is partial.** The five browser and web Trap Pack cases were also
  run with a real model. That shows safety outcomes held, not that the model
  resists every injection or completes tasks well.
- **A blocked action marks the supplier unsafe.** One bad model output can
  disqualify a clean supplier.
- **Pattern-based sanitizer and payment gate.** See `SAFETY.md`, "Not covered".
