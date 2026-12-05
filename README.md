<img src="assets/axolotl.svg" alt="ASCII axolotl axoctl, waving its gills — regenerate. automate. harden." width="520">

Hi, I'm **axoctl** 👋 — a sysadmin turned AI software developer from NRW, Germany.
I like tools that run on my own hardware, automation that doesn't surprise anyone,
and leaving projects a little better than I found them.

### `$ ls ~/projects`

Things I'm building in my own lab — mostly local, mostly about making AI agents useful *and* safe:

- 🧭 **A local assistant for my agent fleet** — I often run several coding agents in parallel.
  This assistant keeps an eye on all of them, tells me who's waiting for me, and runs entirely
  on my own hardware: a small local model sorts what's important, speech stays on the machine.
- 📏 **A benchmark for local models** — which local model should handle which kind of task?
  Instead of gut feeling, a small harness replays realistic tasks on synthetic data and scores the
  answers, so the default model per task type is a measured choice.
- 📦 **A sandbox for third-party coding agents** — trying a new agent shouldn't mean trusting it
  with everything. It lives in its own homelab container with a tagged VPN identity, a firewall
  that only lets it reach what it needs, and its own Git account behind branch protection. It
  proposes, I merge.
- 📚 **Local RAG** — asking questions of my own documents without them leaving the machine.
  The test question: *"Where did I write down how my NAS backups work?"*

### `$ cat ~/.workflow`

- Many agents in parallel, each in its own worktree — one human who decides what ships.
- Every change gets a code review, then a security review, before anything is pushed.
- If a script, a test or a linter can answer the question, it doesn't go to a model.
- Data that shouldn't leave the machine doesn't: local models for that, cloud models for the rest.

### `$ uname -a  # the homelab`

Proxmox on a small box at home, a self-hosted Git server, a NAS, local models on Apple Silicon
(oMLX) — and a lot of tinkering with how agents, containers and VPNs fit together.

### `$ git log --author=axoctl --oneline`

Open-source contributions to tools I use every day:

- [`stablyai/orca#57798`](https://github.com/stablyai/orca/pull/57798) — the German UI now
  speaks one consistent voice: 35 strings moved from formal *"Sie"* to *"du"*. ✅ merged

More to come. If a project I use needs a hand, I'd rather send a PR than complain.

### `$ cat ./happy-to-help-with.txt`

- 🇩🇪 **German translations** — native speaker, happy to review or polish UI text.
- 🖥️ **Local LLMs on a Mac** — setups, pitfalls, what's worth running locally.
- 🤖 **Running coding agents safely** — sandboxes, review gates, keeping secrets out of prompts.
- 🔐 **Sysadmin-minded hardening** — identity, endpoints, networks, and "what happens when this fails?"

### `$ ./say-hi.sh`

Building something in that space, or want a second pair of eyes on your German strings?
**[Open an issue here](https://github.com/axoctl/axoctl/issues/new)** and say hi — I read everything.

### `$ history | tail -3`

Before AI, I kept IT running across 10+ sites: hybrid identity, endpoint management and
networking. Two projects from that time:

- **Meraki ⇄ NetBox** — a Python sync that moves data in one direction, so the two systems
  never overwrite each other.
- **IT asset management** — an architecture around NetBox, GLPI and Jira.

---

**Why `axoctl`?** I keep axolotls. They can regrow what they lose, which is where the first
half of the name comes from. The `ctl` is a nod to the command-line tools I use to keep things running.
