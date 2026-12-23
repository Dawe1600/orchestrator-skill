# orchestrator-skill (Herdr + Matt Pocock `implement`)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Herdr](https://img.shields.io/badge/Terminal-Herdr-0ea5e9)](https://herdr.dev)
[![Agent Skills](https://img.shields.io/badge/Skills-Matt%20Pocock%20Workflow-10b981)](https://github.com/mattpocock/skills)

A non-blocking dispatcher skill for **Herdr** that distributes pre-prepared tickets evenly across parallel AI coding agents (`agy`, `claude`, `codex`, `gemini`) running **[Matt Pocock's `implement` workflow](https://github.com/mattpocock/skills)** inside isolated Git worktrees.

> Forked from [olivieropinotti/orchestrator-skill](https://github.com/olivieropinotti/orchestrator-skill) and rebuilt around `herdr worktree`, `herdr agent`, dependency-aware batching, and clean context resets between tickets.

---

## How It Works

```mermaid
flowchart LR
    Q["Prepared Tickets<br/>(#12, #13, #14 blocked by #12)"] --> B["Integration Branch<br/>(orchestrator/batch)"]
    B --> W1["herdr worktree: ticket/12<br/>impl-12 (implement #12)"]
    B --> W2["herdr worktree: ticket/13<br/>impl-13 (implement #13)"]
    W1 -- "done -> merge" --> B
    B -- "unblocks #14" --> W3["herdr worktree: ticket/14<br/>impl-14 (implement #14)"]
    B --> F["Batch Wrap-up<br/>(Merge or PR via /pr)"]
```

1. **Reads the ticket queue** from your configured tracker (`docs/agents/issue-tracker.md` via `gh`, `glab`, or `.scratch/`) or from explicit IDs you pass (`#12 #13 #14`).
2. **Respects `blocked by` dependencies:** only unblocked tickets enter the active queue; blocked ones wait in the ledger.
3. **Creates an integration branch** (`orchestrator/batch`) and spawns up to **3-4 parallel workers**, each in its own `herdr worktree` (`ticket/<nr>`) with `--no-focus`.
4. **Runs `implement #<nr>`** on every worker (`tdd`, typecheck/tests, `code-review`, local commit on `ticket/<nr>`).
5. **Tracks state in `.herdr/orchestrator.md`** and attaches a non-blocking background `herdr agent wait` watcher per worker so your main session stays responsive and wakes up automatically when a ticket finishes.
6. **Merges every finished ticket** into `orchestrator/batch` in a dedicated merge worktree, resolves additive conflicts, runs build + tests as a gate after each merge, **closes completed issues** on the tracker (`gh issue close`), and **dispatches newly unblocked tickets** into fresh worktrees (one ticket = one worktree = one agent).
7. **Helper scripts** (`scripts/dispatch.sh`, `scripts/merge.sh`, brief template `brief.md`) do the mechanical Herdr/Git work without `jq`, including auto-accepting the folder-trust prompt for freshly created worktrees.

---

## Prerequisites

- **Herdr** (`HERDR_ENV=1` in the main session) with at least one supported agent CLI installed (`agy` by default, or `claude`, `codex`, `gemini`, etc.).
- Repository prepared with **`setup-matt-pocock-skills`** (`docs/agents/issue-tracker.md` present) and pre-created tickets.
- [Matt Pocock's engineering skills](https://github.com/mattpocock/skills) installed (`implement`, `tdd`, `code-review`, `pr`).

---

## Installation

### Option A: Using `skills` CLI
```bash
npx skills add Dawe1600/orchestrator-skill
```

### Option B: Manual global install
Copy the **whole** `skills/orchestrator/` directory, not just `SKILL.md`. The skill needs all of these files, in this layout:

```text
orchestrator/
├── SKILL.md
├── brief.md           # worker brief template, read by dispatch.sh
└── scripts/
    ├── dispatch.sh    # creates the worktree and starts the agent
    └── merge.sh       # merges a finished ticket and runs build + tests
```

Target directory:

- **Claude Code:** `~/.claude/skills/orchestrator/`
- **Antigravity / Gemini:** `~/.gemini/config/skills/orchestrator/`

For example, for Claude Code (Bash, or Git Bash on Windows):

```bash
git clone https://github.com/Dawe1600/orchestrator-skill.git
mkdir -p ~/.claude/skills/orchestrator
cp -r orchestrator-skill/skills/orchestrator/. ~/.claude/skills/orchestrator/
```

---

## Usage

Start the orchestrator once (with `/orchestrator` or natural language):

```text
/orchestrator #12 #13 #14 #15
/orchestrator rozdziel tickety
/orchestrator #12 #13 #14, use claude, max 3 workers
```

Once active, control it with plain messages (**no leading `/`**):

| Command | Effect |
| :--- | :--- |
| `status` / `sync` | Inspect `herdr agent list` + `herdr agent read`, update `.herdr/orchestrator.md`, merge finished tickets, and advance the queue |
| `use <kind>` | Switch `--kind` for new workers (`agy`, `claude`, `codex`, `gemini`) |
| `redirect <name> to ...` | Send a follow-up instruction to a running worker |
| `stop <name>` / `stop all` | Interrupt worker(s) with `ctrl+c` and mark `[stopped]` |
| `stop orchestrating` | Exit orchestrator mode |

---

## Ledger Format (`.herdr/orchestrator.md`)

```markdown
# Orchestrator Ledger

- Base branch: `main`
- Integration branch: `orchestrator/batch`
- Default kind: `agy`
- Queue: `#15`
- Blocked: `#16 (by #12)`, `#17 (by #12, #13)`

## Workers
- [running] impl-12 (agy, ws: w2, branch: ticket/12) - Implement auth middleware - started 11:50
- [done]    impl-13 (agy, ws: w3, branch: ticket/13) - Add rate limiter (commit a1b2c3d, tests pass) - 12:05
- [blocked] impl-14 (claude, ws: w4, branch: ticket/14) - Needs decision on schema migration - 12:08
```

---

## License

[MIT](./LICENSE)
