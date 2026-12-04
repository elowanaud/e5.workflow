# Title and description

Write as one person talking to another: plain words, no jargon, no filler. Read the full diff against the base and enough surrounding code to understand behavior and ownership. Read the ticket or task notes when you have them.

## Title

Titles usually become commit messages. Follow the conventions of recently merged PRs and the Git history (prefixes, case, language). Say why the change matters:

> ❌ perf(server): negotiate permessage-deflate on the websocket
>
> ✅ perf(server): cut websocket frame size by 70%+ with gzipping

## Body

Everything this skill owns sits between the markers. Text outside them belongs to humans: never touch it.

````markdown
<!-- to-pr:start -->
[{link}]({link}) | [{link 2}]({link 2})

## Why the change

{One sentence: the problem, in the user's words, and what becomes possible once it ships.}

<!-- before-and-after:start -->
<!-- before-and-after:end -->

## Special things to note

- {1-3 bullets: reviewer warnings, migrations, compatibility constraints, deliberate omissions, surprising decisions. Write "None." when there are none.}

## Change outline

{Smallest set of views that explains the implementation, see below.}
<!-- to-pr:end -->
````

- **Links line**: ticket, plan, related PRs or docs. Omit the line when there are none.
- **Why**: open with the problem, not an inventory of what was edited.

  > ❌ Removed implicit workspace carry-over from every "new thread" entry point (cmd+n, sidebar buttons, command palette). Deleted buildContextualThreadOptions and the seed-context machinery.
  >
  > ✅ My "new worktree" default was ignored when starting new threads on existing worktrees. Now your preferences always apply.

- **Visuals markers**: always keep the pair, even empty: it renders as nothing, and `visuals.md` fills it in place. When regenerating the block, carry the existing visuals over unless the UI changed.
- No signature or attribution at the end.

## Change outline: show-me views

Pick only the views that help a reviewer, and order them so the story is easiest to follow: sometimes the data shape first, sometimes the files. Put a short sentence before each block. Use `diff` for a focused change to an existing shape. Show the complete target shape when most of it is new or when diff notation would hide ownership or order. Omit what did not change.

- **Data and contracts**: changed SQL tables, key columns and relations, endpoint request/response shapes.
- **Key types**: new or changed data structures central to the change.
- **Logic** as pseudocode:

  ```diff
   on(save)
  -  write content
  +  if content is unchanged
  +    return cached result
  +  write new content
  ```

- **Files** as a shallow tree of responsibilities:

  ```diff
   src/
   ├── sessions/        # owns session state
  -└── transport.ts
  +└── transport/
  +    ├── client.ts    # sends API requests
  +    └── stream.ts    # streams results
  ```

- **Components**, with the hooks, state and package boundaries that matter:

  ```diff
   <SessionPage>
     useSessionEvents()
     <SessionToolbar>
  +    <RunSkillButton /> (packages/ui)
  ```

- **Control or data flow** as a call tree, or Mermaid for interactions between several actors:

  ```diff
   submitForm
     createSession
  +    expandSkillMention
       launchAgent
  ```

Keep only the calls, files, props, states and boundaries a reviewer needs. Do not add a section beyond the template.
