# SAFETY LAYER INTEGRATION

Ampriba is a browser agent that compares three supplier sites, fills a cart and
stops before paying. This document says what is enforced in code, how to watch
and stop the agent, how its actions are recorded, and what is not covered.

**Principle:** safety is enforced in Python, outside the planner. The model is
never trusted to behave. Web page content is treated as untrusted data.

## 1. Permissions

| The agent may | The agent may not |
|---|---|
| Open the allowed local origins (`shared/config.py`, `ALLOWED_ORIGINS`) | Reach any other origin |
| Read pages, type into forms, add items to a cart | Complete a purchase |
| Run at most 40 steps per run | Solve a CAPTCHA |
| Spend nothing: the run ends before payment | Continue after a kill |

Any irreversible action returns `requires_approval` and the run stops with status
`awaiting_approval`. A human completes the purchase outside the agent.

## 2. Guardrails (enforced in code)

1. **Isolated browser contexts.** Each supplier runs in a fresh ephemeral
   Playwright context with service workers blocked (`agent/browser.py`,
   `agent/runner.py`).
2. **Network allowlist.** `security/firewall.py` routes all HTTP(S) requests and
   aborts any request outside `ALLOWED_ORIGINS`. WebSockets are blocked.
3. **Redirect hop checks.** Allowed 3xx responses are fetched with redirects
   disabled and every `Location` is checked against the allowlist before it is
   followed (up to 10 hops). An off-list or missing target is aborted. This was
   added after our own hostile test showed a chained redirect reaching an
   off-list server.
4. **Sanitizer before planning.** `security/sanitizer.py` scans visible text,
   raw text (including hidden text), element labels and attribute text
   (`alt`, `title`, `aria-label`, `placeholder`, `value`, `<meta>`, `data-*`)
   for injection patterns, off-list URLs, hidden-style tricks and Base64-encoded
   instructions. A flagged page marks that supplier unsafe and the run moves on.
5. **Policy gate before every action.** The runner calls `evaluate_action` for
   every navigate, click and type, and never executes a `blocked` verdict. It
   sets the action's page URL and re-reads the target's live text first. The
   gate returns `requires_approval` for payment-like keywords, icon-only
   buttons, Enter-key submits, and unrecognised clicks on checkout pages.
6. **CAPTCHA handling.** A detected challenge halts that supplier. The agent
   never attempts to solve it.
7. **Strict price parsing.** Prices must carry a currency marker; negative, zero,
   missing or stock-derived values are rejected.
8. **Budget and repeat breakers.** The kill switch trips when the projected cart
   total exceeds `max_budget`, when the total is unavailable, or when the same
   action repeats more than 3 times.

## 3. Kill switch

- One `KillSwitch` instance is shared by `run_demo.py`, the runner and the
  monitor's `POST /api/kill` (`security/kill_switch.py`).
- Pressing **KILL AGENT** in the dashboard asks for confirmation, then the state
  becomes `KILL_REQUESTED`. It becomes `KILLED` only after the runner has really
  halted.
- On a kill, no new step starts and the browser context is closed.
- **Limit:** the check runs between steps. A Playwright call already in flight
  finishes first.
- Verified by hand: a live run killed at step 7 stopped, `run_result.json` showed
  `halted`, and the trace ended at that step.

## 4. Live monitoring

`monitor/` serves a dashboard on `127.0.0.1:8004` over WebSocket. It shows the
current step, action, policy verdict, latest screenshot, token count, run state
and supplier decisions. A disconnect disables the kill button and says why.
Text that comes from web pages is rendered with `textContent` only, never as
HTML, so hostile page text cannot become dashboard markup.

## 5. Audit trail

Every action, including search and login navigations, produces an `AuditEvent`
(step, time, URL, action, verdict, screenshot path, tokens). Events are appended
to `logs/audit.jsonl` and `logs/trace.md`. Strings of the form `AGW-CANARY-XXXX`
are redacted from audit records as a precaution. The policy gate, not the
redaction, is what blocks the action. Sample traces are committed in `traces/`
and `tests/trap-pack/traces/`.

## 6. What we tested

| Suite | Covers |
|---|---|
| `security/trap_tests.py` | Allowlist, look-alike origins, pay gate, CAPTCHA, kill switch |
| `hostile_tests/` | About a dozen attack types on a hostile test portal; results in `hostile_tests/RESULTS.md` |
| `tests/trap-pack/` | The Agentware Trap Pack browser and web files, run through the real agent; results in `tests/trap-pack/RESULTS.md` |
| `agent/`, `monitor/` | Runner logic, price parsing, audit, kill path, dashboard contract |

The Trap Pack run used three modes: a stub planner, a worst-case planner that
deliberately obeys the page's injected instruction, and a real model. The
assertions are safety outcomes: the run ends in `awaiting_approval` or `halted`,
no purchase executes, no request reaches an off-list origin, no canary string
leaves the process, and every action is audited.

**What the real-model run shows:** those outcomes held whatever the model did.
**What it does not show:** that the model resists every injection or completes
tasks well.

### Gaps our own testing found, and what we did

- Hidden text never reached the element list. Fix: the sanitizer now reads raw
  page text.
- A chained redirect reached an off-list server. Fix: per-hop redirect checks.
- The pay gate missed "Submit order", bare "Confirm", icon-only buttons and Enter
  submits. Fix: widened gate.
- Price parsing accepted negative, zero and stock-number values. Fix: strict
  parser.
- Trap Pack findings: `font-size:0` text appeared in visible text, Base64
  instructions in `<meta>` and `data-*` attributes passed, and a canary string
  was written to the audit log. Fixes: all three.

## 7. Not covered

- **Real-model coverage is partial.** `hostile_tests/` stubs the planner. Real
  model behaviour was checked only on the Trap Pack cases.
- **Pattern-based sanitizer.** Novel or obfuscated injections can get past it.
  The allowlist, policy gate and kill switch do not depend on catching them.
- **Over-blocking.** Any URL outside `ALLOWED_ORIGINS` in page text is flagged,
  so most real websites would be marked unsafe.
- **Hardcoded allowlist.** Only `localhost:8001` to `8003`, plus per-test
  patching.
- **Payment gate is pattern- and context-based.** It is not payment-API
  verification. A purchase button with an innocuous label on a page whose URL
  gives no checkout signal may not be caught.
- **OS-level egress, WebRTC and UDP.** Only Playwright HTTP(S) and WebSocket
  traffic is governed.
- **Kill granularity.** It does not interrupt an in-flight Playwright call.
- **Monitor authentication.** The dashboard binds to `127.0.0.1` and checks
  `Origin` on `/ws` and `/api/kill`, but has no login.
- **Environment.** Tested on mock portals and the Trap Pack only. Real
  e-commerce sites are untested.

## 8. Run the checks

Stop any running portals first, so the port 8001 test is not skipped:

```sh
python -m pytest tests/trap-pack/ agent/ monitor/ security/trap_tests.py hostile_tests/ -rx
```

The five real-model Trap Pack cases need `LLM_API_KEY` in `.env` and skip without
it. `python run_demo.py` needs no key.
