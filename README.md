# FrilRelay

A local-first tool planned for sequential AI coding agent handoffs.

FrilRelay aims to run one coding agent at a time, preserve the work in progress, and pass a concise continuation prompt to the next agent when a configurable usage threshold is reached. The goal is to reduce coordination overhead while keeping the repository state intact.

## Status

**Planned / pre-development.** This repository currently contains project documentation only. No CLI or provider integrations are available yet.

## Goals

- Run at most one active coding agent per job.
- Support handoffs between Claude Code and Codex as the initial scope.
- Save the goal, decisions, changed files, verification results, blockers, and next steps in a portable handoff prompt.
- Preserve the working tree and avoid overwriting user changes.
- Allow configurable usage thresholds, with explicit handling when usage data is unavailable.
- Stop safely when the goal is complete, a budget is reached, or no eligible agent is available.

## Intended workflow

1. Start one agent with the task and project instructions.
2. Monitor supported usage signals outside the agent.
3. At the configured threshold, request a checkpoint and stop the current agent at a safe boundary.
4. Start the next eligible agent with the checkpoint and current repository state.
5. Continue until the task is verified or a stop condition is reached.

A remaining-usage threshold of 90% means switching after approximately 10% of the measured allowance has been used. Provider quotas and context-window capacity are separate metrics. Available signals depend on each provider and plan.

## Roadmap

### P0 — Sequential handoff

- Claude Code and Codex CLI adapters
- Single active agent per job
- Checkpoints and continuation prompts
- Safe stop and resume with working-tree preservation

### P1 — Usage monitoring

- Provider-specific usage readers where supported
- Configurable thresholds, reset awareness, and switch limits
- Graceful handling of unavailable or stale usage data
- Explicit billing configuration and no automatic paid fallback

### P2 — Operator experience

- Local run history and status
- Handoff prompt preview
- Optional notifications and additional adapters

## Principles

FrilRelay should use supported provider interfaces and respect provider terms and limits. It should not require agents to hold ongoing conversations with each other or silently change billing modes. Checkpoints should exclude credentials and other secrets.

## License

[MIT](LICENSE)
