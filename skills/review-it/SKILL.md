---
name: review-it
description: Use when asked to review code in a PR, branch, commit, range, or uncommitted diff.
---

Review a code change with one sub-agent per relevant category, running in parallel. Verify every finding with an independent agent (when the caller sets a severity floor, only those rated at or above it), then merge and report. Change no file in the repository. The only deliverable is the report, written in the user's language. Two things matter: every reported finding is true, and the review finishes fast. Spend agents freely to get both.

## 1. Resolve the target

Stop at the first rule that matches. When the rule uses a branch, or a revision is missing locally, fetch it first (`git fetch origin <branch>`, which writes only to `.git`); resolve local SHAs and ranges without fetching. Pin base and head as SHAs; after a base-branch fetch, take the base SHA from `FETCH_HEAD` at once, before any other fetch, and use it wherever a rule says `origin/<…>`. `<default>` comes from `git symbolic-ref refs/remotes/origin/HEAD`, else `gh repo view --json defaultBranchRef`, else ask. If the fetch fails, use local refs and say so in the header:

1. `pr <n>`: base branch from `gh pr view <n> --json baseRefName` (if that fails, ask); `git fetch origin pull/<n>/head`, head = its SHA; base = `git merge-base origin/<base branch> <head>`.
2. A SHA: base = `<sha>^1`, head = `<sha>`. `A..B`: base = A, head = B. `A...B` or a branch: base = `git merge-base <A, or origin/<default> for a branch> <head>`; a branch's head is the local branch if it exists, else the fetched SHA.
3. Paths: the default change (rule 4) restricted to them. A named file with no change is reviewed whole.
4. No argument, and the branch is ahead of `git merge-base origin/<default> HEAD` or the tree is dirty: that merge base to the working tree, plus untracked files.
5. Otherwise ask what to review. Never fall back to `HEAD~1` on your own.

This skill reviews code only. A request, spec or plan in the conversation or the change is context: pass it to the agents as intent, never review it as the target. When the user asks to review a text with no code, say so and stop. Audit the whole repository only when asked explicitly, every file then reviewed whole. Exclude lockfiles, snapshots, generated output (framework caches such as `.adonisjs/`, `.next/`, generated route trees, `*.gen.*`), vendored code and binaries, and name what you excluded.

Then build the **change map** once, so no agent rediscovers it:
- **Revisions**: base and head from §1; head may be "working tree". Files reviewed whole (rule 3, audits) are marked WHOLE: no base replay, nothing in them is pre-existing. On a working tree, record a fingerprint (`git diff <base> | shasum` plus untracked file hashes); if it differs before you report, rebuild the change map, rerun category selection, launch any newly selected category, and rerun review and verification for every category that read the changed files, or for all when unsure. Discard the superseded results, and recheck the fingerprint once the reruns finish. Every read and search, including callers, tests and config, uses the head: `git show <head>:<path>` and `git grep <pattern> <head>` when the head is not the working tree.
- **Diffs**: `git diff <base> [<head>] -- <paths>` is the source of truth for changed lines and locations. `git diff -w` is a scanning aid only: a whitespace-only change counts as unchanged once you confirm it preserves behaviour (indentation-sensitive code, YAML and string literals do not).
- **Files**: every reviewable file with its status (added, modified, deleted, renamed) and changed line counts. Untracked files count as added and are read whole. Convention files (`CLAUDE.md`, `AGENTS.md`). **Intent**: the spec or plan, plus docs and ADRs added or changed in the diff; when they disagree, the change's docs say what is intended.
- **Focus** and **floor**, only when the caller sets them. Focus: files the reviewers read first, the rest of their scope still reviewed. Floor (`min-severity: Medium`, say): it applies only to the reviewer's own rating, see §3.

## 2. Select the categories

Select a category when the changed behaviour falls in its reference's Scope; the triggers below are examples. Record each skipped category with its reason.

