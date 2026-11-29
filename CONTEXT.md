# Context

Active memory across sessions. Rewritten at the end of every session that changes code or docs (see `RULES.md`). Keep it to what git, `gh issue list` and the code can't tell you, under ~30 lines.

## Current status

- M2–M8 built and running (2026-10-07). Agent docs layer in place (2026-10-15); `PLAN.md` retired.
- Web UI served by the daemon (#22, ADR-0018), off unless `UI_TOKEN` is set. Image build, firewall rule, published port and SIGTERM forwarding never run in Docker. The learning loop (#9) is design-only, so the UI log shows only failed `job_runs`.
- Firewall DNS fix (#29): port 53 open to uid 0 only when resolv.conf is `127.0.0.11`. Verified on the dev machine; production server not checked.
- #30 (branch test env, ADR-0019) and #32 (WIP limit in env `MAX_PRS_IN_REVIEW`) are merged to `main`. Whether the server runs them is not verified.
- Review send-backs work on real GitHub: earth-scope #74 / PR #96 went through several review rounds on 2026-11-28/29. CI send-back (#19) still not seen live.
- Branch `fix/review-handover-gaps` (2026-11-29): from PR #96 rounds. Inline comments are dated by their review's submission (a draft written before a handover was silently skipped); comments arriving while the issue sits in `approved` join that queued build; feedback held behind a CI fix is sent back. Tested with fakes only.
- Earth Scope: #74 / PR #96 in owner QA (Stripe billing). #75, #76, #87–#94 `needs-decision`; #37 / PR #85 blocked on a question; #21 / PR #72 blocked on E2E; #77, #86 depend on #74/#91.
- Owner added the **Workflows** permission to the earth-scope App (2026-11-25; installation acceptance not verified). The agent may add only the `.backlog-runner.env` load step to CI workflows; not enforced by the runner, so review workflow edits in bot PRs.

## Next steps

- Merge and deploy `fix/review-handover-gaps`.
- On PR #96 (2026-11-29 09:33) a build started 34 min after the 08:59 handover; cause not checked. Run `failures` / `status` on the server to see what held it (usage gate, window, other job).
- Relabel earth-scope #21 `state:pr-review` (not `approved`) so sync sends the Playwright failure to fix-ci; answer #37 on the issue.
- On the server: `docker compose exec runner cat /data/state/firewall.json` (`ok: false` means jobs were refused before #29); set `UI_TOKEN` and check the UI end to end, including the README's agent-block `curl`.
- Test the runner-only firewall rule (ADR-0016) in a real container; expect `firewall: verified` with no `WARNING`.
- Any target repo whose `.backlog-runner.json` set `wip.prsInReview` to something other than 3 needs `MAX_PRS_IN_REVIEW` in its `.env`, or it silently drops to 3.

## Known issues

- Usage readings are usually unknown until a threshold event arrives; the `allow` policy covers it (ADR-0008).
- `status` doesn't print `job_runs.detail`; use `failures` for the reason a run failed.
- A resumed build whose checkpoint already held every task, and whose apply adds nothing, blocks with "Agent produced no commits".
- The agent's own shell doesn't see `.backlog-runner.env` entries it adds mid-run; only the runner's gates (and the next Claude call) do.
- A reminder comment (quote-reply) on a PR counts as new feedback and starts another round, even if the work is already pushed.
- The bot never replies on or resolves inline review threads; its only report is the "Addressed" comment on the issue.
