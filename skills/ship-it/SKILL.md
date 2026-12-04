---
name: ship-it
description: Implement the user's request end to end. Implement it, test it, loop review-it for up to three passes (the first fixes every confirmed finding in scope, the next ones Medium and above), then open the pull request with to-pr. Never merges. Use only when the user says "ship it" or invokes /ship-it, never for an ordinary implementation request.
---

Take the user's request from its current state to an open pull request that is ready to merge: implement, prove, review until clean, then hand the branch to `to-pr`. Never merge.

Never ask the user a question, in this skill or in the skills it invokes. Wherever a question would be needed, this skill names the path to take instead; take it and say so in the final summary. Everything else you decide yourself with a sensible default, and you list those decisions in the summary.

Invoke `review-it` and `to-pr` with the Skill tool. When it cannot load one, read its `SKILL.md` next to this skill (`../review-it/SKILL.md`, `../to-pr/SKILL.md`), with the references it names, and follow it in full. A limit the user set (what not to touch, read or use) wins over any step of these skills: do the nearest thing the limit allows and report it.

## 1. Understand the request

The request is what the user asked for in this conversation, with any spec, plan or file it points to. When it can be read in several ways, pick the most reasonable reading, preferring one that keeps what works today, implement that one, and open the final summary with it ("I read this as X rather than Y"). When the review later shows that this reading was the problem, change it and say so.

Never take a destructive or outward action beyond this task's branch and its pull request: deleting data, touching production, changing another repository or the user's files outside this one, force-pushing another branch. When the request depends on one, do the rest and report the part you left out. Temporary files, a local server and a browser used for proof are fine; close what you opened.

## 2. Implement

On the default branch, create a branch named after the change first. Leave files unrelated to the request untouched and uncommitted, and name them in the summary.

Implement the request yourself with the smallest change that works, and add nothing it did not ask for: every extra is reviewed, and fixed, like the rest. Split the work across sub-agents only when the request covers two or more domains that own disjoint files and where no domain needs another's result, for example an API and its documentation. When one domain needs something the other produces, split only if you can state it in the brief as a fixed fact (a file name, a command and its output, a route) before either starts. When you are unsure, do not split: a bad split costs more than doing the work in sequence.

When you split, read `references/split.md` and follow it.

## 3. Prove

Always test the change, without asking first. Follow the project's rules on how to test: the command, fixture or check they name. Proof is evidence you observed yourself in this session, the most direct the change allows:

- Reproduce the original failure, then watch the same reproduction pass.
- Run what the repository's CI runs: typecheck, lint, tests.
- Add one focused test that fails without the change, when the behaviour has none and the repository has a test setup: a test runner with tests already in it. A script that CI runs is not one.
- For UI and runtime behaviour, run the application and look at the change; for layout, across the whole range of widths the page supports and every state that changes it, not a few samples. Green mocked tests do not prove that it works for the user.
- Check the documentation the change adds or edits against the integrated code and against what your proof showed: every statement is true, following its instructions gives what it promises, it points to the values the code defines instead of copying them, and it claims nothing a remaining finding contradicts. `review-it` reviews code only, so nobody else reads it.

A sub-agent's "it passes" is a claim. Replay the full proof yourself on the integrated change.

Then commit, following the repository's commit conventions. Do not push: `to-pr` does that. Prove again after every batch of fixes in section 4 and every fix during the babysit: replay the earlier reproductions that exercise what the batch touched, not only the case it fixes, since a review fix can break what an earlier one proved.

## 4. Review until clean

Read `references/review-loop.md` first: it says what to give `review-it`, which findings you do not fix, and how to fix the others.

Pin `BASE` once: the merge base of `HEAD` and the fetched base branch, which is the base of this branch's open pull request when one exists and the default branch otherwise. Then run up to 3 passes:

