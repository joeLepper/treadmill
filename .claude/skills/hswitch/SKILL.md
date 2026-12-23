---
name: hswitch
description: Move a named Treadmill session to another harness or model with hswitch (Claude Code <-> Codex), keeping its context and checking recall before it continues. Use when a session is parked on a usage limit with no Claude account left, when the operator asks to run a session on Codex or on another model, or to choose a model for a task with `hswitch route`.
---

# /hswitch — move a session to another harness or model

`hswitch` is an external tool (`uv tool install` from its repo, plus
`uv tool install session-migrate==0.13.0`). If `command -v hswitch` fails, stop and say so.

## Move a named session

```bash
LABEL=<session label>
SID=$(cat ~/.cc-channels/$LABEL/session-id)
CWD=$(cat ~/.cc-channels/$LABEL/workdir)
hswitch switch --from claude --to codex --session "$SID" --cwd "$CWD" \
  --expect "<one fact from the session's current task>"
```

- Always pass `--session`. The default (newest session in the cwd) is wrong in a shared checkout.
- Pass at least one `--expect` fact that only this session knows (a branch name, a PR number).
- Exit 1 means the check failed. Do not open the target. Use the incumbent escalation instead.
- Move a session to another vendor only when the operator asked, or when `~/.cc-channels/$LABEL/hswitch-failover`
  exists. The transcript goes to that vendor.
- On a pass, stop the Claude unit first, so one process holds the label:
  `systemctl --user stop treadmill-channel@$LABEL`. Then start the target where the operator can watch it:
  `tmux new -d -s "$LABEL-codex" -c "$CWD" codex resume <target_session>`.
- The Codex session gets no treadmill-events or Telegram channel. Tell the coordinator by relay.

## Change model in the same harness

`hswitch switch --from claude --to claude --session "$SID" --cwd "$CWD" --model <model>` makes no
conversion; reasoning stays native.

## Choose a model for a task

`hswitch route "<task title and intent>"` prints `{harness, model, reason}`. A `default` reason means
no rule matched; keep the role's pinned model.

## Limits

- Encrypted reasoning does not cross vendors; readable reasoning moves as a labelled text block.
- Never move a session that is mid-gate or mid-merge; wait for it to finish.
