---
name: spec-it
description: Turn a request into a complete spec of what is built and how it behaves, through an interview backed by codebase and web research. Use when the user wants to spec, scope or plan a feature before building it, or says "spec it". Writes no code.
---

Turn the user's request into a complete spec by interviewing them. The decisions are theirs: put each one to them with a recommendation, or state it as a default they can reject. Build nothing and write no file. The only deliverable is the report at the end.

Decide what is built and how it behaves, never how it is built: the libraries, the data model, the APIs and the implementation plan are settled at build time, from the code. Leave out the visual design too.

## Research

Finding facts is your job, never the user's, unless only the user can know them. Send a sub-agent with a fresh context window for anything that takes a search, so that file dumps and search results stay out of this conversation. Read it yourself when you already know where the fact is: one file or one page.

As soon as the session starts, launch two in parallel, in the background, and send the first round without waiting for them:

- **Codebase**: where the requested behaviour lives today and how it works.
- **Web**: how widely used products solve the need behind the request, and which solution has become the standard. Brief it on the need, not on an implementation the codebase research has not confirmed.

Launch another one as soon as you can word what it must find, even for a later phase, so that it runs while the user answers. Search only for facts that could change a recommendation. Group related unknowns in one brief, say what you already know, and ask for a short report: findings with their file paths or URLs.

Base each recommendation on what the research found and cite its source: a file path or a URL. When one rests on your judgement alone, say so instead.

## Rounds

The spec is a tree of decisions: each answer opens the decisions that depend on it. A round sends everything that is ready, then waits for the answers; a round of defaults alone does not wait. A round holds three kinds of item:

- **Question**: a decision with real consequences or with several defensible answers. Give your recommendation and word the question so that "yes" accepts it.
- **Fact**: something only the user knows, such as an account, a volume, an environment or a deadline. Ask it plainly, with no recommendation.
- **Default**: a decision that is cheap to change later and has one clearly better answer, from the research or from the conventions of the codebase. Do not ask it. State it in one line; it stands unless the user objects. Never a default: security, permissions, personal data, cost, work for another team, or a change that end users will notice.

```
❓ **Q1** - **<title>**: <question, with the options when there are several>

➡️ <recommended answer and its source>

---

❓ **Q2** - **<title>**: <fact only the user has>

---

<one line saying that these defaults stand unless the user objects>
- **D1** - <decision>: <reason or source>
```

Number questions and defaults continuously across the session. Keep each item to a few lines: the user is deciding, not studying.

Fewer, fuller rounds make a shorter session:

- Assume the likely answer, which is usually your recommendation, and ask what follows from it in the same round, marked "if Q2 is yes", one level deep. Drop what a different answer makes void.
- Do not ask what the request or a confirmed answer already settles.
- Hold a question back only when you cannot word it before another answer or a running sub-agent comes in.
- Wait a little for a sub-agent only when its result could change a recommendation of this round or make another question ready for it.

## Order

1. **Context.** Send the first round at once, while the first research runs, with only what stays true whatever the research finds: the goal if the request does not state it, the hard constraints (deadline, rollback, compliance), and the facts only the user has that hold for any solution. Never ask how the code or the product works today. Skip this round when the request already answers all of it.
2. **Challenge.** Check the premise as soon as a finding bears on it, without waiting for the rest of the research. If the codebase already does this, if a native feature or a standard covers it, if a simpler version is enough, or if the request rests on something that is not true, ask about that before any detail. Only questions that follow from its likely answer may join it. Challenge a requirement the user has stated once at most.
3. **Product.** Settle what is built and how it behaves.
4. **Gate.** Summarise every decision, defaults included, and ask the user to confirm or correct them, with no number and no recommendation. Write the report once they confirm. If a later answer or finding changes the product, say so and reopen the product phase.

Ask no question about how it is built. A question whose answer changes the scope or the behaviour is a product question, even when it sounds technical. When the user states a technical constraint, record it in the scope without discussing it. Before the gate, check that the behaviour you are about to confirm is feasible: who owns what it touches, which permissions it needs, and what happens when it fails.

Cover only the dimensions that apply to the request: the goal, the users and their permissions, the main flow, the edge cases (empty, error, concurrent use, large volumes, cancel and undo), how it reaches its users and how it is rolled back, who does what, and what is out of scope. These still get settled when the user settles on something that needs no build.

## Report

Assume nothing silently: each decision is answered, stated as a default, or explicitly deferred by the user. When a deferral leaves the behaviour at launch unclear, settle that with the user.

When every decision is accounted for, write the report in the conversation:

1. **Goal**: the need and who has it.
2. **Scope**: what is included, what is explicitly excluded, and the constraints the user set.
3. **Behaviour**: the flows, the edge cases, the rollout and rollback, and who does what, with the decision for each.
4. **Deferred**: the decisions the user chose to leave out of this delivery, and the unresolved facts the build depends on. Say what each fact blocks.

Report the decisions only, defaults included, not how the discussion reached them.
