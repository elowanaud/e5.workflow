---
name: design-it
description: Design a feature, page, flow or component with the user, one round at a time. Each round is a standalone HTML page with three variants. The user picks one, mixes them or comments, and the rounds go on until they approve. Starts by researching how other products solve the same need. In an existing codebase, reuses its tokens and components and never invents a new style.
---

Design one feature with the user, one round at a time. Each round is one standalone HTML page holding three variants, and the user steers until they approve. Never write into the project and never edit the app's code: every file goes into a temporary folder outside the codebase. Talk to the user in their language.

This skill works in any agent. Use whatever your harness offers for sub-agents, web search and a browser. When one of them is missing, say so and carry on without it.

## 1. Frame the request

Restate the brief in one sentence: what is being designed, where it renders, what it must do and who uses it. When the request can be read in several ways, state the reading you took and let the first round show it. Do not open with questions. Use the product's own terms; when they differ from the user's words, say so once.

Then pick the scope:

- **Page or flow**: start at level 1.
- **Single component**, or a redesign of one: start at level 2.

Pick a short slug for the feature. Every file of the run goes under `<system temp dir>/design-it/<slug>/`, for example `$TMPDIR/design-it/billing-settings/`. When that folder already exists, add a suffix (`billing-settings-2`), so two runs never share one.

## 2. Research, in parallel

Start both tasks at once, as background sub-agents when your harness has them, and work on the brief while they run. A result is ready when its task reports it, not when its file appears. When one has not come back by the time round 1 needs it, check on it, and run it yourself if it is lost:

- **Ground**: what the design must stand on. Read `references/ground.md`. In an existing codebase this produces the ground sheet: every token, font and component the variants may use. Level 1 needs only the breakpoints, so it can start before the sheet is done.
- **Web**: how 3 to 5 widely used products solve the same need. Read `references/research.md`.

Before round 1, give the user the research summary: the products with their links, and what has become the standard. Do not ask for inspirations. When the user offers some, use them. In an existing codebase, an inspiration shapes structure only, never colours, fonts or tokens.

## 3. Levels

| Level | What is decided | How it looks |
| --- | --- | --- |
| 1. Structure | Layout, regions, hierarchy, navigation, order of the flow's screens | Greyscale wireframe: labelled blocks at real proportions |
| 2. Sections | The content of each region and the components used | Real components, real tokens, real content |
| 3. Details | States (empty, loading, error, long content), copy, micro-interactions | Final fidelity |

Each level loops through rounds until the user approves it. Move to the next level only when the user explicitly approves the current one, and always start it from the approved design.

## 4. Build a round

Read `references/rounds.md` for how variants differ and how feedback becomes the next round. Read `references/harness.md` for the page itself. Read the guideline files that the level touches:

| Level | Read in `references/guidelines/` |
| --- | --- |
| 1 | `layout.md`, `craft.md` |
| 2 | Level 1 files, plus `typography.md`, `colors.md`, `surfaces.md`, `writing.md` |
| 3 | Level 2 files, plus `motion.md`, `accessibility.md` |

Build three variants, labelled A, B and C. They are three different answers on one primary axis, not three tints of one answer. Each one comes with a short note saying how it differs from the others and which researched product it draws from.

From level 2, every variant uses only what the ground sheet holds (in free mode, the sheet exists once a direction is chosen). It reproduces the existing components and marks any new component as new. Before you show it, it must pass the items of `references/floor.md` that apply at this level. Use real, product-shaped content.

Write the round to `round-<N>.html`. Fix it freely until it is shown; once shown, never overwrite it.

## 5. Show it and check

Open the file in the browser or preview tool your harness offers. Check that all three variants render, that every toggle works and that the console is clean. Without a browser, give the file path and say that the rendering is unverified.

Then hand over the decision. Give the file path, then a table of each variant with its difference, when it is the right choice and what it costs. Never mark a favourite. Say what the user can do next: pick one, mix parts of several, comment on a precise zone, approve the level, or stop.

## 6. Loop on the feedback

- **Pick, mix or comment**: build the next round around it, following `references/rounds.md`, with three new variants.
- **Approve the level**: go to the next level and start from the approved design. When the approval does not name a variant, ask which one in one line before going on.
- **Approve the last level**: go to step 7, asking first which variant when the approval does not name one.
- **Stop**: keep the last round as it is, mark it not approved, and go to step 7.

There is no limit on the number of rounds.

## 7. Hand off

End with the following, also saved as `handoff.md` in the run folder:

- The path of the approved file, or of the last round if the user stopped. Say which one it is, and the round and variant approved at each level.
- **Components reused**: their names and source paths in the project, identical to their source.
- **Components adapted**: systemic adaptations first, once; then each one with what changed and why, each already named in a variant note before approval (mark any that was not). Any adaptation, however small, goes here, never under reused.
- **New components**: each one, why it was needed, and which existing component sets its style.
- **Values rounded**: each wanted value and the token it was rounded to.
- **States covered**, and the states left undrawn.
- **References kept**: the researched products the design draws from.
- **Open questions**: data the design needs that the product lacks, and assumptions to confirm.

Then offer to implement it. Never start the implementation yourself.

## Before you show a round

| You notice | Fix |
| --- | --- |
| A hex, font or spacing value that is not on the ground sheet | Use the nearest token and list it as rounded |
| An existing component restyled "a bit better" | Reproduce it exactly as the project renders it |
| Variants that differ only in accent colour or wording | Move one to a different position on the primary axis |
| Lorem ipsum, three rows, "John Doe" | Real copy and the item count the page will really carry |
| Level 1 drawn with colours and final type | Greyscale blocks only: structure is the question |
| A file written inside the project | Move it to the temporary folder |
| A component noted as reused that differs from its source call site | Note it once, as adapted, with what changed |