- **edge-case**, **refactor**: whenever there is logic.
- **security**: auth, permissions, external input, database queries, files, network, secrets, dependencies.
- **performance**: queries, loops over collections, list rendering, jobs, caching.
- **tests**: production code, tests or test-runner configuration changed. Its scope always includes the changed test files. Tests, fixtures and seeders belong to the tests scope only (and to security when they ship to production).
- **ui**, **ux**, **accessibility**: front-end files (components, styles, templates). Also ux when an API change alters error messages the user sees.

When the user asks in plain words for a narrower review ("review the security of this file"), honour it. **One reviewer per category**, never split, however large the change. A category's scope is the files that triggered it; the tests scope also gets the tests of those files.

## 3. Review and verify in a pipeline

Every reviewer and verifier, including relaunches and reviews invoked by another skill, runs on **GPT-6.2 Sol** (`gpt-6.2-sol`) when your harness can start an agent on it. Settle this with a tool call before the first launch, never from memory or from the tools you usually use, then keep the outcome for the whole review:

1. In T3 Code, call `orchestrator_capabilities` with `search: "gpt-6.2-sol"`, since its default list is short. Sol is available when it is listed under a provider that can run a child task and has no constraint. Elsewhere, look among your sub-agent and delegation tools for one that accepts a model and lists or accepts Sol; a tool that cannot select a model does not count.
2. Sol available: start every agent through that tool on Sol (`delegate_task` with that provider and model in T3 Code), never through a sub-agent tool that cannot select it.
3. Otherwise, when the check shows Sol missing or no tool can select a model, use your own sub-agents on the active model of the parent session.

Each agent keeps the model it was given. The first time its launch or its run reports Sol unavailable, relaunch that agent on the parent session's model, without using up its retry. Any other relaunch uses the agent's current model. Which model ran stays out of the report.

Launch every reviewer in one message, in the background. The moment a reviewer returns findings, launch **one verifier per finding** in the background in your very next message, before any other work, without waiting for the other reviewers. A finding with the same cause, trigger, guards and consequence as one already sent joins that verification when it uses the owning category's reference; otherwise verify it once under that reference. A reviewer with no finding needs no verifier, nor does a finding the reviewer rated below the caller's floor, unless another category raised the same problem at or above it (then verify it once under the owning reference): list it in the footer as below the floor, not verified, and leave it out of the verdict. A verified finding keeps its full entry whatever its corrected severity: a Medium a verifier lowers to Low stays a Low in its category section. Relaunch a failed agent once. A reviewer that fails twice makes its category **not covered**; a verifier that fails twice makes its finding UNVERIFIED. While agents run, draft the report sections of categories already verified.

Reviewer brief, filled in:

```
You review a code change in <repository> for the <CATEGORY> category only. Your files: <scope file list>. Finding ids: <CATEGORY>-<n>.
Read references/<category>.md in <absolute skill dir> first and follow it.
Change map: <revisions, how to read the head, diff commands, files>. Focus: <files, or "none">. Floor: <severity, or "none">. Conventions: <paths, or "none">. Intent: <spec, plan and changed docs, or "none">.
Read the diff of the focus files in your scope first, then the diff of your other files, then the code around it, one hop out to direct callers and importers. To decide a finding, follow its path as far as needed: upstream validation, guards, middleware, policies, types.
Report only what the change introduces or worsens, and only what you traced. Pre-existing problems in changed lines: 3 at most, marked PRE-EXISTING.
When the failure is proven but its impact rests on a fact outside the repository (deployment, data volume, external service), name that fact in Problem and cap the severity at Medium.
Read-only: edit, write, commit, install, build and run tests nothing.
The floor only decides which findings get verified: still report the ones below it, at their own severity. When unsure whether a finding reaches the floor, rate it at the floor. Return at most 10 findings, by severity, each in this exact format:
### <id> <title>
- Severity: Critical | High | Medium | Low
- Location: <file:line on the head side; for deleted code, base:file:line>
- Evidence: <the exact lines, quoted, that prove it, with their file:line>
- Problem: <what is wrong and the concrete scenario that triggers it>
- Fix: <one or two sentences, no patch>
- Pre-existing: yes | no
Then one line: "Cut: <n>". Drop any finding without a concrete scenario.
```

