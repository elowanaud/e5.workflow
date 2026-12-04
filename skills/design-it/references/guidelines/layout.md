# Layout

Rules for grouping, alignment, spacing, ordering and responsive structure, so a design holds up when resized, translated or mirrored.

## In an existing codebase

The project's spacing scale, density system, breakpoints and tokens win. These rules decide only how existing values are used; never introduce a new spacing value. The numbers below apply only where the project has none.

## Group with space, not lines

- Use negative space first, background shapes (card, filled container) second, separator lines last.
- Background shape: only where a group must read as one unit, such as a selectable row or draggable card.
- Separator lines: only for dense data where space costs too much (tables, long settings lists). Keep them low-contrast hairlines. Never pair a line with a large gap that already did the job.
- Gap between groups is at least 2x the gap within one: `8px` inside a group means `16px` or more between groups (e.g. field group `gap: 8px`, form `gap: 24px`).
- Never use uniform spacing plus lines to compensate.

## Keep controls distinct from content

- Give every interactive element a background shape, border, underline or a consistent placement zone such as a toolbar.
- A control styled like the static text beside it does not read as a control.
- Inverse: a non-clickable badge shaped exactly like adjacent buttons collects dead clicks.

## Align to shared edges

- Pick a small set of alignment edges and put everything on them. Avoid stray edges (an icon 2px off the text edge, a card padded unlike its neighbor).
- One spacing step per nesting level; `16px` is a useful default. Deeper nesting repeats the same step, never a new one.
- Table numbers `text-align: end`, text `text-align: start`.

## Logical properties for anything that mirrors

- Write direction-dependent layout as leading/trailing: `margin-inline-start`, `padding-inline-end`, `inset-inline-start`, `text-align: start`, `border-inline-end`, `float: inline-start`, `border-start-start-radius`. Tailwind: `ms-*`, `pe-*`, `text-start`, never `ml-*`, `pr-*`, `text-left`.
- Reserve physical left/right for physical geometry such as safe-area insets.
- Flex rows and grid columns mirror under `dir="rtl"` on their own; physical values inside them, `translateX`, `background-position` and hand-positioned `left`/`right` do not. Give those a `[dir="rtl"]` override.
- Progression (star ratings, step indicators, progress bars) mirrors in RTL: fill from the leading edge. Digit order never reverses.

## Order by importance

- Most important content near the top and the leading edge.
- Within a row: identifying content leads, metadata and actions trail.
- Never bury the one number the user came for under secondary detail; demote detail into collapsed sections, tabs or detail views. Primary fact first, its label below.
- Visual order matches DOM order. Never reorder with `order`, `row-reverse` or grid placement.

## One primary action per view

- One primary action per view. More than 3 secondary actions go behind a menu.
- Prefer a short view linking deeper over one long view showing everything at the top level.

## Hint at hidden content

- Every off-screen or collapsed piece of content needs a visible cue: the project's established cue, the next item peeking `16–32px` past the scroll edge, or a disclosure control.
- A card row ending exactly at the container edge looks complete; nobody scrolls it.
- Disclosure controls name what is hidden: "Show 12 more results", not "More".
- A truncated value the user needs has a way to the full text: expand control, detail view, or a tooltip that also opens on keyboard focus. A hover-only `title` does not count.
- Peek sizing: item width = `100%` + padding − gap − peek; add `scroll-padding-inline` equal to the padding and `scroll-snap-align: start`.

## Control clearance

Without an established density system:

| Between | Starting point |
| --- | --- |
| Adjacent bordered or filled controls (buttons, inputs) | `12px` |
| Visible glyphs of borderless text and icon controls, counting their own padding | `24px` |
| Unrelated control groups | `24px` or more |

Compact layouts may use less, as long as hit areas never overlap and controls stay distinct.

## Inset buttons from the edges

- In content layouts keep full-width buttons inside the layout margins, starting near `16px` inline on mobile. They may span the full content width inside the margins.
- Bottom action bar: `padding-bottom: calc(16px + env(safe-area-inset-bottom))`.
- Edge-to-edge actions only when following established platform chrome, accounting for safe areas and distinguishable from system UI.

## Content bleeds, controls float

- Backgrounds and media extend to the viewport edges; controls and text stay inside layout margins and safe areas.
- Full-bleed pattern: `grid-template-columns: 1fr min(55ch, calc(100% - 48px)) 1fr`, children in column 2, `.full-bleed` on `1 / -1`.
- `env(safe-area-inset-*)` is non-zero only with `viewport-fit=cover` in the viewport meta.
- Safe-area insets are physical: a floating button uses `right: calc(16px + env(safe-area-inset-right))` plus a `[dir="rtl"]` override to `left`.
- Content scrolls beneath sticky chrome. Set `scroll-padding-block-start` to the sticky header height.

## Hold structure until it breaks

- Breakpoints come from content, not device presets (not `768px` because a preset says so). Keep the expanded layout until it stops fitting, then collapse.
- Prefer container queries for components: `@container` on the parent, not `@media` inside a reusable component.
- A container query styles only descendants. `container-type: inline-size` on a flex item with no width, inline-block or absolute box collapses it to zero; give it a definite width.
- Design for the smallest and largest supported sizes first, including 320px width and 200% zoom.

## Plan for growth and clipping

- Translated strings grow, short ones proportionally more; a one-word button label is the riskiest element.
- Size text containers with `max-width` and `min-height`, never fixed width or height. Let rows wrap (`flex-wrap: wrap; gap: 12px`). Buttons sized by label: `padding-inline: 16px; max-width: 100%`.
- Fixed-height text boxes clip at 200% zoom: use `min-height`, or `max-height` with `overflow-y: auto`.
- Long words and wide tables overflow tracks: `minmax(0, 1fr)` on grid tracks, `min-width: 0` on flex children.
- `width: 100%`, never `100vw` (includes the scrollbar).
- Full-height panes `100dvh`, not `100vh`.
- Modal: `max-height: 100dvh`, scrolling body, action row outside the scroll area.
- Never park a critical action where resizing, zoom, scrolling or the on-screen keyboard clips it. Keep it in normal flow or stable chrome (sticky footer with safe-area padding, or the top of the view).
