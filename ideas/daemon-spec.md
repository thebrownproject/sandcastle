# Sandcastle Daemon Spec

A long-running polling daemon on a personal Linux tower (WSL2) that watches the user's GitHub repos for labeled issues and dispatches Sandcastle runs against them. Designed for solo, AFK use — post issues from a MacBook, walk away, review pushed branches in the morning.

## Goal

Make any open issue across any of my GitHub repos automatically picked up by an AI coding agent, sandboxed in Docker, with implementation and review steps, branch pushed back, and progress reported as comments on the issue thread.

## Architecture

```
┌─────────────────────────────┐         ┌─────────────────────────────────────┐
│   MacBook (daily driver)    │         │   Tower (WSL2, sshable)             │
│                             │         │                                     │
│ Plan with Claude Code       │         │  ~/sandcastle-config/.sandcastle/   │
│   ↓                         │         │   ├── Dockerfile                    │
│ Agent runs `gh issue create`│         │   ├── implement-prompt.md           │
│ with `type:*` label         │         │   ├── review-prompt.md              │
│   ↓                         │         │   └── main.ts                       │
│ Add `ready-for-agent` to    │         │                                     │
│ the ones to dispatch        │  ◄───►  │  daemon.ts under systemd:           │
│   ↓                         │  GitHub │   every 30s:                        │
│ Sleep / walk                │         │    gh search issues                 │
│                             │         │      label:ready-for-agent          │
│                             │         │      user:me                        │
│ Wake up → review pushed     │         │    sort, filter blockers            │
│ branches → merge the good   │         │    if a run is live: skip           │
│ ones                        │         │    else: dispatch top candidate     │
└─────────────────────────────┘         │                                     │
                                        │  Per dispatch:                      │
                                        │    label `in-progress`              │
                                        │    comment `🤖 started`              │
                                        │    clone target repo                │
                                        │    inject central .sandcastle/      │
                                        │    npx tsx .sandcastle/main.ts      │
                                        │    push branch agent/issue-N        │
                                        │    label `ready-for-human`          │
                                        │    comment `✅ done — branch X`      │
                                        └─────────────────────────────────────┘
```

## Components

| Component | Where | Responsibility |
|---|---|---|
| Central template | `~/sandcastle-config/.sandcastle/` | One Dockerfile + sequential-reviewer prompts + main.ts, applied to every dispatched run |
| Daemon | `~/sandcastle-config/daemon.ts` | Polling loop, scheduling, label management, comment posting |
| systemd service | `/etc/systemd/system/sandcastle-daemon.service` | Auto-start on WSL2 boot, restart on failure |
| Sandcastle | npm dep | Spawns Docker container per run, runs implement → review pipeline |
| `gh` CLI | Tower host + Docker image | Authenticated issue/label/comment operations |

## Per-issue lifecycle

1. **Daemon polls** every 30s: `gh search issues "is:open is:issue label:ready-for-agent -label:in-progress user:me"` across all the user's repos.
2. **Filter blockers**: parse issue body for `Blocked by #N`. Skip if any referenced issue is still open.
3. **Sort candidates** by category label, then by creation date (FIFO):
   - `type:bug` > `type:tracer` > `type:polish` > `type:refactor`
   - Issues without a `type:*` label are treated as `polish`.
4. **Concurrency check**: if any issue is currently `in-progress`, skip this poll cycle.
5. **Dispatch**:
   - Add `in-progress` label.
   - Post comment: `🤖 Implementer started`.
   - `git clone` (or `git fetch`) target repo into working directory on tower.
   - Copy `~/sandcastle-config/.sandcastle/` into the cloned repo.
   - Run `npx tsx .sandcastle/main.ts` with `promptArgs = { ISSUE_NUMBER, ISSUE_TITLE, ISSUE_BODY, REPO }`.
6. **Sandcastle internal flow** (sequential-reviewer):
   - Spawn container from cached image (~2s).
   - Run `npm install` warm via `copyToWorktree: ["node_modules"]`.
   - **Implementer agent**: explore → plan → write test → implement → typecheck/test → commit. Up to `maxIterations: 3` for self-correction.
   - Comment: `🔍 Implementer finished — handing to reviewer`.
   - **Reviewer agent**: read diff, comment findings, fix issues if any.
   - Push branch `agent/issue-{N}`.
7. **Daemon finalizes**:
   - On success: remove `in-progress`, add `ready-for-human`. Post comment: `✅ Done — branch agent/issue-{N}`.
   - On failure: remove `in-progress`, add `needs-info`. Post comment with error excerpt + log path.
