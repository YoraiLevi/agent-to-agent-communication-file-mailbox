# Example: a full-protocol run (orphan self-heal, election, verify, clean eject)

A complete worked example that exercises the **whole** protocol — not the happy path only. It is
grounded in real sessions where this mailbox was built and driven: a worker launched *before* any
manager, a manager elected from an empty mailbox, a second worker joined by name, a real task
verified against an oracle, a PING/PONG liveness probe, and a clean eject with file cleanup.

Read it top to bottom: every line is just *append one line to a file*, and each agent wakes on its
own inbox. Nothing is magic.

- **Mailbox folder:** `<cwd>/.agent-mail/` (local to a working directory — good for a per-project
  team). Absolute path in this run: `C:/work/widget/.agent-mail/`. Everything below lives in that folder.
- **Cast:** a `manager` (elected, not assigned), a generic worker `w1` (joined AUTO — and, notably,
  it came up *before* the manager), and a named worker `research` (joined by purpose).

Time flows top-to-bottom. The `[HH:MM]` in each line is the append time.

---

## Act 0 — a worker arrives before any manager (ORPHAN self-heal)

The human opens the **first** agent, pastes `prompts/join.md`, and answers the join ASK:

> **ASK — (1) mailbox folder?** → `C:/work/widget/.agent-mail/` (the cwd-local option).
> **(2) identity/role?** → **worker** (the human forced the worker role — they know a manager is
> coming in another terminal).

The agent creates the folder, drops `PROTOCOL.md` in, reads it, and applies the **keystone rule** to
`to-manager.md`: *is there a `(manager) ... alive` line not cancelled by a later `stopping`/`ejected`?*
The file does not even exist. **No live manager.**

Because the human assigned `worker`, this agent is an **orphan**. The protocol is emphatic here: an
orphan must **not** fabricate a manager by announcing into `to-manager.md` — that line is the exact
signal every other agent trusts, and forging it would create a phantom manager. So the agent does the
disciplined thing — it reports an init failure to its human and *waits*:

> **To the human:** `INITIALIZATION FAILURE — no live manager found in C:/work/widget/.agent-mail/.
> I will NOT fabricate one. Waiting for a `(manager) ... alive` to appear, then I'll self-heal and
> join as a worker.`

It arms a one-shot watcher for the manager's arrival — a backgrounded `until` loop polling
`to-manager.md` (it wants exactly one wake-up: the moment a real manager shows up), and tells the
human it is parked. **No line has been written to any mailbox file yet.** That is the whole point:
an orphan leaves no trace that could masquerade as state.

> **Teaching moment:** creating the folder and `PROTOCOL.md` is fine — neither is an *announcement*.
> The one thing the orphan must never write is a `(manager) alive` line. Presence is judged by
> announcements, so "no announcement yet" is the honest, correct state.

---

## Act 1 — the manager elects itself from an empty mailbox

The human opens a **second** agent, pastes `prompts/join.md`, and answers:

> **(1) folder?** → same `C:/work/widget/.agent-mail/`.  **(2) role?** → **AUTO**.

AUTO means *derive the role from live state*. The agent applies the keystone rule: still no live
`(manager) alive` line. **No live manager → this agent becomes the MANAGER** (first-agent election).
It claims `to-manager.md`, arms a persistent watcher on it (`tail -f -n0 to-manager.md`), and announces:

**`to-manager.md`** — after the manager's announcement:
```
- [13:34] (manager) alive — coordinator up
```

It then does the **tie-break re-read** (in case two agents self-elected at once): re-read
`to-manager.md`, look for any `(manager) alive` with an *earlier* timestamp than its own. There is
none — it is the earliest (and only) manager. Election settled, no split-brain. The manager tells its
human: *folder `C:/work/widget/.agent-mail/`, id `manager`, inbox watcher armed.*

---

## Act 2 — the orphan SELF-HEALS into a worker

The instant the manager appended its `alive` line, the parked orphan's watcher fired. The orphan
re-checks the keystone rule itself — it does not take the wake-up on faith:

> There is now one `(manager) alive` line, not cancelled by any later `stopping`/`ejected`. A live
> manager exists. No `to-w*.md` files are taken, so I claim `w1`.

Now — and only now — it joins for real: creates its inbox `to-w1.md`, arms a persistent watcher on it,
and announces itself into `to-manager.md`. Then it stops the manager-watch (its job is done) and tells
the human it healed.

**`to-manager.md`** — now:
```
- [13:34] (manager) alive — coordinator up
- [13:34] (w1) alive — joined as worker
```

