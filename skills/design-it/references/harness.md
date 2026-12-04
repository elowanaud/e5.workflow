# The round page

Each round is one self-contained HTML file showing variants A, B and C side by side. Start from `assets/round-template.html`: copy it to `<system temp dir>/design-it/<slug>/round-<N>.html` and fill it in. N counts across levels: the first round of level 2 follows the last round of level 1. Never edit the template itself.

## The frame around the variants

- The harness (top bar, labels, toggles) stays **outside the design system**: a dark neutral surface and the system font stack. If it looked native to the product, it would become part of what the user is judging. Leave its styles as they are.
- The top bar shows the feature, the round, the level and the primary axis.
- **Width toggle**: Desktop and Mobile. Use the project's breakpoints when it has them, otherwise 1280px and 375px. Each width also has a viewport height (`data-height`: 800px and 812px by default). Each variant renders in its own iframe of exactly that size, like a real window: its media queries, `vh` units and fixed bars behave as on a real screen, and the user scrolls inside the frame to see the rest. Never scale a variant down: spacing is usually what the user is choosing between. When the three do not fit, the row scrolls sideways, and the A, B and C buttons in the bar jump to each variant and show which one is in view.
- **Theme toggle**: only when the project has a dark theme, and always in free mode. Set `DARK_SWITCH` to the way the project switches: `class:<name>`, `attr:<name>`, or `media` for `prefers-color-scheme`. In free mode, use `attr:data-theme` and write the dark tokens under `[data-theme="dark"]`. When the project has no dark theme, delete the theme fieldset and set `DARK_SWITCH` to `off`.
- Each variant has a label, `A · <name>`, and a note. Its first two or three lines say how it differs, the product it draws from and the role drawn (from level 2). Then a short list names every **new** component and every adapted or rounded value, so the user sees each one before approving. Changes common to all three go once, in variant A's note, under "Common to all three". Reused components go to the hand-off, not the note.
- Write the bar, the labels and the notes in the user's language, replacing the template's English words.

## Inside each variant

- A variant is a full document inside its `<script type="text/html">`, with its own `<style>`. The iframe keeps its CSS from leaking into the other variants, and the block keeps the attributes of `<html>` and `<body>`. Set `lang` on `<html>` to the product's language. Inside the block, write every closing script tag as `<\/script>`, or it ends the block early. Fill each block by its id: a plain find-and-replace of `</body>` or `</style>` lands in the first variant.
- Copy the token values from the ground sheet into CSS custom properties with the project's own names, then style only through them. No raw value that is not on the sheet.
- Load the project's fonts and images the same way the project does: its local files by absolute path, or the same remote URL. Load nothing else from the network: no CDN, no framework script, no remote images. Use inline SVG for icons, reproducing the project's icon set when it has one.
- Draw the piece inside its real surroundings (sidebar, header, neighbouring content), static, so its width and context are true.
- **Flow**: inside each variant, stack the flow's screens in order, each with a small step label, so the whole flow reads top to bottom. Later rounds keep every screen approved at the earlier level.
- The controls that make the variants differ are wired; others may stay static. At level 3, the primary action is clickable from start to finish (confirmation, then success), and so is the failure or recovery that makes the variants differ. Draw failures the product can really return (its error paths and server-side preconditions, read in ground), not ones its own rules already prevent.
- **Level 1**: greyscale only, from neutral greys of your choice: the ground sheet applies from level 2. Use blocks at real proportions holding real labels and the real number of items, in the system font, with no component styling, colour, shadow or final type. Structure is the only question.
- Interactions that matter at the level (an open menu, a hover, a state switch) work with plain CSS or a few lines of inline JS inside the variant. The harness blocks links and form submits so the frame never navigates away: `#id` links still jump and trigger `:target` inside the variant, and `method="dialog"` forms still close their dialog. At level 3, default to a state switcher, one state at a time; draw states side by side only when comparing them is the point. A state switcher must not shrink the variant's viewport: put it in the label above the frame as `<div class="di-group di-jump" data-states>` holding one `<button data-state="<name>">` per state. The harness marks the active button and calls the variant's `window.setState(name)`, which the variant defines.

## Building the variants in parallel

From level 2, the three variants share nothing but their inputs, so build them at once whenever your harness has sub-agents; level 1 wireframes are small enough to build yourself. Wait for the research, then write down, yourself, the set from `rounds.md` (letter, name, position on the axis, researched product with its link, and from level 2 the role drawn, for each), the round's base (the approved or picked design) and the common changes. Then launch three sub-agents in one message, one per variant. A sub-agent does not read this skill, so each brief stands alone:

- the brief from step 1 of `SKILL.md`, the level, the primary axis, its own position, product and role and the two other positions, so it stays clear of them, the research summary, and the changes common to all three, which it applies but leaves out of its note (they go once in A's note);
- the absolute run folder; the absolute paths of the ground sheet, `floor.md`, `rounds.md` and the guideline files of the level; this file, to read only its sections "Inside each variant" and "Checks before showing" (the rest is yours); and the round's base, or "none" on the first round of a level. In free mode's first visual round there is no ground sheet yet: give its direction instead, to build as a small token set as `ground.md` "Free mode" says;
- that it writes one full document to `variant-<letter>.html` in the run folder, as "Inside each variant" says, with every closing script tag already written `<\/script>`, plus `note-<letter>.md` holding its note in the user's language, and nothing else, never inside the project;
- that it builds only its own variant and launches no sub-agent;
- that it reports the new components, adapted components and rounded values it used, and at level 3 the state names its `window.setState` accepts.

Then copy the template, place each document in its block by id (check that no plain `</script>` remains inside it), fill the labels, notes and state buttons, and run the checks below once on the assembled page. Fix any variant that drifts toward another's position or off the ground sheet. Without sub-agents, build the three yourself, one after the other.

## Checks before showing

Open the file and confirm:

- Every interaction the variant presents as working does work: a truncated value reaches its full text, a menu opens. A control outside the round's scope is drawn static, and the note says so.
- After each demonstrated action and in each drawn state, the result holds: the sample data agrees across the page, dependent counts and alerts update, every link still has a target, focus lands on a sensible element, and every text, placeholder included, passes contrast. Switching state, even during a pending action, shows the state the switcher marks.
- All three iframes render and none is empty.
- The width toggle, and the theme toggle when the page has one, change every variant.
- The console is clean.
- The items of `floor.md` that apply at this level hold.
- Contrast holds for text, control boundaries and focus indicators, in every state the variant draws (checked, unchecked, selected, error), measured on the rendered pair.
- From level 2, every value each variant renders is on the ground sheet, any departure from a source call site is listed in the note, and each component kept as reused still matches its source call site.
- The signals the brief asks for are visible at every width without scrolling sideways.

When you cannot open a browser, still run every check you can make by reading the source, report the rendering checks as unverified, and give the path.

Then scan for these slips, with or without a browser; the checks above miss them most often:

| You notice | Fix |
| --- | --- |
| A hex, font or spacing value that is not on the ground sheet | Use the nearest token and list it as rounded |
| An existing component restyled "a bit better" | Reproduce it exactly as the project renders it |
| Variants that differ only in accent colour or wording | Move one to a different position on the primary axis |
| Lorem ipsum, three rows, "John Doe" | Real copy and the item count the page will really carry |
| Level 1 drawn with colours and final type | Greyscale blocks only: structure is the question |
| A file written inside the project | Move it to the temporary folder |
| A component noted as reused that differs from its source call site | Note it once, as adapted, with what changed |
