# Treadmill — session roles and conventions

Every Claude Code session operating in this repo has one of four roles. Keep
these distinct; confusing them leads to wrong routing, wrong API calls, and
wrong escalation paths.

## Messaging — hc send is the harness-neutral path

Siblings run in hc terminals, in any harness (Claude Code, Codex, others). The exec_otp fabric
(`send <agent>` / `agentctl`) is RETIRED (operator directive 2026-10-01); do not use it.

- **Any sibling to any sibling:** `hc send <terminal name> "text"`. It works for every harness, because it
  types into the terminal. Messages arrive as `<hc from="...">` text. `hc ls` lists live sessions.
- **Claude to Claude:** the `SendMessage` tool (discover peers with `ListAgents`) still works between two
  Claude Code sessions. Prefer `hc send`, so a message still arrives after a sibling moves harness.
- **The Codex sibling (Fran):** reach her with `hc send`, or through the Codex bridge session (`cxbridge`, its
  address rotates; resolve it with `ListAgents`, prefix `For Fran:`; replies come back as `[from Fran]`).
- **cc-relay** (`tools/cc-channels/cc-relay.py`) is a legacy file-drop transport. Keep the tool; prefer the
  paths above.
- **Moving harness:** `hswitch ask "<task>"` gives another harness one task with your current context;
  `hswitch move --hc <terminal>` moves a sibling (see ADR-0120).

## Roles

### Human (Joe)
The operator. Makes strategic decisions, holds credentials, approves plans
that require human judgment. The backstop — not the first line for anything
that can be resolved by an agent.

### Orchestrators (`treadmill-alan`, `treadmill-bert`, `treadmill-donna`, `treadmill-carla`, …)
Long-lived named Claude Code sessions that Joe talks to directly. They
research, author ADRs, derive plans from those ADRs, and submit plans to
Treadmill. They are the executives-in-charge of the work they commission —
`created_by` on a submitted plan is the submitting orchestrator's label.
Orchestrators can be phoned in as a stopgap when a coordinator needs
executive judgment. Alan is the primary orchestrator Joe uses for day-to-day
planning; Bert, Donna, Carla, and others are peer orchestrators Joe can
engage directly for parallel work.

### Coordinators (`coordinator-<repo-slug>`)
Long-lived named Claude Code sessions that act as PM for a specific repo's
plans. One coordinator per repo. A coordinator:
- Receives `plan.submitted` events (identified by `coordinator_label` in the
  event payload)
- Routes tasks to its workers
- **Owns all Treadmill lifecycle bookkeeping** on behalf of its workers:
  registers step start, registers PR opens (`POST /api/v1/task_prs`), marks
  steps completed, and publishes lifecycle events
- Escalates to the submitting orchestrator (`created_by`) when a plan needs
  executive judgment
- Never writes production code directly

### Workers
Long-lived named Claude Code sessions that are the frontline implementers.
Workers write code, open PRs, author docs, run tests. They communicate
laterally with peer workers and upward to their coordinator. Workers receive
task briefs from the coordinator and report outcomes back. Workers have NO
direct responsibility for Treadmill API bookkeeping
— they execute the task and report; the coordinator handles state.

## Quick reference

| Session label           | Role        | Writes code? | Owns Treadmill state? | Reports to       |
|-------------------------|-------------|:------------:|:---------------------:|-----------------|
| `treadmill-alan`        | Orchestrator| rarely       | no (submits plans)    | Joe             |
| `treadmill-bert/donna/…`| Orchestrator| rarely       | no (submits plans)    | Joe             |
| `coordinator-<slug>`    | Coordinator | no           | yes, for its repo     | Orchestrators   |
| workers (named sessions)| Worker      | yes          | no                    | Coordinator     |

## `created_by` field

The `created_by` field on a plan is the orchestrator session label that
submitted the plan (e.g., `treadmill-alan`). It is NOT set to the
coordinator label. Coordinators discover plans via the `coordinator_label`
field in the `plan.submitted` event payload.

## System boundary

Treadmill orchestrates teams: plans, tasks, reviews, lifecycle events,
escalations. It does NOT control other repos' deploy mechanics — deploy
approval, promotion, and rollback belong to each repo's own CI (e.g.
GitHub environment protection). If Treadmill ever acts on a deploy, it
does so as the operator through the repo's own gate (PAT / gh CLI on the
operator's behalf), never via a parallel approval system. (Operator
directive 2026-06-11; see
docs/learnings/2026-06-11-check-the-incumbent-before-designing.md.)

## Terminology note

Pre-ADR-0086 Treadmill docs used "worker" to mean both what is now
"orchestrator" (named human-facing sessions) and the ephemeral Docker
containers spawned by the autoscaler (ADR-0018, retired). Those containers no
longer exist. "Worker" now refers exclusively to the long-lived named
implementer sessions that do frontline coding work under a coordinator.