Verifier brief, filled in:

```
You verify one finding from a <CATEGORY> code review. Your job is to refute it.
Repository: <path>. Change map: <revisions, how to read the head, diff commands>. Conventions: <paths>. Intent: <spec, plan and changed docs, or "none">.
Read references/<category>.md in <absolute skill dir> for the severity scale and false positives.
Open the cited code and check that the evidence is quoted exactly. Grep the whole intent for the behaviour's key terms; a more specific or later clause overrides a general one. Search for what would make the finding false: upstream validation, guards, framework defaults, types, callers, tests, config, or behaviour the intent documents as deliberate (then REFUTED, proof starting "intended:"; this covers only the exact behaviour documented, not its side effects). Replay the same scenario at base and at head: it is new or worse at head (NEW), or it already failed at base (PRE-EXISTING). Skip the replay only in files marked WHOLE (they are NEW); for a file added in the diff, check whether the same behaviour existed at base, moved code included. Then check the severity against the reference's scale and caps, and that the fix keeps documented invariants; correct either if needed. If they rule out the fix, give an in-scope one (a test guarding the invariant, say); if none exists, REFUTED "intended:" citing the invariant.
If the failure is proven and only its impact rests on a fact outside the repository, confirm it at Medium at most. If you cannot establish whether the failure happens at all, return UNVERIFIED.
Read-only. Return exactly one line:
<id> CONFIRMED NEW|PRE-EXISTING [severity: <corrected>] [location: <corrected>] [problem: <corrected>] [fix: <corrected>] | REFUTED | UNVERIFIED <the missing fact> — <proof with file:line>
Finding:
<the finding, verbatim and whole: every location and case it names>
```

## 4. Merge

1. **Deduplicate** findings with the same cause, trigger, guards and consequence, across all verdicts; drop a below-floor copy of a verified finding: keep each problem once, in the category whose Scope owns the cause, and add "also raised by <category>". Keep the severity verified under the owner's reference. When copies got conflicting verdicts or evidence, open the code and settle it yourself; if you cannot, it is UNVERIFIED.
2. Keep CONFIRMED findings with the verifier's corrections, using its corrected wording verbatim; its NEW or PRE-EXISTING tag decides the section, whatever the reviewer marked. Drop REFUTED ones and count them. Move UNVERIFIED ones to the footer with the missing fact. Open the code yourself for every Critical and High and check each claim it publishes, coverage and scope included, against the evidence before keeping it.
3. **Cap**, cutting the least severe first: at most 10 findings per category, plus 3 pre-existing ones. Add the agents' cut counts to yours.

## 5. Report

Write it in the conversation, in this order:

1. **Header**: the target (base and head), the categories run, and each skipped or not covered category with its reason.
2. **Verdict**: **Block** if any Critical remains, **Ship with fixes** if any High, or any UNVERIFIED finding claimed High or Critical, remains or a category is not covered, **Ship** otherwise. Pre-existing findings do not count. Then the counts per severity.
3. **One section per category**, the one holding the most severe finding first. Each finding, Low included, shows severity, location (repo-relative `path:line`), problem and the verifier's fix, never dropped (evidence and ids stay internal), by severity, then a "Pre-existing" subsection when there are any.
4. **Footer**: spec deviations ("intended:" refutations that contradict the spec or plan), the UNVERIFIED findings with the fact each one needs, the problems that skipped verification because every copy was rated below the floor (each with its title and the reviewer's `path:line`; before you report, account for every below-floor finding the reviewers returned: it is listed here, or it is a copy of a verified finding), and the number refuted at verification and cut by the cap.

## Rules

- Change no file in the repository and write no report file unless the user asks. Only CONFIRMED findings appear in the category sections.
- State what you skipped, excluded or cut. An unstated cutoff reads as completeness.