1. Invoke `review-it` on `<BASE>..HEAD`, so it reviews the whole change every time, fixes from earlier passes included. Record the head it reviews. Give it the intent and, from the 2nd pass, the ledger of earlier outcomes, the focus and the floor `min-severity: Medium`.
2. Sort what it reports:
   - **Confirmed, new**: in the 1st pass, fix it at any severity, Low included. From the 2nd pass, fix Medium and above, and record each Low as remaining. In both cases, unless the reference says not to.
   - **Pre-existing**: do not fix. List it as a follow-up.
   - **Below the floor** (not verified): do not settle or fix it. List it by title and location as an unverified Low.
   - **Unverified**: open the code and settle it yourself. Real and new: sort it as a confirmed one. Real but already failing at `BASE`: a follow-up. Not real: dismiss it with a written reason. Impossible to settle: see the reference.
   - **Category not covered** (its reviewer failed): this pass is not clean, and the next pass covers it. A category `review-it` skipped with a reason is not one of these.
3. Fix everything marked for fixing yourself, without sub-agents, since fixes often touch the same files. Prove (section 3), then commit the batch.

The loop ends when a pass covers every selected category and marks nothing for fixing. Findings recorded as remaining do not keep it running. A "Ship" verdict is not enough: it tolerates Medium findings.

After the 3rd pass, sort its findings but run no 4th pass. Its batch of fixes is the one nobody reviews: keep it to what the reference allows. When it has fixes, the summary says that they were not reviewed again.

## 5. Decide whether to open the pull request

Stop here, with the summary and no pull request, when either is true:

- a confirmed Critical or High finding remains unfixed. An unverified one never stops it, nor does a finding about missing tests in a repository with no test setup;
- a test or check fails and you could not repair it. Include the failing output.

Otherwise continue. Every remaining finding, the unverified Lows below the floor, a last batch of fixes that was not reviewed again, and any part you had no means to test (no test setup, the application cannot start) go in the summary and in the pull request's "Special things to note", in at most three short bullets; the unverified Lows share one bullet, as `title (path:line)` entries, which may run as long as they need. Check the published body and your final summary against your ledger: every remaining finding is there, and an unverified one is named as such.

## 6. Open the pull request

Invoke `to-pr` and follow it to its final stop, babysit included. Wherever `to-pr` says to ask the user or to stop and ask, do this instead:

- **The goal or the Why is unclear**: use the reading from section 1.
- **Unrelated files in the index or the working tree**: leave them uncommitted, unstaging them if needed, and report them.
- **The push is rejected**: stop there, never force it, and report it.
- **A real problem whose fix is too big for this pull request**: decline it in the thread with the reason, list it as a follow-up, and report it.
- **A rebase conflict where both sides change the same behaviour incompatibly**: abort the rebase, leave the pull request open, and report it.
- **An overlapping pull request makes this one obsolete**: stop the babysit, close nothing, and report the overlap.

The skill ends at the final stop of `to-pr`: its merge gate passes, only a human approval or a human thread you already addressed remains, or someone else closed or merged the pull request. When CI fails and you cannot repair it, stop as well: leave the pull request open and report what blocks it.

## 7. Never merge

Never merge the pull request, enable auto-merge, enter a merge queue, push to the default branch, bypass branch protection, or delegate any of these. You may commit, push, rebase, and use `--force-with-lease` on this task's branch only.

When the pull request exists, and again before every later push, check `gh pr view --json autoMergeRequest,mergeStateStatus`. Disable auto-merge that someone enabled (`gh pr merge --disable-auto`) and take the pull request out of a merge queue, and report both. When you cannot prevent an automatic merge, stop pushing and report it.

## 8. Final summary

Write it in the user's language, in this order:

1. The reading you chose, when the request was ambiguous.
2. The pull request: its link, the state you observed (open and not merged, unless someone else closed or merged it), the state of its checks, and what still waits on a human. Or why there is none.
3. What you implemented, and how you split it across sub-agents if you did.
4. The proof: what you ran or looked at, and what it showed. Name any part you could not test.
5. The review: number of passes, then findings fixed, dismissed with their reason, remaining with their severity, how many `review-it` refuted itself, and every unverified Low below the floor as `title (path:line)`. Say when the last fixes were not reviewed again.
6. Follow-ups: pre-existing findings, and what you declined during the babysit.
7. The decisions you made alone, and anything you left out or left uncommitted.
