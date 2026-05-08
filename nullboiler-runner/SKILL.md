---
name: nullboiler-runner
description: Use when the user wants to submit a workflow to a running NullBoiler orchestrator and get the result back, or asks to run a multi-step task ("run X then Y", "code-review this repo", "process these tickets"). Covers the full POST /runs → poll /runs/{id} → read step.output loop, idempotency, drain mode, and the most common failure modes.
---

# NullBoiler Runner

## Overview

NullBoiler accepts a JSON workflow over HTTP, dispatches its steps to
registered workers, and returns step outputs once the run completes.

**Core principle:** every NullBoiler interaction is a small loop —
`POST /runs`, then `GET /runs/{id}` until `status` is terminal, then
read `steps[].output` for each completed step.

The full HTTP contract is documented in OpenAPI at
[`docs/openapi.yaml`](https://github.com/nullclaw/nullboiler/blob/main/docs/openapi.yaml).
This skill is the operator-side recipe for the most common shapes.

## When to Use

**Use when:**

- The user asks to run a multi-step task and a NullBoiler instance is reachable.
- A workflow JSON already exists (in `nullboiler/workflows/` or supplied) and
  needs to be launched.
- The agent has a fan-out / fan-in / sequential chain that fits the NullBoiler
  step model (`task`, `route`, `interrupt`, `agent`, `send`, `transform`,
  `subgraph`).

**Don't use when:**

- There is no NullBoiler instance reachable. Run the task directly instead.
- The user wants a one-shot LLM call. NullBoiler is overhead — call the
  provider directly.
- Diagnosing a worker contract problem. Use `gap3-checker` instead.
- Reading metrics. Use `metrics-explainer` instead.

## Discover the instance

Default endpoints:

| Probe | Expected |
|---|---|
| `GET {base}/health` | `{"status":"ok","version":"...","active_runs":N,"total_workers":N}` |
| `GET {base}/workers` | Array of registered workers (must have at least one matching the workflow's `worker_tags`) |
| `GET {base}/metrics` | Prometheus exposition (no auth) |

If `active_runs` is unusually high (> 50) or `total_workers` is `0`, stop and
report — the instance is overloaded or has no executors.

Bearer token: if the operator configured `--api-token`, every endpoint except
`/health` and `/metrics` requires `Authorization: Bearer <token>`. Ask before
guessing.

## Submitting a run

Minimum POST body:

```json
{
  "steps": [
    {
      "id": "single-step",
      "type": "task",
      "prompt_template": "{{input.prompt}}"
    }
  ],
  "input": {
    "prompt": "say hi"
  }
}
```

Successful response (HTTP 201):

```json
{ "id": "ea25c0ac-...", "status": "running", "idempotent_replay": false }
```

### Idempotency

Always pass `Idempotency-Key` for any user-initiated run that could be
retried. Replays of the same payload return HTTP 200 with
`idempotent_replay: true`. Replays with a *different* payload return HTTP
409 — that is a bug in the caller, surface the error rather than retrying.

```bash
curl -sS -X POST "$BASE/runs" \
  -H 'Content-Type: application/json' \
  -H "Idempotency-Key: $(uuidgen)" \
  -d @workflow.json
```

### Drain mode

If `POST /runs` returns HTTP 503 with body `{"error":{"code":"draining",...}}`,
the orchestrator is shutting down. Do not retry — wait for the operator
to bring up a fresh instance.

## Polling for completion

```bash
while true; do
  status=$(curl -sS "$BASE/runs/$ID" | jq -r .status)
  case "$status" in
    completed|failed|cancelled|forked) break ;;
    *) sleep 1 ;;
  esac
done
```

Terminal statuses are `completed | failed | cancelled | forked`. Anything
else (`pending | running | interrupted`) means keep polling.

For long-running runs prefer Server-Sent Events:
`GET {base}/runs/{id}/stream` returns the same event stream as
`GET /runs/{id}/events` but in real time.

## Reading the result

`GET /runs/{id}` returns the run with `steps[]` embedded:

```json
{
  "id": "...",
  "status": "completed",
  "steps": [
    {
      "id": "...",
      "def_step_id": "single-step",
      "status": "completed",
      "output": { "...": "step-type-specific" }
    }
  ]
}
```

Look up the step you care about by `def_step_id` (the one you set in your
workflow), not by index — strategies like `parallel` may reorder.

For richer detail use `GET /runs/{id}/steps` which returns the array
without the run wrapper.

## Workflow shape — the parts that matter

| Field on each step | Meaning |
|---|---|
| `id` (required) | Unique within the workflow. `def_step_id` in responses. |
| `type` | `task` (default), `agent`, `route`, `interrupt`, `send`, `transform`, `subgraph`. |
| `depends_on` | Array of `id`s. Step is `pending` until all dependencies finish `completed`. |
| `worker_tags` | Constrain dispatch to workers with all listed tags. |
| `prompt_template` | For `task` and `agent` steps. May reference `{{input.X}}` and `{{state.X}}`. |
| `retry.max_attempts` | Default 1. Set higher for transient-failure-prone steps. |
| `timeout_ms` | Per-step. Default 300_000 (5 minutes). |

Top-level `strategy: "parallel"` or `"sequential"` rewrites `depends_on`
automatically — handy for fan-out without manually wiring deps.

## Common mistakes to surface

| Symptom | Likely cause |
|---|---|
| HTTP 400 `missing required field: steps` | Empty workflow. Workflows need ≥ 1 step. |
| HTTP 400 `cannot use depends_on with strategy` | You set both `strategy: parallel` and explicit `depends_on` — pick one. |
| HTTP 409 idempotency conflict | Same key, different body. The caller is buggy. |
| Step `error_text: "worker acknowledged request but returned no synchronous output"` | Worker contract violation — see [Gap 3 in nullclaw integration-analysis.md](https://github.com/nullclaw/nullclaw/blob/main/docs/integration-analysis.md). Use `gap3-checker` to diagnose. |
| Step stays in `pending` forever | No worker matches its `worker_tags`. Check `GET /workers`. |

## Minimal end-to-end example

```bash
BASE=http://localhost:8080
TOKEN=                         # set if --api-token configured
H="-H Content-Type:application/json"
[ -n "$TOKEN" ] && H="$H -H Authorization:Bearer\\ $TOKEN"

# Submit
RUN_ID=$(curl -sS $H -X POST "$BASE/runs" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"steps":[{"id":"hello","type":"task","prompt_template":"reply HI"}],"input":{}}' \
  | jq -r .id)

# Poll
while [ "$(curl -sS $H "$BASE/runs/$RUN_ID" | jq -r .status)" != "completed" ]; do
  sleep 1
done

# Read
curl -sS $H "$BASE/runs/$RUN_ID" | jq '.steps[] | {id: .def_step_id, status, output}'
```

## See also

- [`gap3-checker`](../gap3-checker/) — when a step fails with the worker-contract
  error, run this against the worker URL.
- [`metrics-explainer`](../metrics-explainer/) — when a run hangs and you want
  to know whether the orchestrator is healthy from the counters.
- The full HTTP contract: [`nullboiler/docs/openapi.yaml`](https://github.com/nullclaw/nullboiler/blob/main/docs/openapi.yaml).
