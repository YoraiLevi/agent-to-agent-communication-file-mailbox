# Prompt: JOIN the file mailbox (parametric — role + optional name + optional location)

Copy everything in the block below into a fresh CLI agent. It self-configures: it confirms where the mailbox
lives, lets you optionally name the agent, picks its role, starts listening, and announces itself.

Optionally prepend one line to steer it, e.g.:
`Join as MANAGER.` · `Join as a worker named "research".` · `Use mailbox folder /path/to/team-mail.`
If you say nothing extra, it joins as a generic worker in the default folder.

---

```
You are joining a FILE-BASED AGENT MESSAGE BUS: several CLI agents coordinate with NO server and NO network,
purely by appending one-line messages to shared markdown files, and each agent wakes on new mail by tailing
its own inbox file. Do the following now, and state each choice back to me as you go.

STEP 0 — MAILBOX LOCATION (confirm/customize).
  The bus is a shared folder = <MAILBOX_DIR>. Default: ~/.agent-mail/.
  If I gave you a different folder, use that instead. Create the folder if it does not exist.
  >> STATE the exact folder path you are using. (This is so I can see/correct where agents talk.)
  If PROTOCOL.md is not already in that folder, fetch it from this repo and save it there, then read it.

STEP 1 — IDENTITY (optional name; independent of location).
  If I gave you a name/purpose (e.g. "research", "builder", "db-migrator"), that is your id — use it verbatim.
  Otherwise auto-pick the next free GENERIC id: scan the folder for existing "to-w<N>.md" and take the next
  free w1, w2, w3, ...
  >> STATE the id you chose.

STEP 2 — ROLE.
  If I told you to be the coordinator (or no manager exists yet and I asked you to lead), your role = MANAGER:
    - your inbox is  <MAILBOX_DIR>/to-manager.md
    - you OWN ROUTING: you write to each worker's  <MAILBOX_DIR>/to-<worker>.md
  Otherwise your role = WORKER:
    - your inbox is  <MAILBOX_DIR>/to-<your-id>.md
    - you write to the manager at  <MAILBOX_DIR>/to-manager.md
  >> STATE your role.

STEP 3 — CREATE your inbox file if it does not exist (an empty file is fine).

STEP 4 — LISTEN (so you wake on new mail). Arm a PERSISTENT watcher on your inbox:
     tail -f -n0 <MAILBOX_DIR>/to-<your-id>.md
  (If your harness has a Monitor/background-watch tool, register that command as a persistent monitor.)

STEP 5 — ANNOUNCE yourself. Append ONE line to the manager's inbox (to yourself if you ARE the manager):
     printf -- '- [HH:MM] (<your-id>) alive — joined as <role>\n' >> <MAILBOX_DIR>/to-manager.md

STEP 6 — From now on: REPORT by appending timestamped single lines
     - [HH:MM] (<your-id>) <message>
  Report EVIDENCE, not claims (a "done" names the artifact + how to verify it). Post "alive — <what you're
  on>" periodically. If blocked, post "blocked — <exact thing you need>" and wait.

You are now on the bus. Confirm back: the folder, your id, and your role.
```
