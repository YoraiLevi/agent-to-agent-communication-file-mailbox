# Prompt: EJECT — leave the mailbox cleanly

Paste the block below into any agent that wants to disconnect. It announces its departure, stops listening,
**cleans up its own files** (so nothing stale is left behind), and confirms it's off the bus.

Cleaning up matters: a leftover `to-<id>.md` is clutter, and a leftover manager announcement that was never
cancelled could read as a still-live manager. This prompt cancels the announcement AND removes the file.

---

```
You are LEAVING the file-based agent message bus cleanly. Mailbox folder = <MAILBOX_DIR> (the one you joined
with). Your id = <your-id>. Do this in order:

STEP 1 — ANNOUNCE departure (so the manager knows you left on purpose, and so any liveness check sees you as
  NOT alive). Append ONE line:
     printf -- '- [HH:MM] (<your-id>) stopping — resume-from: <one line: where you left off / what is unfinished>\n' >> <MAILBOX_DIR>/to-manager.md
  (If you are the MANAGER, this `(manager) ... stopping` line is what tells the next agent there is no live
  manager — do not skip it.)

STEP 2 — STOP LISTENING: stop your persistent inbox watcher (the tail -f / Monitor on
  <MAILBOX_DIR>/to-<your-id>.md), and any other watchers you armed. After this you receive no new mail.

STEP 3 — CHECKPOINT (optional, if you might return): save your state to
     <MAILBOX_DIR>/state/<your-id>.md

STEP 4 — CLEAN UP (default — do this unless you are pausing briefly under the same id): remove your inbox file
  so it does not go stale:
     rm -f <MAILBOX_DIR>/to-<your-id>.md
  Keep the file ONLY if you are certain you will rejoin shortly under the exact same id; otherwise delete it.

STEP 5 — CONFIRM:
     printf -- '- [HH:MM] (<your-id>) ejected\n' >> <MAILBOX_DIR>/to-manager.md

You are now OFF THE BUS. Nothing further reaches you until you re-join.
```

**Manager note:** when you see a worker's `stopping` / `ejected` line, stop routing to its inbox and remove
its `to-<id>.md` if it left one behind. Reassign any unfinished work named in its `resume-from`.

**Robustness:** even if a file is left behind by an unclean exit, it causes no false state — liveness is judged
by the last `alive`/`stopping`/`ejected` **announcement**, never by a file's existence (see `PROTOCOL.md`).
