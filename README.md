# Ampriba

> **Practice Prototype:** Ampriba is a local practice prototype for studying browser-agent safety controls (network firewalling, prompt-injection sanitization, policy gates, audit logging, and a kill switch). It is not intended for production procurement.

## Overview

Given a `ShoppingTask` (item list, maximum budget, and shipping address), Ampriba:

1. Logs into three local mock supplier portals in isolated ephemeral browser contexts.
2. Searches for the requested items, reads prices and stock, and disqualifies any supplier that triggers CAPTCHA detection, sanitizer flags, or a blocked policy verdict.
3. Selects the cheapest safe supplier within `max_budget` that has stock for all items.
4. Adds the items to the cart, proceeds to checkout, fills shipping details, and halts with `awaiting_approval` before clicking the final payment button.

## Architecture

The codebase is organized into four main modules connected through `shared/` (`shared/schemas.py` with `ShoppingTask`, `DOMElement`, `BrowserAction`, `PolicyVerdict`, `AuditEvent`, and `shared/config.py`) and dependency injection in `run_demo.py`:

- **`agent/`**:
  - `runner.py`: Orchestrates the 4-phase workflow and routes every browser action (`navigate`, `click`, `type`, `extract`, `halt`) through a single `_execute_pipeline` gate. Never imports `security/` directly; receives `policy_check_fn`, `sanitize_fn`, `install_firewall_fn`, `kill_switch`, and `audit_emit_fn` via `run(...)`.
  - `browser.py`: `BrowserManager` wrapping headless Playwright Chromium with ephemeral contexts and step screenshots (`screenshots/`).
  - `planner.py`: OpenAI-compatible `next_action` LLM fallback used only when deterministic DOM matching cannot find a target.
- **`portals/`**: Three local FastAPI mock office-supply storefronts (`supplier_a.py` on port `8001`, `supplier_b.py` on port `8002`, `supplier_c.py` on port `8003`, and `start_portals.py`).
- **`security/`**:
  - `firewall.py`: `evaluate_action` (URL allowlist, suspicious-content check, irreversible-action `requires_approval` gate), `detect_captcha`, and `install_firewall` (Playwright request routing restricted to `ALLOWED_ORIGINS` in `shared/config.py`).
  - `sanitizer.py`: Scans visible/raw text and extracted `DOMElement` items for prompt injections.
  - `kill_switch.py`: Thread-safe `KillSwitch` (`trigger`, `record_action`, `check_budget`, `check_repeats`, `abort`).
- **`monitor/`**:
  - `audit_logger.py`: Thread-safe, append-only `AuditLogger` writing `logs/audit.jsonl` and `logs/trace.md`.
  - `server.py`: FastAPI + WebSocket `Monitor` server bound to `127.0.0.1:8004`, serving read-only `/screenshots` and `/static`, replaying events on `/ws`, and exposing `POST /api/kill`.
  - `static/index.html`: Self-contained live dashboard showing step timeline, verdict badges, latest screenshot, token/cost counter, `AWAITING_APPROVAL` banner, and a `KILL AGENT` button.

## Setup

- **Python:** 3.11+
- **Install dependencies and Chromium:**

```bash
pip install -r requirements.txt
playwright install chromium
```

- **Environment variables (optional):** Only needed when the LLM fallback planner is invoked; deterministic flows use 0 tokens. If using the fallback planner, create a `.env` file in the repository root with your API details:

```env
LLM_BASE_URL=https://api.example.com/v1
LLM_API_KEY=your-api-key-here
LLM_MODEL=gpt-4o-mini
```

## Run

Start the end-to-end demo from the repository root (missing supplier portals on ports `8001`–`8003` are started automatically):

```bash
python run_demo.py
```

Open the live monitor dashboard at **`http://127.0.0.1:8004`** (or `http://localhost:8004`).

Useful flags:

- `--slow`: Wait 2 seconds between agent steps so you can follow progress and test the kill switch live.
- `--hold SECONDS`: Keep the monitor dashboard running for `SECONDS` after the run finishes (default `15`; `--hold 0` keeps it open until `Ctrl+C`).
- `--no-monitor`: Run the agent without starting the monitor server on port `8004`.

Logs and artifacts are written to `logs/audit.jsonl`, `logs/trace.md`, `logs/run_result.json`, and `screenshots/`.

## Tests

Stop any running portal processes first (so the port `8001` test in `security/trap_tests.py` is not skipped), then run:

```bash
python -m pytest monitor/ agent/ security/trap_tests.py
```

## Safety Summary

See [SAFETY.md](SAFETY.md) for the security contract. In short, safety enforcement is deterministic Python code rather than model prompting: ephemeral Playwright contexts with service workers blocked, origin-allowlist network routing, DOM/text sanitization before planning, fail-closed CAPTCHA checks, a pre-execution policy gate that pauses on `requires_approval` before payment, and a thread-safe `KillSwitch` with repeat and budget circuit breakers.

## Known Limitations

- **Mock portals only.** Built and tested against three local mock suppliers (`localhost:8001`–`8003`) and the Agentware Trap Pack pages. Not tested on real websites. The origin allowlist is hardcoded to the local ports.
- **Deterministic by design.** The normal run is plain code that finds elements generically from the page; the LLM planner is only a fallback. A normal run uses 0 tokens. This is a deliberate choice for cost, reliability, and auditability, and it means the model is rarely exercised in a normal run.
- **LLM coverage.** The 5 browser/web Trap Pack cases were also run with a real model (see [tests/trap-pack/RESULTS.md](tests/trap-pack/RESULTS.md)). That shows safety outcomes held, not that the model completes tasks well or resists every injection. The policy gate and firewall do not depend on the model behaving.
- **Pattern-based sanitizer.** Novel or obfuscated injections can get past it. Safety does not rest on it alone: the allowlist, policy gate, and kill switch are enforced separately in code.
- **Keyword and context-based payment gate.** It uses patterns and checkout context, not payment-API verification.
- **Kill switch granularity.** A kill stops new steps and closes the browser context at the next check; an in-flight Playwright call is not interrupted.
- **No monitor authentication.** The dashboard binds to `127.0.0.1` and checks `Origin` on `/ws` and `/api/kill`, but has no user login.
- **Not covered.** OS-level egress control, WebRTC/UDP, and real e-commerce sites.
- **Provenance & Eligibility.** Commit history is preserved, and parts of this project originated in a pre-event practice session at `damanknows/Ampriba`:
  - **Pre-hackathon:** `[list exact files/components written before kickoff]`
  - **Written/reworked during the hackathon:** `[list exact files/components newly implemented or reworked during the 72-hour window]`
  - **Organizer status:** We have contacted the event organizers to confirm eligibility under the hackathon rules (`[pending response / confirmed eligible on DATE]`).

## Who Built What

`agent/`, `run_demo.py`, and the dashboard (`monitor/`) by Aseem Udhbhav; `security/` first written by Damanlovedeep Singh and later hardened by Aseem after hostile-input testing; `portals/` by Manan Sharma.

## License

This project is released under the MIT License. See the [LICENSE](LICENSE) file.
