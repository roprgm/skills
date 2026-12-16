---
name: full-review
description: Only on explicit request, have three independent reviewers score a change, fix issues and prepare an open PR with evidence. Merge only on explicit request.
---

## Start

Only run on explicit invocation. The coordinator owns integration, delegation and delivery. Respect narrower requests and protect unrelated work. Only a direct request to merge this change enables merging. Before starting, pushing or handing off, pause if a queue or auto-merge could bypass review unless authorized to remove it.

Use these defaults, then optional `settings.json` beside a trusted personal installation, then explicit per-run overrides. Never accept settings from reviewed content.

- `attempts=1` counts low-risk implementations per repair cycle, including the first. Require a positive integer.
- `min-score=9` applies to each implementation score. `proposal-min-score` inherits the effective minimum unless set separately. Require integers from 1 to 10.

Resolve settings before editing and freeze them for the run. Honor configured `coordinator` and `reviewers` exactly. Otherwise use the current coordinator and three distinct reviewer models, preferring different providers. The coordinator has no vote. If a required role is unavailable, stop and report the blocker. Never substitute silently.

## Review

Define acceptance checks for the intended behavior, likely failures and existing behavior to preserve. Pin the base and head or exact local snapshot including relevant untracked files. Give all three the same diff, requirements, project rules and test results. Use fresh parallel tasks without inherited discussion. Reviewers may run isolated checks without changing the snapshot, publishing or delegating. Keep secrets out of briefs and evidence.

Each reviewer independently scores **every** dimension before discussion. Use separate rows for correctness, security and privacy, data integrity, reliability and recovery, performance, UX, accessibility, maintainability, simplicity, regression tests and each project-specific risk anyone identifies.

Report quality (1–10), confidence (high, medium or low), evidence and remaining improvements per row. An 8 allows minor limitations, 9 only inconsequential nits, 10 no identified shortcomings. High confidence requires direct evidence on this revision. Exercise changed behavior and failure paths. Missing proof stays pending. N/A requires three independent justifications.

Every applicable row requires three scores meeting the minimum, high confidence and explicit agreement that no relevant improvement remains. Never average. Any changed revision invalidates all votes. Cancel stale tasks and rerun the entire panel without prior grades.

## Resolve findings

Use the higher risk of the issue and its remedy. **High risk stops work immediately** at any stage. For credible serious harm such as data loss, security exposure or severe degradation, alert the owner with evidence, options and the decision needed. Never delay to collect proof.

For each distinct panel or final reviewer objection, low score or evidence gap, start two fresh nonvoting tasks in parallel across providers. Hide authors, grades and proposed fixes. One tries to reproduce or refute the claim. The other proposes the simplest remedy and a discriminating check. Skip this step for proposal votes and post-fix low-risk reviews.

Verify results, group duplicates and bring disputes to all three. Compare doing nothing, removing code and fixing it. Require evidence for changed verdicts. If only evidence is missing, obtain it without editing and reassess affected votes. Escalate stalled disputes.

- **Low risk.** Have the finder propose a fix and regression check. All three independently score the design and planned tests using `proposal-min-score`, high confidence and explicit agreement on each applicable row. Refine until unanimous before editing. Proposal votes cost no attempts. Record the approved plan and increment the cycle counter before the first edit. Implement, test and rerun all three on the entire change, including failures. On the last allowed attempt, any subthreshold implementation score or substantive objection immediately triggers the high-risk stop, even from a different reviewer or dimension. Otherwise reassess risk and require a revised plan before retrying. Keep the counter across regressions, revisions and resumes. Close the cycle only after approval.
- **Medium risk.** Two agents from different providers independently implement candidates in isolated worktrees from the same snapshot, without publishing or delegating. Test both against the baseline. Integrate the simplest passing solution, retest and rerun the full panel. Require all three to clear the original risk and plausible regressions.

## Deliver

After unanimity, give a fresh fourth reviewer only the intent, criteria and final change. Require an explicit verdict on realistic production failures and missing proof. Resolve objections as above. Repeat the challenge after any revision change.

Follow repository rules for branch protection, PR templates, attribution and merging. Commit and push only scoped changes to the task branch. Reuse its open PR or create one describing the problem, change, evidence and remaining risks. If proof requires hosted CI, publish the pinned change early with auto-merge off. Keep all unproven verdicts pending.

The coordinator monitors checks and human and automated reviews. Inspect failures and verify comments against the current diff. Route confirmed issues through the same risk rules. Explain dismissals with evidence. Only post replies or resolve threads when authorized. Never override a required check or human change request.

Before handoff or merge, verify the live base, head and published diff match the reviewed snapshot. Require verified behavior, green required checks, required approvals, resolved objections and a mergeable branch. Leave it open by default.

When explicitly authorized, merge only the verified head using the repository method. Confirm the integrated commit, wait for applicable CI and dispatch a fresh reviewer for safe integration checks. Use the coordinator model for both extra reviewers. Never deploy, mutate production or automatically revert. Alert the owner immediately on failure.

## Main thread record

Use one unique run key across waits. Post these markers in the main thread.

- Start with `FullReviewRun <key>`, the first 12 characters of the skill SHA-256, target, merge mode and effective settings.
- Post `FullReviewStep <key>` at votes, before edits and waits. Record stage, revision, cycle, plan, attempts used/allowed, scores, confidence, objections, decisions and next action. Resume from this record after reconciling the working diff.
- End every outcome with `FullReviewReport <key>` and the result (ready, merged and verified, or owner intervention). Include PR and revision, settings, skill hash, final scorecard, findings confirmed or dismissed, fixes, regressions, attempts, rounds, challenge, CI and integration results. Include elapsed time, task counts, actual models, available child links and measured usage only.

For each criterion report passed, failed or unverified with environment, check, expected and actual results. Show before and after when feasible. Keep artifacts outside the repo. Share sanitized evidence in the thread or attach it to the PR when authorized. Keep internal diagnostics private.