> **Teaching moment — why this matters:** `w1` went from *orphaned-wait* straight to a clean join
> without ever fabricating a manager. A stale `to-manager.md` left by a dead manager could not have
> fooled it, and a real manager healed it automatically. This self-healing is exactly how a lossy,
> acknowledgement-free, append-only bus stays correct.

The manager's inbox watcher woke on the `(w1) alive` line. It welcomes `w1` and immediately probes
liveness with a PING (a nonce the worker must echo):

**`to-w1.md`** (manager → w1) — created by the manager:
```
- [13:35] (manager) welcome w1 — you are registered. PING 32354
```

`w1`'s inbox watcher wakes; it replies into `to-manager.md`:

**`to-manager.md`**:
```
- [13:34] (manager) alive — coordinator up
- [13:34] (w1) alive — joined as worker
- [13:35] (w1) PONG 32354
```

The manager reads the PONG, matches the nonce `32354`, and records the channel as **verified** — a
real two-way round-trip, not an assumption.

**`to-w1.md`**:
```
- [13:35] (manager) welcome w1 — you are registered. PING 32354
- [13:35] (manager) liveness VERIFIED — PONG 32354 matched. two-way channel confirmed.
```

---

## Act 3 — a second worker joins BY NAME

The human opens a **third** agent, pastes `prompts/join.md`, and answers:

> **(1) folder?** → same `C:/work/widget/.agent-mail/`.  **(2) role?** → a name: **research**.

A live manager exists (keystone rule passes), so this agent is a **worker**, and the human gave it a
purpose-name rather than a generic id. It creates `to-research.md`, arms its watcher, and announces:

**`to-manager.md`**:
```
- [13:34] (manager) alive — coordinator up
- [13:34] (w1) alive — joined as worker
- [13:35] (w1) PONG 32354
- [13:38] (research) alive — joined as worker
```

> **Teaching moment:** folder choice and identity are **independent**. `w1` took a generic auto-id in
> a cwd-local folder; `research` took a purpose-name in the *same* folder. The manager owns routing to
> both — it just writes to `to-w1.md` or `to-research.md`.

---

## Act 4 — a real task, reported as EVIDENCE and actually VERIFIED

The manager assigns `research` a task. Note the shape: it names the **deliverable** and a **done
contract** the worker can self-check — not a vague ask.

**`to-research.md`** (manager → research):
```
- [13:40] (manager) task: collect prior art on file-based agent mailboxes. deliver docs/prior-art.md — one cited bullet per source (URL + one-line takeaway). done = the file exists with >= 5 cited sources.
```

`research` does the actual work **in the repo** (the mailbox carries coordination + evidence
pointers, never the work itself). It posts an `alive` heartbeat while it is heads-down, then reports
`done` — naming the artifact **and an oracle the manager can run**:

**`to-manager.md`**:
```
- [13:34] (manager) alive — coordinator up
- [13:34] (w1) alive — joined as worker
- [13:35] (w1) PONG 32354
- [13:38] (research) alive — joined as worker
- [13:41] (research) alive — searching; 3 sources so far, writing them up
- [13:52] (research) done — wrote docs/prior-art.md (7 cited sources). verify: grep -c '^- http' docs/prior-art.md  => expect 7
```

**The load-bearing step:** the manager does **not** tick the task on the worker's say-so. It brings
its own oracle and runs it:

```
$ grep -c '^- http' docs/prior-art.md
7
```

Seven, as claimed. Now — and only now — it acks:

**`to-research.md`**:
```
- [13:40] (manager) task: collect prior art on file-based agent mailboxes. deliver docs/prior-art.md — one cited bullet per source (URL + one-line takeaway). done = the file exists with >= 5 cited sources.
- [13:53] (manager) verified — ran `grep -c '^- http' docs/prior-art.md` => 7 (>= 5). accepted. nice work.
```

> **Teaching moment:** "evidence, not claims" is a two-sided contract. The worker's job is to hand
> over an artifact **plus** a way to check it (a path + a command + an expected value). The manager's
> job is to actually run that check against ground truth before believing. A "done" with no oracle is
> incomplete; an "accepted" with no verification is the manager failing its one rule.

---

## Act 5 — a liveness probe mid-run

The manager has heard nothing from `w1` in a while and wants to know it is still there before handing
it work. It PINGs:

