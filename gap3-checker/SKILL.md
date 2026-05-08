---
name: gap3-checker
description: 'Use when the user wants to verify that a worker URL is compatible with the NullBoiler dispatch contract, or when NullBoiler runs are failing with the "worker acknowledged request but returned no synchronous output" error. Probes the worker''s /health and /webhook endpoints and returns one of four verdicts (compatible / async-only / unauthenticated / unreachable) with the exact root cause.'
---

# Gap 3 Checker

## Overview

NullBoiler dispatches steps to workers via `POST {worker_url}/webhook` and
expects a **synchronous** response of shape:

```json
{ "status": "ok", "response": "...", "thread_events": [...] }
```

A worker that returns `{"status":"received"}` (an async ack) breaks the
dispatch contract. NullBoiler marks every such step as failed with
`error_text: "worker acknowledged request but returned no synchronous output"`.

This is **Gap 3 — HIGH PRIORITY** in
[`nullclaw/docs/integration-analysis.md`](https://github.com/nullclaw/nullclaw/blob/main/docs/integration-analysis.md):
the default `nullclaw gateway` runtime returns the async form because its
`/webhook` is wired into the channel event bus, never the synchronous
session manager. NullBoiler dashboards visualise the gap as 100% dispatch
failure ratio overlaid on 0% health-check failure ratio.

**Core principle:** prove the contract end-to-end with two HTTP calls.
`/health` answers *"is the worker reachable?"*, `/webhook` answers *"is
the response shape correct?"*. They diagnose **different** halves of the
same bug; never conflate them.

## When to Use

**Use when:**

- A NullBoiler run failed with the `no synchronous output` error.
- Adding a new worker and want to verify it before registering with
  `POST /workers`.
- A user reports "my worker connects but jobs don't finish" and you need
  to localise.

**Don't use when:**

- The worker is clearly reachable AND finishing jobs — nothing to debug.
- The user wants to *fix* the gap, not diagnose it. The fix lives in the
  worker code (e.g. nullclaw needs a `POST /api/worker` endpoint that
  takes the `session_mgr_opt` path); see [the integration analysis
  document](https://github.com/nullclaw/nullclaw/blob/main/docs/integration-analysis.md)
  for a roadmap.

## Probe sequence

Given:

- `WORKER_URL` — e.g. `http://nullclaw:3000/webhook`
- `BEARER` — the `token` from the worker config in `nullboiler.config.json`

### Step 1 — health

```bash
HEALTH_URL=$(echo "$WORKER_URL" | sed 's|/webhook$|/health|')
curl -sS -o /tmp/h.body -w '%{http_code}' "$HEALTH_URL"
```

| HTTP code | Meaning |
|---|---|
| 200 | Worker reachable. Continue to Step 2. |
| 401 / 403 | Worker requires auth on `/health` (unusual). Try with `Authorization: Bearer $BEARER`. |
| 000 / connection refused | **Verdict: `unreachable`.** Wrong URL, worker not running, or DNS/network issue. Stop. |
| 5xx | Worker process is up but broken. Report and stop. |

### Step 2 — webhook contract

```bash
RESP=$(curl -sS --max-time 30 -X POST "$WORKER_URL" \
  -H 'Content-Type: application/json' \
  -H "Authorization: Bearer $BEARER" \
  -d '{"message":"contract probe","text":"contract probe","session_key":"gap3-probe","session_id":"gap3-probe"}')

echo "$RESP" | jq .
```

Verdict from `RESP`:

| Response shape | Verdict | Explanation |
|---|---|---|
| `{"status":"ok","response":"...",...}` | **`compatible`** | Worker speaks the documented synchronous contract. Safe to register with NullBoiler. |
| `{"status":"received"}` (no `response`) | **`async-only`** | Gap 3 from `integration-analysis.md`. Worker received the request and queued it asynchronously. NullBoiler will mark every dispatched step as failed. The fix is in the worker, not in NullBoiler. |
| `{"error":"unauthorized"}` (HTTP 401) | **`unauthenticated`** | Bearer token does not match the worker's `paired_tokens` config. Re-check both sides. |
| `{"error":"rate limited"}` (HTTP 429) | **`compatible`** but rate-limited. The contract is correct; NullBoiler will see successes once load drops. |
| Empty body / connection reset | **`unreachable`** at the HTTP layer despite passing health probe — likely a hostname-vs-IP issue (e.g. NullClaw rejects `http://ollama:11434` in its config validator and substitutes `host.docker.internal:11434` — same applies to other names). |

### Step 3 — corroborate via NullBoiler if available

If `BASE` for a NullBoiler instance is reachable:

```bash
curl -sS "$BASE/workers" | jq '.[] | {id, url, status, consecutive_failures, last_error_text}'
```

A worker that the probe found `async-only` will show
`consecutive_failures > 0` (or eventually `status: "dead"`) here, with
`last_error_text` referencing the contract error. That cross-check
confirms the verdict.

## Reporting back

Output template:

```
Verdict: <compatible|async-only|unauthenticated|unreachable>

Worker URL: <url>
Health probe:    <status_code>
Webhook probe:   <status_code> body=<short summary>

Diagnosis:
  <one paragraph: what the response means in NullBoiler dispatch terms>

Action:
  <one or two concrete next steps>
```

Always end with a concrete action. "It's broken" is not enough; the user
needs to know whether to (a) fix worker config, (b) fix the worker code,
(c) point NullBoiler at a different worker, or (d) wait for upstream fix.

## Anti-patterns

**Don't:**

- Conclude `compatible` from a 200 on `/health` alone. Health passing while
  webhook returns `received` is the headline failure mode of Gap 3 — that
  is precisely what the dashboards and counters surface.
- Assume `unreachable` after a single connection error. Retry once with a
  longer timeout (`--max-time 30`) to rule out a slow start.
- Treat `unauthenticated` as a NullBoiler bug. The token must be set
  on **both** sides — `nullboiler.config.json:workers[].token` and
  `nullclaw.config.json:gateway.paired_tokens`.

## See also

- [`nullboiler-runner`](../nullboiler-runner/) — when a worker is `compatible`,
  run a workflow through it.
- [`metrics-explainer`](../metrics-explainer/) — when several workers exist,
  the orchestrator's `worker_dispatch_*` counters tell you which one is
  bad.
- [`nullclaw/docs/integration-analysis.md`](https://github.com/nullclaw/nullclaw/blob/main/docs/integration-analysis.md)
  — the maintainer document that names this gap.
