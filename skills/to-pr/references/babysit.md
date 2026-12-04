# Babysit

## One watcher per PR

Never write your own watcher, polling loop or `sleep` loop. Every watcher on a GitHub account shares one rate limit. Never run two watchers on the same PR.

### `watch_pull_request` (when the harness provides it)

Handle the current checks and threads first, then call `watch_pull_request` and end the turn. A wake reports a failed check, the required checks passing, a comment or review, or a conflict.

- It reports conflicts, not BEHIND: check BEHIND yourself.
- Only the thread that owns the PR watches it. A delegated child never watches.
- Call `unwatch_pull_request` before you stop or ask the user anything. A watched thread stays out of the user's inbox.
- "Stopped watching, could not read it" usually means the rate limit is used up: see "Rate limits".

### `$SKILL/scripts/pr-wait` (otherwise)

```bash
"$SKILL/scripts/pr-wait" "$PR" --repo "$REPO" --until ready
```

It prints one line per real event and follows new pushes by itself. Exit codes:

- **0**: the condition is met or the PR merged.
- **1**: it needs you: a required check failed, a conflict, unresolved threads, a BEHIND branch (`ready`), the PR closed, or a `pr-wait stopped:` line (GitHub unreachable, usually the rate limit: see "Rate limits").
- **2**: bad input, or another `pr-wait` already holds the lock for this PR.

With `--until any-change`, an ordinary event exits 0; a closed PR or a `pr-wait stopped:` line still exits 1. Act on the printed line either way.

Choosing the condition:

- **`ready`**: required checks green, Greptile or Macroscope reviewed the head, no unresolved threads. Use it when recent PRs in the repo show a Greptile or Macroscope check or comment. If the bot does not review new heads, switch to `green`.
- **`green`**: required checks only (every non-bot CI check when the base requires none; no CI at all after a minute without any check). Replace `ready` with it when the repo has neither bot, since `ready` would never exit.

Running it:

- With a monitor tool, run it under the monitor (timeout one hour) so each line wakes you.
- Without one, check the merge gate, then run it in the foreground with `--until any-change` and the longest command timeout the harness allows (for example 10 minutes): each event ends the command and hands control back to you. Its very first run exits at once with `baseline recorded`: triage reviews, comments and threads again, then check the gate. Handle the event, check the gate, and start it again while the gate is still pending. This loop replaces "end the turn silently".
- On its first run for a PR, or after more than 6 hours, it records the existing state silently, then prints `baseline recorded`. Under a monitor, triage again and check the merge gate when that line arrives, so nothing that landed since your triage is missed.
- If it exits 0 while the merge gate is still pending (for example a reviewer it does not wait for), or exits 1 on a human thread you already handled while something else is still pending, start it again with `--until any-change`, so only a new event wakes you.
- Keep a running watcher through your pushes. Start a new one only after it exits, after a timeout of the monitor or of the command, or after a resume. It remembers what it already reported.
- Stop it before you ask the user anything or stop babysitting.

## Rate limits

Check with `gh api rate_limit --jq .resources.graphql`. If `remaining` is near 0, wait for `reset` with one background command, then resume. Never retry in a tight loop.

`gh pr create`, `gh pr view`, `gh pr list`, `gh pr edit` and `gh pr checks` use GraphQL. The REST quota is separate and usually still has room:

- create: `gh api "repos/$REPO/pulls" -f title=... -f head=<branch> -f base=<base> -F body=@"$DIR/body.md"` (from a fork: `head=<fork-owner>:<branch>`)
- read a PR: `gh api "repos/$REPO/pulls/$PR"`
- read checks: `gh api "repos/$REPO/commits/<sha>/check-runs"` and `gh api "repos/$REPO/commits/<sha>/status"` (older status integrations)
- body: `gh api -X PATCH "repos/$REPO/pulls/$PR" -F body=@"$DIR/body.md"`
- add labels and assignee (never PATCH them: that replaces the existing set): `gh api "repos/$REPO/issues/$PR/labels" -f "labels[]=<name>"`, `gh api "repos/$REPO/issues/$PR/assignees" -f "assignees[]=$(gh api user -q .login)"`

## CI failures

Act on the checks of the latest head. Tell repository failures from infrastructure flakes: re-run a flake once; fix a real failure, commit and push the fix, so the checks run on the new head. A fix that is more than a small, in-scope change goes to the user.

## Base branch and conflicts

- `pr-wait` reports new base commits that touch this PR's files, and BEHIND or DIRTY states.
- Fetch the base right before each rebase (`git fetch "$UPSTREAM" <base>`), then rebase on `$UPSTREAM/<base>`, resolve every conflict, run the tests that cover the touched files, and push with `--force-with-lease`.
- Note each non-trivial resolution (file, side kept, why) for the final report.
- Stop and ask only when both sides change the same behavior incompatibly and neither the code nor the PR's intent says which wins.
- If an overlapping PR makes this one obsolete, stop, report it, and ask before closing anything.

## Merge gate

Check it yourself on the latest head:

- `gh pr view "$PR" --repo "$REPO" --json state,headRefOid,mergeStateStatus,reviewDecision,statusCheckRollup`. If `state` is `MERGED` or `CLOSED`, someone else ended the PR: stop babysitting and report that.
- `gh pr checks "$PR" --repo "$REPO" --required`. It lists only checks that have reported, so compare it with the configured ones: `gh api "repos/$REPO/branches/<base>" --jq '.protection.required_status_checks.contexts[]?'` and `gh api "repos/$REPO/rules/branches/<base>" --jq '.[] | select(.type == "required_status_checks") | .parameters.required_status_checks[].context'`. A required check that has not reported is pending. A 403 or 404 from these endpoints on a plan without protection or rulesets means none are configured: rely on the checks that ran.
- the thread list in `reviews.md`

The PR is ready when:

- the required checks are green on that head; with none required, every CI check is green, or no head of this PR ever had a check;
- every review bot that reviews new heads in this repo reviewed that head; a bot that reviews only once needs its earlier review handled (CodeRabbit is advisory: never wait for it);
- a PR opened or pushed less than a minute ago with no check at all is not ready yet: checks may still be registering;
- no bot thread is unresolved;
- `mergeStateStatus` is neither BEHIND nor DIRTY;
- no base commit that landed after the last green run touches this PR's files.

`UNKNOWN` means GitHub is still computing: check again. What only a human can clear goes in the report as "waiting on": a required approval (`BLOCKED` with `reviewDecision` `REVIEW_REQUIRED` or `CHANGES_REQUESTED`, once checks, threads and the other branch rules such as signed commits or deployments are satisfied), or a human reviewer's open thread whose finding you already addressed (fixed, answered or declined). Any other `BLOCKED` is not ready: find the blocker.

This skill never merges.