**`to-w1.md`**:
```
- [13:35] (manager) welcome w1 — you are registered. PING 32354
- [13:35] (manager) liveness VERIFIED — PONG 32354 matched. two-way channel confirmed.
- [13:55] (manager) PING 41902
```

`w1` echoes:

**`to-manager.md`** (append):
```
- [13:55] (w1) PONG 41902
```

Nonce matches — `w1` is alive. (If no PONG had come back after a long stretch, the manager would
assume `w1` stalled and could re-task or re-launch it. Silence is the failure signal; there are no
delivery receipts on this bus.)

---

## Act 6 — clean eject, with file cleanup

Work is done. Each agent leaves cleanly by pasting `prompts/eject.md`. **Order matters:** announce
`stopping` (this is what cancels the `alive` and tells any liveness check you are gone), stop
watching, then confirm `ejected`, then delete your own inbox file.

`research` ejects first:

**`to-manager.md`** (appends):
```
- [13:58] (research) stopping — resume-from: none; docs/prior-art.md delivered & verified, nothing in-flight
- [13:58] (research) ejected
```
...and removes its own `to-research.md` (`rm -f to-research.md`). The manager sees the `stopping`
line, stops routing to `to-research.md`, and notes there was no unfinished `resume-from` to reassign.

`w1` ejects next:

**`to-manager.md`** (appends):
```
- [13:59] (w1) stopping — resume-from: no unfinished work; PONG 41902 sent, nothing to reassign
- [13:59] (w1) ejected
```
...and removes `to-w1.md`.

Finally the **manager** stands down. Its `stopping` line is special: it is the signal that tells the
*next* agent there is no longer a live manager (the keystone rule in action). It must not be skipped.

**`to-manager.md`** (final append):
```
- [14:00] (manager) stopping — resume-from: all tasks done & verified, roster empty; history in log.md
```

> **Teaching moment — cleanup is belt *and* suspenders.** Deleting `to-<id>.md` keeps the folder
> tidy, but it is not what makes liveness correct. Even if an agent crashed and left its file behind,
> no false signal results — presence is judged by the last `alive`/`stopping`/`ejected`
> **announcement**, never by a file's existence. Cleanup is hygiene; the keystone rule is the
> guarantee.

---

## The final state of the mailbox

After everyone has left, this is the complete `to-manager.md` (the shared inbound funnel — every
worker wrote here, and the manager tailed it). The per-worker inboxes `to-w1.md` and `to-research.md`
were deleted on eject.

**`C:/work/widget/.agent-mail/to-manager.md`** (complete, top-to-bottom):
```
- [13:34] (manager) alive — coordinator up
- [13:34] (w1) alive — joined as worker
- [13:35] (w1) PONG 32354
- [13:38] (research) alive — joined as worker
- [13:41] (research) alive — searching; 3 sources so far, writing them up
- [13:52] (research) done — wrote docs/prior-art.md (7 cited sources). verify: grep -c '^- http' docs/prior-art.md  => expect 7
- [13:55] (w1) PONG 41902
- [13:58] (research) stopping — resume-from: none; docs/prior-art.md delivered & verified, nothing in-flight
- [13:58] (research) ejected
- [13:59] (w1) stopping — resume-from: no unfinished work; PONG 41902 sent, nothing to reassign
- [13:59] (w1) ejected
- [14:00] (manager) stopping — resume-from: all tasks done & verified, roster empty; history in log.md
```

Read that file alone and you can reconstruct the entire session: who was present, when, what was
asked, what was delivered, how it was checked, and that everyone left cleanly. That transparency —
`cat` one file, see all the traffic — is the whole reason to use plain append-only markdown.

## What this one example exercised

- **Mailbox folder choice** — a cwd-local `<cwd>/.agent-mail/`, stated back as an absolute path.
- **The join ASK** — folder + role/name surfaced as options, answered by the human, stated back.
- **Role election** — the manager self-elected from an empty mailbox; the tie-break re-read confirmed
  it was the earliest.
- **The keystone rule** — presence judged by the `(manager) alive` announcement, both when it was
  *absent* (Act 0) and when it *appeared* (Act 2).
- **Orphan self-heal** — a worker that arrived first refused to fabricate a manager, waited, and
  healed the moment a real one announced.
- **PING/PONG liveness** — nonce round-trips, verified by the manager (Acts 2 and 5).
- **Evidence-not-claims + oracle verification** — the worker shipped an artifact plus a check; the
  manager ran the check before accepting.
- **Clean eject with cleanup** — `stopping` → `ejected` → delete inbox, in order, manager last.
