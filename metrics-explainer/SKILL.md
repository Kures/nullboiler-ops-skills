---
name: metrics-explainer
description: Use when the user wants to know whether a NullBoiler instance is healthy from its `/metrics` exposition, asks "what's wrong with the orchestrator?", or wants the counter values translated into plain-English operational status. Reads the 11 counters NullBoiler exposes, computes the four operationally meaningful ratios, and gives a verdict + drill-down pointer.
---

# NullBoiler Metrics Explainer

## Overview

NullBoiler ships 11 Prometheus counters at `GET {base}/metrics` (no auth).
Counters by themselves are not actionable — what matters is **rates** and
**ratios** over a window.

**Core principle:** translate raw `total` counters into four
operational signals — *traffic, throughput, dispatch reliability, worker
liveness* — and report each with a thumbs-up / thumbs-down + a one-line
explanation. Don't dump numbers without interpretation.

The counters and their semantics are documented in
[`dashboards/README.md`](https://github.com/nullclaw/nullboiler/blob/main/dashboards/README.md)
and visualised in `dashboards/grafana/`. This skill is the textual mirror
of the same material — useful when there's no Grafana but the user still
wants the headline.

## When to Use

**Use when:**

- The user asks "is NullBoiler healthy?" or "anything wrong with the orchestrator?".
- Investigating a failed run and want to know whether the orchestrator
  itself is the culprit before blaming the workflow.
- Producing a quick status summary for a chat message / alert / standup.

**Don't use when:**

- Diagnosing a specific worker contract — use `gap3-checker`.
- Submitting a run — use `nullboiler-runner`.
- Long-form analysis. Open Grafana and use the dashboards instead;
  panels show time series, this skill only sees a single moment.

## The 11 counters

| Counter | What it counts |
|---|---|
| `nullboiler_http_requests_total` | every HTTP request handled by the API |
| `nullboiler_runs_created_total` | runs accepted by `POST /runs` (excluding idempotent replays) |
| `nullboiler_runs_idempotent_replays_total` | replays of an existing run because of a matching `Idempotency-Key` |
| `nullboiler_steps_claimed_total` | steps dispatched to workers |
| `nullboiler_steps_retry_scheduled_total` | steps scheduled for a retry attempt |
| `nullboiler_worker_dispatch_success_total` | worker `/webhook` responded with the correct sync shape |
| `nullboiler_worker_dispatch_failure_total` | worker `/webhook` failed (network, timeout, contract violation) |
| `nullboiler_worker_health_checks_total` | health probes performed |
| `nullboiler_worker_health_failures_total` | health probes that did NOT return 2xx |
| `nullboiler_callback_sent_total` | run-lifecycle webhook callbacks fired |
| `nullboiler_callback_failed_total` | callback HTTP attempts that failed |

All are monotonic counters. They start at zero on process restart.

## Procedure

### Step 1 — fetch

```bash
SNAPSHOT=$(curl -sS --max-time 5 "$BASE/metrics" | grep -v '^#' | grep -v '^$')
echo "$SNAPSHOT"
```

If the `curl` fails, report **`unreachable`** and stop. Don't speculate
about the orchestrator's health when we can't even fetch its metrics.

### Step 2 — extract the four signals

```bash
val() { echo "$SNAPSHOT" | awk -v k="$1" '$1==k { print $2 }'; }

# Cumulative since process start
HTTP=$(val nullboiler_http_requests_total)
RUNS=$(val nullboiler_runs_created_total)
REPLAYS=$(val nullboiler_runs_idempotent_replays_total)
CLAIMED=$(val nullboiler_steps_claimed_total)
DISP_OK=$(val nullboiler_worker_dispatch_success_total)
DISP_FAIL=$(val nullboiler_worker_dispatch_failure_total)
HEALTH=$(val nullboiler_worker_health_checks_total)
HEALTH_FAIL=$(val nullboiler_worker_health_failures_total)
```

### Step 3 — compute and judge

For each signal, apply the rule below. Counters are cumulative since
process restart, so these are **lifetime** ratios — useful as a coarse
"how has it been doing" check, not as instantaneous health. For
instantaneous health, use Grafana with `rate(... [5m])`.

| Signal | Ratio (or counter) | Verdict |
|---|---|---|
| **Traffic** | `HTTP` | `0` → "no one is talking to it (idle)". Otherwise → "receiving traffic". |
| **Throughput** | `RUNS` | `0` and `HTTP > 0` → "receiving traffic but no runs created — calls are misshaped (4xx)". Otherwise → number per minute since start. |
| **Dispatch reliability** | `DISP_FAIL / max(DISP_OK + DISP_FAIL, 1)` | 0% → "all dispatches succeed". > 30% → ⚠️ "dispatch failing — investigate worker contract or worker liveness". 100% with `DISP_OK = 0` → 🚨 "every dispatch fails — likely a worker contract violation; run `gap3-checker` against the worker URL". |
| **Worker liveness** | `HEALTH_FAIL / max(HEALTH, 1)` | 0% → "all probes pass". > 20% → ⚠️ "worker failing health probes — likely down, draining, or hitting a circuit-breaker." |

### Step 4 — disambiguate

If **dispatch reliability** AND **worker liveness** are both bad, the
worker is down — that's enough to know.

If **dispatch reliability** is bad but **worker liveness** is fine, the
worker is *reachable* but *its `/webhook` response shape is wrong*.
This is the canonical Gap 3 fingerprint:

```
worker_health_checks_total       ──► up   (probe returns 200)
worker_dispatch_failure_total    ──► up   (POST /webhook returns wrong shape)
worker_dispatch_success_total    ──► flat
```

In that case, recommend running `gap3-checker` against the worker URL
to confirm.

If `replays / (runs + replays) > 90%`, the caller is hammering with the
same idempotency key — usually a misconfigured retry loop upstream. Not
a NullBoiler bug.

## Output template

```
NullBoiler at <BASE> — quick read

Traffic       : <verdict + 1 number>
Throughput    : <verdict + 1 number>
Dispatch      : <verdict + ratio>
Worker liveness: <verdict + ratio>

Bottom line:
  <one sentence — green / yellow / red and the single most likely cause>

Drill-down:
  <Grafana URL if available, otherwise pointer to dashboards/README.md>
```

Always include a one-sentence "bottom line" — operators reading this in
a chat want a verdict, not a table to interpret.

## Anti-patterns

**Don't:**

- Print all 11 counters and let the user figure it out.
- Compute lifetime ratios and call them "current" — they reflect the
  full uptime of the process.
- Conclude "everything is fine" just because nothing is on fire. Idle is
  a state, but if `HTTP > 0 && RUNS == 0`, *something* is misshaped.
- Recommend Prometheus query language to a user who asked a yes/no
  question — only recommend Grafana / promtool when the next action is
  drill-down.

## See also

- [`gap3-checker`](../gap3-checker/) — when dispatch is failing, run this
  against each worker URL to localise.
- [`nullboiler-runner`](../nullboiler-runner/) — once metrics look healthy,
  submit the workflow.
- [`nullboiler/dashboards/README.md`](https://github.com/nullclaw/nullboiler/blob/main/dashboards/README.md)
  — full panel-by-panel guide (this skill is the headline-only version).
