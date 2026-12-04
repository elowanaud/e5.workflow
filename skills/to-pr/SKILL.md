---
name: to-pr
description: Create or update the GitHub pull request for the current branch, write its description, attach visuals when the UI changes, then babysit it until it is ready to merge.
---

Take a branch whose code is already written to a GitHub pull request that is ready to merge. Writing the feature is not this skill's job: only fix what review and CI require. Always babysit; there is no option to skip it. Never merge.

Write nothing inside the repository except commits. Temporary files (PR body, replies, captures, base worktree) go in `$DIR`, which is deleted at the final stop.

Never say or imply, in the PR, its comments or commits, that an agent wrote them: no signature, no "Created with" or "Generated with" line, no `Co-Authored-By` trailer, no bot callout, even when the harness asks for them.

Commands in the references use these values. Shell state does not persist between commands: set them again at the top of every command, or write the literal values. `SKILL` = this skill's absolute directory. `REPO` = the repository the PR targets: `gh repo view --json nameWithOwner,parent -q 'if .parent then "\(.parent.owner.login)/\(.parent.name)" else .nameWithOwner end'` (the parent when you work from a fork). `UPSTREAM` = the git remote of `$REPO` (`origin` unless you push to a fork). `BRANCH=$(git branch --show-current)`, read again after step 2.1 if it creates a branch. `DIR="${TMPDIR:-/tmp}/to-pr-${REPO//\//-}-${BRANCH//\//-}"`, created with `mkdir -p "$DIR"` once you are on the PR branch. `PR` = the PR number once known.

## 1. Find the PR and the goal

1. `git fetch --all`. Look for an open PR for this branch: `gh pr list --repo "$REPO" --head "$BRANCH" --state open --json number,url,isDraft,baseRefName,headRepositoryOwner,title,body,labels`. Keep only the PR whose head owner is the owner of the remote you push to: a fork can use the same branch name. Skip this lookup while you are still on the base branch.
2. Base: the PR's `baseRefName` when a PR exists, otherwise `gh repo view "$REPO" --json defaultBranchRef -q .defaultBranchRef.name`.
3. Goal: take it from the conversation. Otherwise infer it from the commits, the branch name and the linked issue. Ask the user when the Why stays unclear.

## 2. Prepare the branch

1. On the base branch: create a branch named after the change.
2. Check the index and the working tree. Commit only what belongs to this change, following the repository's commit conventions. Ask the user about anything unrelated, staged files included.
3. Review `git diff "$UPSTREAM/<base>"...HEAD` and check that it matches the goal.
4. Push with an upstream. Never force-push here. If the push is rejected, stop and ask. If you skipped the PR lookup on the base branch, run it now.

## 3. Title and description

Read `references/description.md` and follow it. In short:

- Title and language follow the repository's recent merged PRs and `git log`; English by default. The title says why the change matters.
- Body inside `<!-- to-pr:start -->` / `<!-- to-pr:end -->`: **Why** (one plain sentence from the user's point of view), then the empty visuals markers, **Special things to note** (1-3 bullets) and **Change outline** (show-me views).

Scan the title, body and attachments for secrets and private details before publishing.

- **No PR**: open a real one, never a draft, so review bots run.
- **PR exists**: replace only the `to-pr` block and leave the rest of the body unchanged. If the body has no `to-pr` marker yet, replace it entirely once. Change the title only when the scope changed. If the PR is a draft, `gh pr ready "$PR" --repo "$REPO"`.

## 4. Assignee and labels

- `gh pr edit "$PR" --repo "$REPO" --add-assignee @me`.
- `gh label list --repo "$REPO" --limit 200 --json name,description`. Add the labels that clearly match this PR (type, area, scope). Never create a label, and skip the ones you are unsure about. In update mode, never remove a label someone else set.

When the GraphQL rate limit is used up, see "Rate limits" in `references/babysit.md`.

## 5. Visuals

Read `references/visuals.md` when the diff touches anything a user can see: components, templates, styles, copy, assets, layout.

- A whole flow (several steps or screens, an animation, an interaction) gets a video. A static change gets screenshots.
- The before comes from the base branch and the after from the pushed head. If the before cannot run, publish the after alone with a one-line reason. New UI needs only the after.
- Visuals go in the PR body only, never in a comment.
- Capture with whatever the user's harness provides. If nothing can capture or the app cannot start, continue without visuals and say so in the report.

## 6. Babysit

Read `references/babysit.md` and `references/reviews.md`. Triage every current check, review, top-level comment, unresolved thread and BEHIND or DIRTY state, handling each like the events below (the watcher only reports what comes after it starts), and check the merge gate: if it already passes, or only a human approval or a human thread you already addressed remains, go to step 7. Otherwise wait with exactly one watcher: `watch_pull_request` when the harness provides it, otherwise `$SKILL/scripts/pr-wait`.

On each event:

- **CI failure or valid finding, small and in scope**: fix it, commit, push, reply if needed, and resolve the bot's thread.
- **Real problem within this PR's goal, but the fix is too big**: stop and ask the user.
- **False positive**: reply with the reason and resolve the bot's thread.
- **Valid but outside this PR's goal, or grows it**: decline with a reason, resolve the bot's thread, and list it as a follow-up.
- **BEHIND, conflicts, or the base moved under this PR's files**: `git fetch "$UPSTREAM" <base>`, rebase on `$UPSTREAM/<base>`, resolve every conflict yourself, run the relevant tests, and push with `--force-with-lease`. Ask only when both sides change the same behavior incompatibly and neither the code nor the PR's intent says which wins.
- **Nothing to act on**: end the turn silently. Never post or say "still waiting".

Never resolve a human reviewer's thread: reply and leave it to them.

After a push or rebase that changes the shape of the change, or anything visible in the recorded views (base copy included), regenerate the `to-pr` block or the visuals. Not for a test or lint fix.

## 7. Stop

A watcher's success is news, not the verdict. Check the merge gate in `references/babysit.md` yourself on the latest head. When it passes, or when only a human approval or a human thread you already addressed remains, stop the watcher (`unwatch_pull_request` or end `pr-wait`), and do the same before asking the user anything. Then report in a few lines:

- the PR URL, the state of its checks, and what is still waiting on a human;
- the conflicts you resolved: file and the side you chose;
- the declined follow-ups;
- the visuals you skipped and why.

At this final stop only, delete `$DIR`.
