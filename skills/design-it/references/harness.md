# The round page

Each round is one self-contained HTML file showing variants A, B and C side by side. Start from `assets/round-template.html`: copy it to `<system temp dir>/design-it/<slug>/round-<N>.html` and fill it in. N counts across levels: the first round of level 2 follows the last round of level 1. Never edit the template itself.

## The frame around the variants

- The harness (top bar, labels, toggles) stays **outside the design system**: a dark neutral surface and the system font stack. If it looked native to the product, it would become part of what the user is judging. Leave its styles as they are.
- The top bar shows the feature, the round, the level and the primary axis.
- **Width toggle**: Desktop and Mobile. Use the project's breakpoints when it has them, otherwise 1280px and 375px. Each width also has a viewport height (`data-height`: 800px and 812px by default). Each variant renders in its own iframe of exactly that size, like a real window: its media queries, `vh` units and fixed bars behave as on a real screen, and the user scrolls inside the frame to see the rest. Never scale a variant down: spacing is usually what the user is choosing between. When the three do not fit, the row scrolls sideways, and the A, B and C buttons in the bar jump to each variant and show which one is in view.
- **Theme toggle**: only when the project has a dark theme, and always in free mode. Set `DARK_SWITCH` to the way the project switches: `class:<name>`, `attr:<name>`, or `media` for `prefers-color-scheme`. In free mode, use `attr:data-theme` and write the dark tokens under `[data-theme="dark"]`. When the project has no dark theme, delete the theme fieldset and set `DARK_SWITCH` to `off`.
- Each variant has a label, `A · <name>`, and a note. Its first two or three lines say how it differs, the product it draws from and the role drawn (from level 2). Then a short list names every **new** component and every adapted or rounded value, so the user sees each one before approving. Changes common to all three go once, in variant A's note, under "Common to all three". Reused components go to the hand-off, not the note.
- Write the bar, the labels, the notes and the template's `STATE_MESSAGES` in the user's language, replacing the template's English words.

## Inside each variant

- A variant is a full document inside its `<script type="text/html">`, with its own `<style>`. The iframe keeps its CSS from leaking into the other variants, and the block keeps the attributes of `<html>` and `<body>`. Set `lang` on `<html>` to the product's language. Inside the block, write every closing script tag as `<\/script>`, or it ends the block early. Fill each block by its id: a plain find-and-replace of `</body>` or `</style>` lands in the first variant.
- From level 2, copy the token values from the ground sheet into CSS custom properties with the project's own names, then style only through them. No raw value that is not on the sheet. In free mode, until the user picks a direction, each variant uses its own direction's token set instead.
- Load the project's fonts and images the same way the project does: its local files by absolute path, or the same remote URL. Load nothing else from the network: no CDN, no framework script, no remote images. Use inline SVG for icons, reproducing the project's icon set when it has one.
- Draw the piece inside its real surroundings (sidebar, header, neighbouring content), static, so its width and context are true.
- **Flow**: inside each variant, stack the flow's screens in order, each with a small step label, so the whole flow reads top to bottom. Later rounds keep every screen approved at the earlier level.
- The controls that make the variants differ are wired; others may stay static. At level 3, the primary action is clickable from start to finish (confirmation, then success), and so is the failure or recovery that makes the variants differ. Draw failures the product can really return (its error paths and server-side preconditions, read in ground), not ones its own rules already prevent.
- **Level 1**: greyscale only, from neutral greys of your choice: the ground sheet applies from level 2. Use blocks at real proportions holding real labels and the real number of items, in the system font, with no component styling, colour, shadow or final type. Structure is the only question.
- Interactions that matter at the level (an open menu, a hover, a state switch) work with plain CSS or a few lines of inline JS inside the variant. The harness blocks links and form submits so the frame never navigates away: `#id` links still jump and trigger `:target` inside the variant, and `method="dialog"` forms still close their dialog. At level 3, states follow "States" below.

## States

At level 3, default to a state switcher, one state at a time; draw states side by side only when comparing them is the point. The switcher must not shrink the variant's viewport: put it in the variant's label, after the note, as `<div class="di-group di-jump" data-states>` holding one `<button type="button" data-state="<name>">` per state. Only a switcher there is wired: never build one inside the frame or in the top bar.

A variant's state is the `data-state` attribute on its `<html>`. On a click, the harness cancels the variant's pending timers and animation frames, even those started at load, so a simulated action still running cannot overwrite the choice. It then sets `data-state`, calls `window.setState(name)` when the variant defines one, and checks that the rendering changed. When the frame cannot be reached, `setState` throws, the variant switches away at once, or nothing visible changed, a red alert appears above the frame and the console logs an error. The marked button follows `data-state`, whoever sets it, and the state survives width and theme toggles.

Build every state this way:

