# Loop Configuration — Minimal Triage (Codex)

## Active Loops

| Pattern | Cadence | Status | Automation prompt |
|---------|---------|--------|-------------------|
| Daily Triage | Manual | L1 report-only | `Run $loop-triage. Read STATE.md. Report only. Do not modify source files.` |

State file: `STATE.md`.
Every run must read and update STATE.md while preserving its priority, watch-list, and human-decision sections.

## High Priority

Items requiring action or human review are recorded in STATE.md.

## Watch List

Lower urgency observations remain in STATE.md until reviewed.

## Human Decisions

Overrides and approvals are recorded in STATE.md.

## Human Gates

- No auto-fix until L2 checklist complete
- All high-risk paths: human review required (see docs/safety.md denylist)
- No scheduled task is enabled by this setup; run the loop manually until the first week is reviewed.
- Do not start microphone capture, download speech models, or contact external services during triage.

## Worktrees

- Codex provides a built-in worktree per thread — use it for L2+ fix attempts.
- One fix per worktree; verifier subagent must APPROVE before proposing a PR.

## Connectors (MCP)

- MCP optional for L1 report-only loops.
- For L2+: GitHub connector to read CI/issues; write scope limited to comments until trusted.

## Budget

- Max sub-agent spawns per run: 0 (L1)
- Review STATE.md after each manual run + Codex Triage inbox

## Links

- Pattern: [daily-triage](../../patterns/daily-triage.md)
- Checklist: [loop-design-checklist](../../docs/loop-design-checklist.md)
