# e5.workflow

Agent skills that take a request from a fuzzy idea to a reviewed pull request: specify it, design it, ship it.

## Installation

Install every skill with the [`skills`](https://github.com/vercel-labs/skills) CLI. It works with Claude Code, Codex, Cursor and other agents:

```bash
npx skills add elowanaud/e5.workflow
```

The CLI asks which skills to install, for which agents, and whether to install them for the current project or globally. Useful variants:

```bash
# List the skills in this repository without installing anything
npx skills add elowanaud/e5.workflow --list

# Install a single skill, globally
npx skills add elowanaud/e5.workflow --skill spec-it -g

# Update installed skills to their latest version
npx skills update

# Remove installed skills
npx skills remove
```

Run `npx skills --help` for every option.

## Workflow

The skills chain together, but each one also works on its own.

1. **`spec-it`** turns your request into a spec through a short interview: what is built, how it behaves, what is out of scope.
2. **`design-it`** designs the interface with you when the feature has one, one round of three variants at a time, until you approve.
3. **`ship-it`** implements the spec, tests it, runs `review-it` until the change is clean, then opens the pull request with `to-pr`.

`ship-it` never merges: the last call is yours.

## Skills

- **[spec-it](skills/spec-it/SKILL.md)**: turns a request into a complete spec of what is built and how it behaves, through an interview backed by codebase and web research. Writes no code and no file.
- **[design-it](skills/design-it/SKILL.md)**: designs a feature, page, flow or component with you, one round at a time. Each round is a standalone HTML page with three variants. In an existing codebase, it reuses its tokens and components.
- **[review-it](skills/review-it/SKILL.md)**: reviews a code change through parallel sub-agents, one per category (edge cases, security, UX, UI, accessibility, refactor, performance, tests), and returns one report. By default it verifies every distinct finding. If the caller sets a severity floor, it lists problems rated below that floor by every reviewer as unverified. Changes no file.
- **[ship-it](skills/ship-it/SKILL.md)**: implements a request end to end: implement, test, up to three `review-it` passes, then `to-pr`. Runs only when you say "ship it" or invoke `/ship-it`.
- **[to-pr](skills/to-pr/SKILL.md)**: creates or updates the GitHub pull request for the current branch, writes its description, attaches visuals when the UI changes, then babysits it until it is ready to merge. Never merges.

## Requirements

`to-pr`, and `ship-it` through it, needs:

- the [GitHub CLI](https://cli.github.com/) (`gh`), authenticated with `gh auth login`;
- `python3`, to watch the pull request while babysitting it;
- [Node.js](https://nodejs.org/), to attach visuals to the pull request description.

A Greptile or Macroscope review bot is optional. When the repository has one, `to-pr` waits for its review before calling the pull request ready; otherwise it waits for green checks.

The other skills use sub-agents, web search and a browser when your agent offers them, and carry on without them otherwise.

## Contributing

Issues and pull requests are welcome.

Each skill lives in `skills/<name>/`. Keep its `SKILL.md` to 100 lines or fewer and move the detail into `references/`, which the skill reads only when it needs it.

## License

[MIT](LICENSE)
