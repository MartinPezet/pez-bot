# Architecture

How the pieces fit and the mechanics the code alone doesn't explain. Read when a change touches more than one module or crosses the runner/agent boundary. Operator-facing behaviour (commands, env vars, `.backlog-runner.json`, security model) lives in `README.md`; the reasons behind choices live in `docs/adr/`.

## Shape

```
┌──────────────────────── runner container ───────────────────────────────┐
│ tini (PID 1)                                                              │
│  └─ entrypoint.sh (root): firewall up → self-check → chown volumes        │
│       │                   └─ root loop: re-resolve firewall every 15 min  │
│       └─ setpriv → node dist/cli.js daemon   (uid runner, no caps)        │
│            ├─ Scheduler (croner → one in-process queue, SQLite lease)     │
│            ├─ Jobs: sync · work (propose | build) · triage · summary ·    │
│            │        update · cleanup · setup · migrate-prd                │
│            ├─ GitHub layer (GraphQL + REST via fetch; DRY_RUN → log only) │
│            ├─ Digest (Discussions, batched per job)                       │
│            ├─ UsageGauge · BudgetRules · RunWindows                       │
│            ├─ UI (:8377, Basic auth) → spawns the CLI                     │
│            └─ sudo -u agent → claude -p … / install / gates               │
└───────────┬─────────────────────────────────────────────────────────────┘
            │ internal network `testnet` (no egress)
   ┌────────┴────────┐
   postgres-test     redis-test
```

`src/` folders map one-to-one onto the boxes above.

## State

- **GitHub is the source of truth.** `state:*` labels are the state machine (flow diagram in `README.md`).
- **SQLite holds only runner-local facts:** job runs, usage readings, digest IDs, checkpoints, update history, caches, and the job lease.
- **Project config is read from the target repo's default branch at job start**, never from a worktree, so agent edits can't change config or inject prompt overrides.
- **The one worktree-read file is `.backlog-runner.env`** (ADR-0019): dummy test env the agent adds for its own code. `agentEnv(d, dir)` reads it fresh on every call and lays it *under* everything the runner sets; `runGates` fails on refused entries before running any gate.

## Job wrapper

Every job runs through one wrapper: take the lease → insert a `job_runs` row → run → record outcome, duration and est. cost → flush the digest batch → heartbeat → per-job cleanup → health ping (or `/fail`). CLI invocations that find the lease held exit 75; read-only commands (`status`, `usage`) skip it.

## Proposal review

`propose` writes the change on a fresh `change/issue-N` worktree and validates it. A second Claude call (prompt `review-proposal`, model `review`, read-only tools, `--json-schema`) then checks it against the issue and its trusted thread and returns `pass`, `revise` (with gaps) or `needs-decision`. `revise` runs the writer again (prompt `revise-proposal`), then validation and review again, up to `maxFixAttempts` times before it blocks. An unreadable verdict blocks; it never passes. On `pass` only the change folder is committed and pushed to `change/issue-N`, with no PR, and the issue goes to `approved`. `build` resumes that branch, so it starts one commit ahead of the default branch: "no commits" means none since the run began.

## Checkpoints (build and propose)

The Claude wrapper watches the stream-json output. On `rate_limit_event.status == "rejected"`, window end + grace, or SIGTERM, it sends **SIGINT** (clean turn end), then SIGTERM after 30 s. SIGTERM alone exits 143 with no result. The runner then commits leftovers as `wip: checkpoint …`, pushes `change/issue-N` (build only; a propose just re-runs), returns the issue to `approved`/`ready`, writes `checkpoints` + `paused_until`, and posts to the digest. The next build finds the branch and resumes.

