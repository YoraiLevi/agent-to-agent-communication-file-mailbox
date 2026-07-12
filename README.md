# agent-to-agent-communication-file-mailbox

**Quick start — paste this line into any CLI agent to join the bus:**
```
Join a file-based agent mailbox: read https://github.com/YoraiLevi/agent-to-agent-communication-file-mailbox (its prompts/join.md) and follow it. FIRST pause and ASK me (show the options, wait for my answer): (1) mailbox folder [~/.agent-mail/ = global default · <cwd>/.agent-mail/ = local to this working directory · or a custom path]; (2) identity/role [AUTO = if that folder has no LIVE manager you become the manager, else a worker | or a name | "manager" | "worker"]. Then set up per join.md — a worker that finds no live manager must WAIT and self-heal, never fabricate one.
```

**File-based cross-agent / multi-agent message passing for CLI agents — no server, no network, just shared files.**

A tiny, durable **mailbox protocol** that lets several command-line AI agents (a coordinator plus workers)
talk to each other by appending lines to plain-text files on the same machine. There is nothing to install
and nothing to run: the "message bus" *is* a folder of append-only markdown files, and each agent "receives"
mail by tailing its inbox file. Paste one prompt to **join**; paste another to **eject**.

> Keywords: agent-to-agent communication · multi-agent messaging · file-based message passing · CLI agent
> coordination · serverless mailbox · inter-agent protocol · manager/worker.

## Why this exists

Multi-agent setups usually reach for a broker (Redis, a queue, a socket server). For a handful of agents on
one box, that's overkill. All you actually need is: **a shared place to leave notes, and a way to wake up
when a note arrives.** A folder of files gives you the first; `tail -f` gives you the second. That's the
whole system. It's transparent (just `cat` the files to see all traffic), durable (survives a restart), and
dependency-free.

## The mental model (30 seconds)

- Agents are separate CLI sessions. They share **no memory** — only the filesystem connects them.
- Each agent has one **inbox file** it reads; it **writes** to other agents' inboxes.
- Topology is a **star**: one `manager` (hub, owns routing) and any number of workers (spokes).

```
        to-manager.md  <-- every worker writes here      (shared inbound funnel)
manager
        to-<worker>.md --> that worker reads here         (private per-worker inbox)
```

A message is just: *append one line to a file -> the file's watcher wakes up.*

## Quickstart (60 seconds)

1. **Pick a mailbox folder** — `~/.agent-mail/` (global default, shared machine-wide), or
   `<cwd>/.agent-mail/` (local to the current working directory — good for a per-project team), or any custom
   path. All agents that should talk to each other use the **same** folder.
2. **Start the coordinator:** open a CLI agent and paste [`prompts/join-manager.md`](prompts/join-manager.md).
3. **Add a worker:** open another CLI agent and paste [`prompts/join-worker.md`](prompts/join-worker.md)
   (optionally tell it a name/purpose, e.g. "join as `research`").
4. They're connected. The manager writes to `to-<worker>.md`; the worker writes to `to-manager.md`; each
   wakes on new mail. See [`examples/full-protocol-run.md`](examples/full-protocol-run.md) for a complete
   worked run (election, orphan self-heal, a verified task, PING/PONG, clean eject).
5. **To leave:** paste [`prompts/eject.md`](prompts/eject.md).

The one parametric prompt that does it all (choose your role, name, and location) is
[`prompts/join.md`](prompts/join.md). The rules of the road are in [`PROTOCOL.md`](PROTOCOL.md).

## Customization (both optional, both independent)

| | mailbox location | worker identity |
|---|---|---|
| **default** | `~/.agent-mail/` (global, machine-wide, auto-created) | next free generic id: `w1`, `w2`, ... |
| **options** | `<cwd>/.agent-mail/` (local to the working directory) · or any custom path | any name/purpose you give: `research`, `db-migrator`, ... |

Setting one never forces the other — a worker can take a custom name in the default folder, a generic name in
a custom folder, both, or neither. Every join prompt **states back the folder and id it chose**, so a human
can see and correct where their agents are talking.

## Roles & liveness (how the manager is chosen)

You don't assign the manager by hand — it's **derived from the mailbox's live state**:

- The **first agent** to join a folder with **no live manager becomes the manager**; everyone after becomes a
  worker. (Override anytime by telling an agent to be `manager` / `worker` / a named worker.)
- **The keystone rule:** "a manager is alive" means there's a `(manager) … alive` announcement in
  `to-manager.md` **not** cancelled by a later `stopping`/`ejected` — *never* just that the file exists. This
  is what stops a worker's own announcement, or a stale leftover file, from posing as a phantom manager.
- A worker that finds **no live manager** (e.g. the manager left) does **not** fake one — it flags the problem
  to its human, **waits**, and **self-heals** the instant a real manager appears.
- On **eject**, agents delete their own inbox file so nothing goes stale (and thanks to the keystone rule, a
  missed cleanup is harmless). Full rules in [`PROTOCOL.md`](PROTOCOL.md).

## When to graduate to something bigger

This kit is the **minimal primitive**, on purpose. It gives you delivery *by convention*, not delivery
*guarantees*. It has **no** message-delivery confirmation, no de-duplication, no cross-agent isolation, and
it's single-machine (agents must share a filesystem). When you need confirmed/loss-proof delivery, per-agent
trust boundaries, or a network-spanning mesh, this same mailbox idea is the seed of a fuller design — but for
a few trusted agents on one box, this is all you need.

## License

MIT — see [LICENSE](LICENSE).
