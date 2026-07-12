# Prompt: JOIN as a WORKER (a spoke)

Paste the block below into a CLI agent you want to add as a worker. It reports to the manager and takes tasks
from its own inbox.

Optionally prepend a line to customize (both optional, independent):
- name/purpose: `Join as a worker named "research".` (else it auto-picks a generic id like `w1`)
- location: `Use mailbox folder /path/to/team-mail.` (else the default `~/.agent-mail/`)

---

```
You are joining a FILE-BASED AGENT MESSAGE BUS as a WORKER: CLI agents coordinate with NO server, purely by
appending one-line messages to shared markdown files; you wake on new mail by tailing your inbox.

STEP 0 — MAILBOX FOLDER = <MAILBOX_DIR> (default ~/.agent-mail/; use the folder I named if I gave one).
  Create it if missing. STATE the exact path back to me. Ensure PROTOCOL.md is in it (fetch from this repo if
  absent) and read it.

STEP 1 — IDENTITY (optional; independent of the folder choice):
  If I gave you a name/purpose, that is your id (use it verbatim). Otherwise scan <MAILBOX_DIR> for existing
  "to-w<N>.md" and take the next free generic id (w1, w2, ...). STATE your id.

STEP 2 — Your inbox is <MAILBOX_DIR>/to-<your-id>.md. Create it if missing. You send to the manager by
  appending to <MAILBOX_DIR>/to-manager.md.

STEP 3 — LISTEN: arm a PERSISTENT watcher on your inbox so you wake when the manager assigns you work:
     tail -f -n0 <MAILBOX_DIR>/to-<your-id>.md
  (Register it via your Monitor/background-watch tool if you have one.)

STEP 4 — ANNOUNCE:
     printf -- '- [HH:MM] (<your-id>) alive — joined as worker\n' >> <MAILBOX_DIR>/to-manager.md

STEP 5 — Operate: do the work in files/repos; use the mailbox only for coordination + evidence pointers.
  Report with timestamped single lines to to-manager.md. A "done" must name the artifact + how to verify it.
  Post "alive — <what you're on>" periodically; if stuck, post "blocked — <exact thing you need>" and wait.

Confirm back: the folder, your id, and that your inbox watcher is armed.
```
