# Prompt: EJECT — leave the mailbox cleanly

Paste the block below into any agent that wants to disconnect. It announces its departure, stops listening,
optionally saves a checkpoint, and confirms it's off the bus.

---

```
You are LEAVING the file-based agent message bus cleanly. Mailbox folder = <MAILBOX_DIR> (the one you joined
with). Your id = <your-id>. Do this in order:

STEP 1 — ANNOUNCE departure so the manager knows you left on purpose (not crashed). Append ONE line:
     printf -- '- [HH:MM] (<your-id>) stopping — resume-from: <one line: where you left off / what is unfinished>\n' >> <MAILBOX_DIR>/to-manager.md

STEP 2 — STOP LISTENING: stop your persistent inbox watcher (the tail -f / Monitor on
  <MAILBOX_DIR>/to-<your-id>.md). After this you will not receive new mail.

STEP 3 — (optional) CHECKPOINT: if you might return, save your state to
     <MAILBOX_DIR>/state/<your-id>.md
  so a future you (or a replacement) can resume.

STEP 4 — (optional) TIDY: if you will not return, you may remove your inbox file
     <MAILBOX_DIR>/to-<your-id>.md
  Leave it in place if you might rejoin under the same id.

STEP 5 — CONFIRM:
     printf -- '- [HH:MM] (<your-id>) ejected\n' >> <MAILBOX_DIR>/to-manager.md

You are now OFF THE BUS. Nothing further will reach you until you re-join.
```

**Manager note:** when you see a worker's `stopping` / `ejected` line, stop routing tasks to its inbox and
(if it won't return) archive or delete its `to-<id>.md`. Reassign any unfinished work named in its
`resume-from`.
