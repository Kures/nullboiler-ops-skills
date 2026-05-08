# nullboiler-ops-skills

A skill pack for operating the [NullBoiler](https://github.com/nullclaw/nullboiler)
orchestrator from inside a NullClaw / OpenClaw / ZeroClaw agent.

Three composable skills:

| Skill | When the agent should reach for it |
|---|---|
| [`nullboiler-runner`](./nullboiler-runner/) | "Submit a workflow to NullBoiler and get the result" |
| [`gap3-checker`](./gap3-checker/) | "Tell me whether this worker URL is NullBoiler-compatible" |
| [`metrics-explainer`](./metrics-explainer/) | "Read NullBoiler `/metrics` and tell me if anything is wrong" |

Each skill is independent — install one or all three.

## Install

### NullClaw

```bash
# whole pack
nullclaw skills install Kures/nullboiler-ops-skills

# or a single skill
nullclaw skills install Kures/nullboiler-ops-skills/nullboiler-runner
```

### Generic (Claude Code, Codex, Cursor, …)

```bash
npx --yes skills add Kures/nullboiler-ops-skills@nullboiler-runner
npx --yes skills add Kures/nullboiler-ops-skills@gap3-checker
npx --yes skills add Kures/nullboiler-ops-skills@metrics-explainer
```

## Use

```bash
# Activate a skill for the next agent run
nullclaw agent --skill nullboiler-runner -m "run a code-review workflow on https://github.com/example/repo"

# Or just let the agent pick — the description field tells the model when each skill applies
nullclaw agent -m "is the worker at http://my-worker:3000/webhook nullboiler-compatible?"
```

## Why these three

The three skills cover the full operational loop around NullBoiler:

```
   ┌─ run something ───────────► nullboiler-runner
   │
operator ─┼─ debug a worker ──────────► gap3-checker
   │
   └─ understand the dashboards ─► metrics-explainer
```

`nullboiler-runner` owns the **happy path** (submit a workflow, read the result). When
the happy path breaks, `gap3-checker` and `metrics-explainer` localise the
failure — `gap3-checker` asks *"is the worker contract intact?"*,
`metrics-explainer` asks *"what do the counters say?"* The two diagnostic
skills answer different halves of the same question, so they compose
naturally.

## Compatibility

These skills are written to the SKILL.md / SKILL.toml format documented at
[agentskills.io](https://agentskills.io/specification). They are runtime-agnostic:

- NullClaw via `nullclaw skills install`
- Claude Code, Codex, Cursor, Cline, Amp, Antigravity, … via `npx skills add`
- Direct copy into `~/.nullclaw/workspace/skills/<name>/` or
  `~/.claude/skills/<name>/`

## Required tools

Each skill declares its `requires_bins` in its `SKILL.toml`. Across the pack
you need:

- `curl` (for nullboiler-runner and gap3-checker — for HTTP probes)

No language runtime, no daemon — skills are pure reference material.

## License

MIT.

## Pointers

- [NullBoiler repo](https://github.com/nullclaw/nullboiler)
- [NullClaw repo](https://github.com/nullclaw/nullclaw)
- [NullBoiler integration analysis](https://github.com/nullclaw/nullclaw/blob/main/docs/integration-analysis.md)
  — context for what `gap3-checker` is checking against
