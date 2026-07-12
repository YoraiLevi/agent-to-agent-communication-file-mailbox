# Example: a two-agent exchange (manager + one worker)

A minimal worked example so you can see the protocol in motion. Mailbox folder = `~/.agent-mail/`.
Nothing here is special — every line is just an append to a file, and each agent wakes on its own inbox.

## Setup

- Agent A pastes `prompts/join-manager.md` → becomes `manager`, tails `~/.agent-mail/to-manager.md`.
- Agent B pastes `prompts/join-worker.md` with "join as a worker named `research`" → id `research`,
  tails `~/.agent-mail/to-research.md`.

## What ends up in the files

**`~/.agent-mail/to-manager.md`** (everyone → manager):
```
- [09:00] (manager) alive — coordinator up
- [09:01] (research) alive — joined as worker
- [09:04] (research) alive — searching for prior art on X
- [09:12] (research) done — wrote findings to ./notes/x-prior-art.md (12 sources); verify: `wc -l notes/x-prior-art.md` = 48
- [09:20] (research) stopping — resume-from: findings done; open Q = which source is authoritative
- [09:20] (research) ejected
```

**`~/.agent-mail/to-research.md`** (manager → this worker):
```
- [09:02] (manager) task: find prior art on X. deliver a cited notes file + a one-line verify command.
- [09:13] (manager) PING 7f3
- [09:15] (manager) got it — verified notes/x-prior-art.md (48 lines, 12 sources). nice. stand down when ready.
```

## The flow, step by step

1. **Manager comes up** → appends `alive` to its own inbox, arms `tail -f to-manager.md`.
2. **Worker joins** as `research` → creates `to-research.md`, arms `tail -f to-research.md`, appends `alive`
   to `to-manager.md`. The manager's watcher **wakes** on that line.
3. **Manager assigns work** → appends a `task:` line to `to-research.md`. The worker's watcher **wakes**.
4. **Worker reports evidence** → appends a `done —` line naming the artifact (`notes/x-prior-art.md`) and an
   oracle (`wc -l` = 48).
5. **Manager verifies** → actually runs the oracle before believing, then acks. (This is the load-bearing
   rule: the manager never ticks work on a say-so.)
6. **Worker ejects** → posts `stopping` with a resume-from, stops its watcher, posts `ejected`. The manager
   stops routing to `to-research.md`.

That's the whole system: shared append-only files + one `tail -f` watcher per agent.