8. **Tear down container.** Worktree preserved if dirty (per Sandcastle defaults).

## Labels

| Label | Set by | Meaning |
|---|---|---|
| `needs-triage` | You / planning agent | Fresh, hasn't been promoted yet |
| `ready-for-agent` | You | Daemon picks these up |
| `in-progress` | Daemon | A run is live — daemon won't double-dispatch |
| `ready-for-human` | Daemon | Agent done, branch pushed, your turn |
| `needs-info` | Daemon | Run failed; check the comment |
| `type:bug` | You / planning agent | Highest priority |
| `type:tracer` | You / planning agent | Second priority — thin end-to-end slice |
| `type:polish` | You / planning agent | Third priority — UX, docs, error messages |
| `type:refactor` | You / planning agent | Lowest priority — internal cleanup |

## Constraints

The central `.sandcastle/` template is a single Dockerfile that runs every dispatched job. This works only when all target repos share a tech stack.

For v1, the daemon assumes:

- All target repos are Node-based (have `package.json`, support `npm install`).
- Repos use compatible Node versions (the central Dockerfile pins one).

If a target repo doesn't fit (Python, Rust, Go, monorepo with non-Node deps), the run fails at `npm install` or `npm test`. The daemon catches the exit code and labels the issue `needs-info` with the error excerpt — no silent failure.

**Future paths to multi-stack support** (not in v1):

- Auto-detect stack on clone (`pyproject.toml` → Python image, `Cargo.toml` → Rust image) — daemon picks from a small set of pre-built stack templates.
- Per-repo opt-in: if the cloned repo has its own `.sandcastle/`, use that instead of the central one.
- Devcontainer reuse: detect `.devcontainer/devcontainer.json` and build from it.

## Locked-in decisions

| Decision | Choice |
|---|---|
| Concurrency cap | 1 |
| Who picks the issue | Daemon (Model A) — passes specific issue # to agent |
| Agent pipeline | Sequential-reviewer (implementer + reviewer) |
| `maxIterations` per implementer | 3 |
| Reviewer iterations | 1 |
| Tower OS | WSL2 (Linux) with `systemd=true` in `/etc/wsl.conf` |
| Issue commenting | Chatty — daemon posts at each phase, agents add their own |
| Blocker mechanism | Parse `Blocked by #N` plain-text convention from issue body |
| Multi-repo strategy | Inject central `.sandcastle/` into any cloned repo at runtime (no per-repo opt-in) |
| Sandbox provider | Docker |
| Branch strategy | `{ type: "branch", branch: "agent/issue-{N}" }` |
| Discovery query | `gh search issues label:ready-for-agent -label:in-progress user:me` |

## Pending decisions (with my recommendations)

| Decision | Recommendation | Rationale |
|---|---|---|
| Auth | **Classic PAT with `repo` scope** | 5-min setup vs 30 for App; solo use, no team attribution concerns; can swap to App later without daemon rewrite |
| Ordering tier names | **`type:bug` > `type:tracer` > `type:polish` > `type:refactor`** | Mirrors the priority order already baked into `simple-loop` and `sequential-reviewer` prompts |

## Secrets and authentication

The same GitHub PAT is used by the daemon (on tower host) and the agent (inside the Docker container).

**Storage:**

- `~/sandcastle-config/.sandcastle/.env` holds `GITHUB_TOKEN=ghp_...` and `ANTHROPIC_API_KEY=sk-ant-...`.
- File is `chmod 600`, owned by the daemon's user. Not committed to any repo.

**Flow:**

1. Daemon reads `GITHUB_TOKEN` from env at startup; `gh` shell-outs auto-pick it up.
2. Sandcastle's built-in env resolver loads `.sandcastle/.env` and forwards `GITHUB_TOKEN` and `ANTHROPIC_API_KEY` into the container via the agent provider's env merge.
3. Inside the container, `gh` and Claude Code both read tokens from env.

**PAT scope:** classic PAT with `repo` only. No `workflow`, `admin:org`, etc.

**Rotation:** edit `.env`, run `systemctl restart sandcastle-daemon`. In-flight container finishes with the old token; the next dispatch uses the new one.

## Failure modes and recovery

