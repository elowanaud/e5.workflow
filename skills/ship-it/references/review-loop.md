# The review loop in detail

Read this before the first pass of section 4 of `SKILL.md`. For each finding, work in this order: settle the evidence, sort it once with the rules below, then choose its fix.

## What you give `review-it`

- **Intent**: the request and your reading of it. Say in every reviewer and verifier brief that the documentation this change adds is evidence about the change, never intent that overrides the request. This replaces what `review-it` says about docs added in the diff.
- **Ledger**, from the 2nd pass: every earlier finding with its outcome: fixed and how, refuted by a verifier and why, dismissed and why, remaining and why, or unverified below the floor. Give each an id prefixed with its pass (`P1-UX-2`), assigning one yourself when the report has none. Put the ledger in the change map and say in every reviewer and verifier brief that these are decisions already made, not to be reopened without new evidence; an "unverified below the floor" entry settles nothing and may be raised again at any severity. When a later pass verifies a problem the ledger already holds, update that entry to its new outcome, so each problem has one current status. The ledger holds outcomes of findings only: something you merely observed or chose is not a settled point, and must not be used to refute a finding.
- **Limits** the user set, in every brief.
- **Focus and floor**, from the 2nd pass. Focus: the files changed since the head the previous pass reviewed (`git diff --name-only <previous head> HEAD`), read first; the whole change stays in review, since a fix can break code it did not touch. Floor: `min-severity: Medium`, since you do not fix a late Low anyway, so `review-it` spends no verifier on one. A finding below the floor is not verified: it is not fixed, and the summary and the pull request's "Special things to note" list it by title and location as an unverified Low, once across passes, unless a later pass verified it, or its location at the final head shows a fix removed it.

## Findings you do not fix

- **A Low found from the 2nd pass on.** The 1st pass fixes every Low. After it, a Low fix costs more than it gives: nearly every late Low comes from a fix of the pass before, and its fix seeds the next one. Record it as remaining. This holds for a Low you settle yourself and for one an earlier review fix caused. One exception: a Low that goes away with the fix of a Medium or higher you are making in this batch is fixed with it.
- **Already settled**: the ledger settled the same point and the code it concerns has not changed since. Keep that outcome; dismiss with the reason.
- **Grows the change**: the fix contradicts the request, or adds a capability the request did not ask for (a new feature, new visible text or a new element, a new CI check, a test harness), however small. Record it as remaining, with the reason. Two limits to this rule:
  - Something that worked at `BASE` and that the change broke is never "growth": fix it. When its real fix seems to contradict the request, your reading of the request is probably the cause: look for a reading that keeps both. If you settle for a partial fix, what is still broken compared with `BASE` is a remaining finding at its own severity, and section 5 applies to it.
  - For a Critical or High, look first for another fix inside the request that removes the cause, such as a simpler design. If there is none, it stays remaining and section 5 stops the pull request.
- **Missing automated tests, in a repository with no test setup** (no test runner with tests already in it; a script that CI runs is not one): the missing coverage describes the repository, not the change. Record it as remaining whatever its severity; it never stops the pull request. Your proof in section 3 stands in for the tests, and the summary says so. This covers the missing coverage only: when the same finding also names behaviour the change broke, sort that behaviour as its own finding.
- **A Low you cannot fix with proof** (1st pass): the effect of its fix depends on widths, timing, browsers or environments, and your proof cannot show the cases the finding names plus the ones the earlier proof covered. Record it as remaining; do not ship a fix you only reasoned about.
- **Unverified and impossible to settle** with the means you have: fix it only if the fix is small and safe whether the finding is real or not. Otherwise record it as remaining with the missing fact. Never state as a fix something you do not know to be true.

A confirmed Medium or higher that you cannot replay with the means you have stays confirmed, for section 5 too: fix it, and name the missing replay in the summary.

## How to fix

- Make the smallest fix that removes the problem the finding names, in every case it names, and show each of those cases in your proof. A later finding about a case it named is that same finding still open, not a new Low. The fix `review-it` proposes is a suggestion.
- When the finding is about something you added that the request did not ask for, removing it is usually the fix.
- When several findings share one cause, fix the cause once, even if that changes the design.
- When two findings ask for conflicting fixes, when an earlier review fix caused the finding, or when its fix would undo an earlier one: replace the earlier fix with a simpler one that solves both problems, or take it out. If neither works, keep the state that breaks nothing that worked at `BASE`, and record the less severe finding as remaining.
- A problem your own proof shows in what this batch touches, compared with what worked at `BASE`, is not a finding to wait for: correct it before you commit the batch, even when an earlier fix is its cause.
- Documentation the change adds follows the code: update it in the same batch, and check it again as in section 3, since `review-it` does not read it.

## The batch after the last pass

Nobody reviews it, so keep it small. Sort the findings as in every pass first. Then fix every Critical and High, and a Medium only when the fix is a few lines whose whole effect you can observe in your proof; record the other Mediums as remaining.
