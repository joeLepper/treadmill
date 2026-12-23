# ADR-0120: hswitch for model choice and cross-vendor failover

- **Status:** proposed
- **Date:** 2026-12-23
- **Related:** ADR-0055, ADR-0066, ADR-0086

## Context

Every Treadmill session is bound to one harness and one model for its life. The model comes from a per-role pin: the team `.env` sets `ANTHROPIC_MODEL`, and `launch-session.sh` falls back to `claude-opus-5-5`.

When a Claude session hits its usage limit, the limit-park recovery (`systemd/treadmill-limit-park-recover`) moves it to the fallback Claude account in `$STATE_ROOT/claude-account-fallback`. When no usable fallback exists, or both accounts are limited, it escalates and the session stays parked for the operator.

`hswitch` is a separate tool (its own repo, no Treadmill dependency). It converts a live Claude Code session to Codex, or back, through the pinned `session-migrate` converter. Then it checks the result: tool calls and turns must survive, and the target model must answer recall questions from the conversation. It exits 1 on a failed check and does not open the target. A live round trip (Claude Code to Codex to Claude Code) passed on 2026-12-23. `hswitch route` chooses a harness and model for a task from a rules file.

## Decision

We decided that Treadmill calls `hswitch` as an external command at two points:

1. **Cross-vendor failover.** When the limit-park recovery reaches its escalate path, it runs `hswitch switch --from claude --to codex` on the parked session (session id from `$STATE_ROOT/session-id`, cwd from `$STATE_ROOT/workdir`). On a passed check, the recovery stops the Claude unit first, then starts the Codex session, so one process holds the label at a time. On a failed check, the existing escalation runs unchanged. Failover is opt-in per label: it runs only when `$STATE_ROOT/hswitch-failover` exists, because it sends the transcript to another vendor. The first labels to opt in are workers; coordinators stay on the escalate path until they can receive Treadmill events in Codex.
2. **Per-task model choice.** A coordinator may run `hswitch route "<task title and intent>"` before it dispatches a worker, and start the worker with both the harness and the model from the answer. `hswitch` logs each route decision in its outcome log. The per-role pin stays the default when `hswitch` is not installed or the route gives no rule match.

Treadmill does not vendor `hswitch`. A missing `hswitch` binary leaves today's behavior unchanged.

The first slice ships only an operator skill (`.claude/skills/hswitch`) that moves a named session by hand. The failover hook and the coordinator route follow in separate PRs.

## Alternatives considered

- **Incumbent: Claude account failover, then a parked session.** It keeps work moving only while another Claude account has quota. When every account is limited, the session waits for the operator. That gap is the reason for this ADR.
- **Add more Claude accounts.** This moves the limit but does not remove it, and it cannot choose a model from another vendor for a task where that model is better.
- **Build session conversion inside Treadmill.** This duplicates `hswitch` and ties a general tool to Treadmill. The operator asked that the tool be usable without Treadmill.
- **Restart in Codex with a summary.** This loses tool results and exact edits, and the operator must re-explain the task.

## Consequences

### Good
- A limited session can continue on another vendor without operator help.
- Model choice per task becomes possible without a per-role restart.

### Bad / trade-offs
- A Codex session does not run the Claude Code channel plugins (treadmill-events, Telegram). A label in Codex gets lifecycle events only after it moves back.
- Encrypted reasoning does not cross vendors. Readable reasoning moves as labelled text.
- A new external dependency with a pinned converter version.

### Risks
- A harness update breaks conversion. The recall check fails closed, and the incumbent escalation still runs.
- A transcript can hold tool output that must not leave one vendor. The per-label opt-in marker keeps failover off by default.
- **Falsifier:** a label that runs in Claude Code and Codex at the same time; a label without the opt-in marker whose transcript reaches Codex; or a failed `hswitch` check that leaves a session in neither harness and without an escalation.

## Follow-ups

- How a Codex-hosted label receives Treadmill events.
- When to move a failed-over label back to Claude.

## References

- `tools/cc-channels/AGENT.md`, usage-limit-park recovery entry.
- `docs/learnings/2026-06-11-usage-limit-park-freezes-fleet-silently.md`