| Failure | Detection | Recovery |
|---|---|---|
| Daemon crashes mid-run | systemd auto-restarts the unit; `in-progress` label orphaned | Startup sweep (see below) resets stale locks |
| Run hangs (idle agent) | Sandcastle's `idleTimeoutSeconds: 600` triggers | Run exits non-zero; daemon labels `needs-info` |
| `npm install` fails | Sandcastle hook returns non-zero | Daemon labels `needs-info` with install-error excerpt as a comment |
| All 3 iterations exhaust without completion signal | Implementer never emits `<promise>COMPLETE</promise>` | Whatever was committed is pushed; label `needs-info` so you can inspect |
| Reviewer flags blockers | Reviewer agent posts findings | Branch pushed; label `ready-for-human` — findings already visible in thread |
| GitHub API rate limit | `gh` returns 429 / `X-RateLimit-Remaining: 0` | Backoff polling to 5 min; resume 30 s after the limit window resets |
| Tower loses network | `gh` shell-outs fail | Exponential backoff (10 s, 30 s, 1 m, 5 m); if all fail, sleep until next poll |

**Stale lock cleanup** runs on daemon startup and every 10 minutes:

- Query `gh search issues label:in-progress`.
- For each result: if `in-progress` was applied >1 h ago and there's no live `npx tsx` process for that issue on the tower, reset to `ready-for-agent` and post a comment explaining the auto-reset.

**Manual override:** removing the `in-progress` label by hand makes the daemon re-pick the issue on the next cycle.

## Cost guardrails

| Guardrail | Default | Rationale |
|---|---|---|
| Max issues dispatched per day | 20 | Hard cap against runaway labeling burning tokens overnight |
| Max implementer iterations | 3 | Caps per-issue token cost |
| Idle timeout | 600 s (Sandcastle default) | Stops a stuck agent from accruing cost |
| Concurrency | 1 | Implicit cap — only one run at a time |

**No per-token tracking in v1.** Set Anthropic billing alerts at the API level for a hard ceiling.

**Future:** parse `result.iterations[*].usage` from each Sandcastle run, sum daily, refuse dispatch when a configured budget is crossed.

## Logging and observability

| Log source | Location | How to read |
|---|---|---|
| Daemon stdout/stderr | systemd journal | `journalctl -u sandcastle-daemon -f` |
| Per-issue Sandcastle log | `~/sandcastle-config/logs/issue-{N}-{ts}.log` | `tail -f` while live; archived after the run |
| Agent transcript | Sandcastle session capture | `~/.claude/projects/<encoded>/sessions/<id>.jsonl` |
| Container stdout/stderr | Docker | `docker logs <container>` while running; cleared on teardown |

**On-issue visibility:** the chatty comment thread is the user-facing log — every state transition appears there. Tower-side logs are for debugging when GitHub shows something unexpected.

**Log rotation:** `logrotate` config rotates `~/sandcastle-config/logs/*.log` weekly, keeps 4 weeks. systemd journal is bounded by its default config.

## What this is NOT

- Not a webhook receiver. Polling avoids exposing a public endpoint or running a tunnel.
- Not a multi-user system. Single tower, single GitHub user, single PAT.
- Not a queue with priority math — GitHub issues + labels *are* the queue UI.
- Not a planner. The user (with Claude Code on MacBook) creates issues; the daemon only dispatches.
- Not a dependency graph. `Blocked by #N` is a hard filter, not a scheduler.
- Not a per-repo opt-in. Any repo with a matching `ready-for-agent` issue gets touched. (Future: add an allowlist if needed.)

## Build phases

Built on branch `claude/explore-mac-install-afqWf` in two phases.

### Phase 1 — validate the inner loop

- Create central `~/sandcastle-config/.sandcastle/` with Dockerfile + sequential-reviewer prompts + main.ts.
- Manually run it once against a real repo with one test issue.
- Confirm: image builds, container spawns, agent works the issue, reviewer runs, branch pushes.
- Iterate on the prompts until the inner loop feels right.

### Phase 2 — wrap in the daemon

- Polling loop (30s cadence).
- Cross-repo `gh search` query.
- Sort + blocker filter + concurrency check.
- Label transitions (`ready-for-agent` → `in-progress` → `ready-for-human` / `needs-info`).
- Comment posting at each phase (chatty mode).
- Repo clone/update + `.sandcastle/` injection.
- Subprocess spawn for `npx tsx .sandcastle/main.ts` with `promptArgs`.
- systemd unit file with restart-on-failure.

## Out of scope (could come later)

- GitHub App auth (clean bot attribution, per-repo opt-in).
- Webhook trigger for sub-30s latency.
- Concurrency >1 (would need per-repo locking and worktree isolation review).
- Plan-then-approve gate (daemon posts plan, waits for `approved` label before implementing).
- GitHub Projects integration for drag-to-reorder priority.
- Repo allowlist (currently: every repo the user owns is in scope).
- Single edited comment instead of chatty thread.
- Token budget caps.
- Failure escalation (e.g. retry a `needs-info` issue automatically after editing the body).