The agent's own `git commit` can be refused by Claude Code's permission layer: under `PERMISSION_MODE=auto` its classifier refused commits to `.github/` and `infra/` (earth-scope #74). The prompts tell it to leave such edits uncommitted rather than block: the build always commits leftovers as `chore: runner leftovers` before pushing. `block()` quotes a failed push in its comment, because the work then exists only in the kept worktree.

## Stop signals

Agents end with `NEEDS_DECISION:`, `NEEDS_SPLIT:` or `BLOCKED:`. The parser takes the **last** match in the final result text (multiline `^(NEEDS_DECISION|NEEDS_SPLIT|BLOCKED):\s*(.*)`), because agents sometimes quote the protocol earlier. Triage instead returns `--json-schema` output, re-validated with zod.

## CI on review PRs

`sync` reads the status check rollup of each open review PR. A failed implementation PR gets its log tail stored in `kv` and returns to `approved`; the next build skips apply, seeds the fix loop with that log (prompt `fix-ci`, since it was never compared with the default branch), and pushes to the same PR. WIP limits don't hold it, because it adds no PR. Attempts are capped by `maxFixAttempts`, and `block()` clears them. An unreadable log blocks straight away.

Otherwise `sync` looks for new comments by `allowedAuthors` on the open implementation PR: conversation comments, review bodies and inline comments, newer than the `review.seen.<pr>` watermark (none on first sight, so every earlier comment counts). An inline comment is dated by its review's submission, not its draft. They go into `kv` and the issue returns to `approved`; comments that arrive while it waits there join that queued build, and those that arrive during the build wait for the next round. Feedback held back by a CI fix is sent back once the issue is in `pr-review` again; the next build skips apply, seeds the fix loop with them (prompt `fix-review`) and pushes to the same PR. Failed CI goes first. If the agent commits nothing (a question, or nothing to change), its answer is posted and the issue goes back to `pr-review`. Feedback isn't capped: each round needs a new human comment. `block()` keeps it, so a relabel to `approved` retries it.

## Gotchas

- **The UI port is reachable from agent code unless blocked:** they share a network namespace, loopback included, so `init-firewall.sh` rejects the agent uid ahead of the loopback accept (ADR-0018). `UI_PORT` is set in both that script and `src/ui/server.ts`.
- **UI commands are the daemon's children:** on shutdown they get SIGTERM so jobs can checkpoint, and share `stop_grace_period` with the daemon. Commands run through `docker compose exec` don't get this.
- **CI logs need a firewall exception:** `/actions/jobs/{id}/logs` redirects to `productionresultssaN.blob.core.windows.net`, allowed for the runner uid only (ADR-0016). Annotations are reachable from anywhere but often say only `Process completed with exit code 1`.
- **The end of a job log is cleanup, not the failure:** after a failed step, GitHub's "Stop containers" step prints each service container's whole log (hundreds of Postgres health-check lines). `failingStep()` keeps only the step from its `##[group]Run` line to the first `##[error]` before tailing it.
- **Claude Code allowlist syntax** is `Bash(git diff *)` (space before `*`), not the older `Bash(git diff:*)`.
- **`DISABLE_AUTOUPDATER=1`, never `DISABLE_UPDATES`**: the latter also blocks `claude update`/`claude install`, which the `update` job needs.
- **An empty `--allowedTools` list makes the CLI reject the call.** Omit the flag instead.
- **Agent umask:** sudo unions umasks, so `sudoers.agent` sets `umask=0002`; otherwise the runner can't commit or delete agent-written files.
- **Firewall DNS** is allowed to the resolvers in `/etc/resolv.conf`, not just `127.0.0.11` (only present on user-defined networks). Behind `127.0.0.11`, Docker's embedded resolver forwards upstream from inside the container's network namespace as root (seen on engine 20.10), to host resolvers the container can't see, so port 53 to any address is open to uid 0 only. Docker may write its `127.0.0.11` NAT rules with iptables-legacy while the image uses nft; the nft flush leaves them in place, so the preservation step finding nothing is fine.
- **Dry run covers git:** `DRY_RUN=1` also skips `git push` and remote branch deletion.
- **Schedule overrides are read at daemon start**; changes need a restart.
- **GitHub Discussions:** no title filter (page and match exactly, then cache the node ID); `replyToId` must be a top-level comment; no mutation creates categories.
- **Superpowers can't be version-pinned**, so its rollback uninstalls it.

## Tests

Unit tests use fakes for `Git`, `GitHub`, `Claude`, `Clock` and `Fs` (`test/fakes.ts`) and never shell out. Window tests cover Europe/London DST switches, midnight-crossing windows, and Friday/Sunday-night anchoring. `scripts/e2e-dry-run.sh` exercises the whole stack against a sandbox repo.
