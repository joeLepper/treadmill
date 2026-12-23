# ADR-0120: Siblings use hswitch to work on Codex with their own context

- **Status:** proposed
- **Date:** 2026-12-23
- **Related:** ADR-0102

## Context

Most of our work runs in long-lived sibling sessions, not in coordinator and worker teams. Every Claude
sibling is bound to Claude Code for its life. Only one sibling runs on Codex, through a dedicated bridge
(ADR-0102). A Claude sibling that wants a Codex answer must re-explain its task to that sibling.

`hswitch` is a separate tool (its own repo, no Treadmill dependency). It converts a Claude Code session to
Codex, or back, through the pinned `session-migrate` converter, and checks the result before use. It has
two modes:

- `hswitch ask "<task>"` forks the caller's current session to Codex, runs one task there, prints the
  answer, and deletes the fork.
- `hswitch move --hc <terminal>` waits for the agent in an hc terminal to go idle, converts its session,
  and restarts the terminal on the other harness under the same name, so `hc send` still reaches it.

On 2026-12-23 both modes passed live tests. `ask` ran from a 349 MB sibling session: it converts only the
segment after the last compaction, with the records that compaction preserved, and keeps channel messages.
`move` took a terminal from Claude Code to Codex and back; facts added on each side survived.

## Decision

We decided that every Claude sibling may use `hswitch ask` for a single task on Codex, and that a sibling
may be moved to Codex with `hswitch move` when the operator asks or when its Claude usage is at its limit.
The instructions live in a user-level skill, so they reach every sibling in every repo. A Gemini harness
joins the same way when one is available.

## Alternatives considered

- **Incumbent: ask the Codex sibling through the bridge.** The answer comes without the caller's context,
  and one sibling becomes a queue for all Codex work.
- **Run a second Codex bridge per sibling.** The bridge needs its own units, MCP server and relay session for
  each label. `hc send` already reaches any program in an hc terminal.
- **Restart on Codex with a summary.** This loses tool results and exact edits.

## Consequences

### Good
- Any sibling can get a cross-family answer or review with its own full context.
- A sibling at its Claude limit can keep working on Codex.

### Bad / trade-offs
- A moved sibling has no Claude tools in Codex: no Skills, no MCP servers, no SendMessage, no Artifact.
- Encrypted reasoning does not cross vendors. Readable reasoning moves as labelled text.
- `ask` and `move` send the transcript to another vendor.

### Risks
- A harness update breaks conversion. The check fails closed and the session stays where it was.
- **Falsifier:** a sibling that acts on a Codex answer from a fork whose check failed, or a moved sibling that
  cannot state the work it did before the move.

## Follow-ups

- Move a sibling to Codex automatically when the limit-park recovery has no Claude account left.
- A Gemini harness.