- Mark each state's markup with `data-view="<state> [<state>…]"`: the harness shows only the elements whose `data-view` names the current state. For smaller differences, use CSS keyed on the attribute, such as `:root[data-state="loading"] .save { opacity: .6; }`. Neither needs a script, so neither can fail silently.
- A demonstrated flow moves between states by setting the same attribute (`document.documentElement.dataset.state = "saving"`), never by editing text or classes directly, so the switcher and the flow never disagree. A flow state needs no button. Put progress and result messages inside a `role="status"` region that every state keeps, so screen readers announce them. When a flow hides the focused control, the harness moves focus to the visible element marked `data-focus`, else to the new view: mark the element that should take it.
- Keep `setState(name)` for what markup cannot do, such as focusing a field. Define it as `window.setState = (name) => { … }`: a `const`, a `let`, a module or a closure is invisible to the harness. Make it reset whatever a flow changed, since the harness cancels timers but undoes nothing. When it throws, the harness calls it again with the previous state, so the same reset undoes the failed call.
- Every state looks different from every other one. Two states that render the same are one state, or a broken one.

The switcher, in the variant's label on the round page:

```html
<div class="di-group di-jump" data-states>
  <button type="button" data-state="filled">Filled</button>
  <button type="button" data-state="empty">Empty</button>
  <button type="button" data-state="error">Error</button>
</div>
```

The variant's body, inside its `<script type="text/html">` block:

```html
<body>
  <section data-view="filled saving saved">
    <p>3 invoices</p>
    <button id="save" data-focus>Save</button>
    <div role="status">
      <p data-view="saving">Saving…</p>
      <p data-view="saved">Saved</p>
    </div>
  </section>
  <section data-view="empty"><p>No invoices yet.</p></section>
  <section data-view="error"><p>We could not load your invoices. <button>Retry</button></p></section>
  <script>
    document.getElementById("save").addEventListener("click", () => {
      const root = document.documentElement;
      root.dataset.state = "saving";
      setTimeout(() => { root.dataset.state = "saved"; }, 1200);
    });
  <\/script>
</body>
```

### Testing the states

Before showing a level-3 round, test every state of A, B and C in a browser, in this order:

1. Once the page has loaded, run `await diCheckStates()` in it: in T3 Code with `preview_evaluate`, elsewhere in the browser console or your harness's equivalent. It clicks each state button of each variant as the user would, then returns `ok` and the problems per variant: a frame it cannot reach, an empty switcher, a `setState` that throws or takes over 3 seconds, a switch that changed nothing, two states that render the same, untracked timers. It marks a variant without switcher `noSwitcher`: that is right only when the variant draws its states side by side on purpose. Then check each drawn state by eye, and steps 2 and 3 apply to its demonstrated actions only.
2. Click each state button yourself and look at the frame each time (in T3 Code, `preview_act` then a screenshot): it shows the state the button names, and nothing of the previous one remains. The self-test proves that a switch happens, not that it shows the right state.
3. Start the primary action, switch state while it is pending, and wait longer than the action takes: the chosen state stays.
4. Toggle the width, and the theme when the page has one: the state stays and the marked button still matches.

When a step fails, fix the variant and run all four again, without waiting for the user to ask. After two failed fix attempts, show the round anyway and open the message with a warning that names each broken state, per variant. Without a browser none of these steps can run: open the message with a warning that the state switching was not tested.

## Checks before showing

Open the file and confirm:

- Every interaction the variant presents as working does work: a truncated value reaches its full text, a menu opens. A control outside the round's scope is drawn static, and the note says so.
- After each demonstrated action and in each drawn state, the result holds: the sample data agrees across the page, dependent counts and alerts update, every link still has a target, focus lands on a sensible element, and every text, placeholder included, passes contrast.
- At level 3, every step of "Testing the states" passes and no red alert shows above a frame, unless the round goes out under that section's two-attempt limit or without a browser, with the warning it requires. Then only the broken states the warning names may show an alert and log errors.
- All three iframes render and none is empty.
- The width toggle, and the theme toggle when the page has one, change every variant.
- The console is clean, apart from the errors of broken states a warning names.
- The items of `floor.md` that apply at this level hold.
- Contrast holds for text at every level, and from level 2 for control boundaries and focus indicators too, in every state the variant draws (checked, unchecked, selected, error), measured on the rendered pair.
- From level 2, every value each variant renders is on the ground sheet (in free mode, before a direction is chosen: on its own direction's set), any departure from a source call site is listed in the note, and each component kept as reused still matches its source call site.
- The signals the brief asks for are visible at every width without scrolling sideways.

When you cannot open a browser, still run every check you can make by reading the source, report the rendering checks as unverified, and give the path.

Then scan for these slips, with or without a browser; the checks above miss them most often:

| You notice | Fix |
| --- | --- |
| From level 2, a hex, font or spacing value that is not on the ground sheet (or, before a free-mode direction is chosen, on the variant's own set) | Use the nearest token and list it as rounded |
| An existing component restyled "a bit better" | Reproduce it exactly as the project renders it |
| Variants that differ only in accent colour or wording | Move one to a different position on the primary axis |
| Lorem ipsum, three rows, "John Doe" | Real copy and the item count the page will really carry |
| Level 1 drawn with colours and final type | Greyscale blocks only: structure is the question |
| A file written inside the project | Move it to the temporary folder |
| A component noted as reused that differs from its source call site | Note it once, as adapted, with what changed |
