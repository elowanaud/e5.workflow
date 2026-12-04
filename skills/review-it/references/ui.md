# UI

## Scope

Visual craft: how the interface looks and holds together. Layout, grouping, alignment, spacing, typography, color usage and tokens, radius, shadows, icons, motion values, design-system consistency, dark mode, and resilience to resizing, long or translated text and RTL.

Not this category:
- **ux**: flows, empty/loading/error states as behavior, copy and wording, feedback, friction, confirmations.
- **accessibility**: focus rings, keyboard, ARIA, hit areas, the reduced-motion requirement, reflow at 320px and 200% zoom, and any contrast pair that fails WCAG (4.5:1 text, 3:1 large text and UI boundaries). A pair that passes WCAG but drifts from the token system or reads weak is ui.
- **performance**: animation cost beyond the `transition: all` and `will-change` misuse listed here; bundle size.
- **refactor**: component structure and duplication in logic. Duplicated styling that should be a component or token stays here.
- **edge-case**, **security**, **tests**: never here.

## Code checklist

**Design system and tokens**
- A hand-rolled control (`<div onClick>` styled as a button, a custom dropdown) next to the project's existing component or primitive.
- Raw literals where semantic tokens exist: hex, `rgb(`, `oklch(`, `bg-white`, `text-gray-500`, `border-gray-200`, `bg-blue-600` in a component instead of `bg-card`, `text-muted`, `border-border` or the project's equivalents.
- A token used outside its role: a border token as text color, a text token as a background.
- A new near-duplicate color, spacing, radius or shadow value beside an existing token. Two colors that look alike but differ are drift.
- The same long utility string repeated on several elements: a missing component or variant.
- One detail done two ways in the project (two radius scales, two depth strategies, two icon libraries, two press scales).
- Token names describing appearance or place (`--blue-button`, `--sidebar-gray`, `--light-gray`) instead of role.

**Layout and spacing**
- Off-scale spacing (`13px`, `px-[18px]`) when the project has a 4/8px scale.
- Gap between groups not clearly larger than within a group (aim for 2x: `8px` inside, `16px`+ between).
- Lines or borders compensating for uniform spacing; a separator plus a large gap doing the same job.
- Stray leading edges: siblings padded differently, an icon a few px off the text edge.
- Asymmetric padding with no content reason.
- Controls packed too tight: under `12px` between bordered controls, under `24px` between borderless icon/text buttons, unless the project has an established density.
- Full-width buttons glued to the viewport edge on mobile instead of inset (~`16px`) inside safe areas.
- Visual order diverging from DOM order via `order`, `row-reverse` or grid placement.
- Several filled/accent actions in one view; more than 3 secondary actions not grouped in a menu.
- Structural hacks: negative margins undoing parent padding, escape-hatch `calc()`, absolute positioning to dodge flow.

**Resilience (resize, long text, RTL)**
- Fixed `width` or `height` on a box holding text: use `min-height`, `max-width`, wrapping rows.
- `1fr` track or flex child holding long text or a table without `minmax(0, 1fr)` / `min-width: 0`.
- `width: 100vw` (adds horizontal scroll); `height: 100vh` on a mobile pane (use `100dvh`).
- `@media (max-width)` inside a reusable component where `@container` belongs; `container-type` on a shrink-to-fit box (collapses to 0).
- Sticky header with no `scroll-padding-block-start`.
- `env(safe-area-inset-*)` without `viewport-fit=cover` in the viewport meta.
- Physical properties on mirrored UI: `ml-`, `pr-`, `left:`, `text-left`, `float: left`, `translateX`. Use `ms-`, `pe-`, `inset-inline-start`, `text-start`.
- Directional icons (arrows, chevrons, send) not mirrored under `dir="rtl"`; non-directional ones (logos, checkmarks, media playback) mirrored.
- Truncated text the user needs with no way to the full value; collapsed or horizontally scrolled content with no visible cue (peek `16–32px`, chevron, "Show 12 more").

**Typography**
- Font sizes or weights outside the project's scale; a subordinate heading as large as its parent.
- `line-height` in `px`/`rem` instead of unitless; under `1.4` on text wrapping to 3+ lines (body `1.5–1.6`, headings `1.2–1.3`, display `1.1`).
- Weights `100–300` under `18px`; `font-weight` with no loaded face (synthesized bold).
- `letter-spacing` in `px`; headings `24px`+ untightened is polish only (`-0.01em` to `-0.02em`); small uppercase labels `0.05em`.
- Long-form text with no measure cap (60–75 characters, about `45–60ch`).
- Timers, counters, prices, numeric columns without `font-variant-numeric: tabular-nums`; `font-feature-settings: "tnum"` instead of the property.
- `text-wrap: balance` on paragraphs (use `pretty`); `text-align: justify` in app UI.
- `-webkit-line-clamp` without `display: -webkit-box`; long IDs/URLs without `overflow-wrap: break-word`.
- `<input>` under `16px` on mobile with no override (iOS zooms the page).
- `...`, `--`, straight quotes in rendered strings instead of `…`, dashes, curly quotes.
- `antialiased` / font smoothing set per component instead of once on the root.
- `user-select: none` on text containers.

**Surfaces, color, icons**
- Nested rounded surfaces with the same radius: outer = inner + padding + border (skip past `24px` padding).
- Mixed depth strategies (borders here, shadows there); dramatic drop shadows; borders used only for elevation.
- Shadow ring (`0 0 0 1px`) with no `border: 1px solid transparent` (forced-colors drops shadows).
- Content images outlined with a tinted color: use `1px` outline, offset `-1px`, `oklch(0 0 0 / 0.1)` light, `oklch(1 0 0 / 0.1)` dark.
- `:hover` styles not behind `@media (hover: hover)` (sticks after tap on touch).
- Scrollable dialog, drawer or menu without `overscroll-behavior: contain`.
- Icon SVGs with hardcoded `fill`/`stroke` instead of `currentColor`; separate assets per state.
- Icon stroke not matching adjacent text weight (`1.5px` at 400, `2px` at 500–600, `2.5px` at 700); icons mixed from two libraries on one surface; outline and filled variants used interchangeably (fill = active).
- Missing visual states on interactive elements: hover, active, selected, disabled.
- Dark mode: a new custom color with no dark variant; depth shadows on dark surfaces (use a `1px` light ring); hardcoded light colors that do not repoint.
- Decorative color or gradients carrying no meaning; one accent meaning two things; status hue too close to the accent.

**Motion values**
- `transition: all` / `transition-all`; animating `width`, `height`, `margin`, `padding` instead of `transform`/`opacity`.
- Keyframes on toggled interactive state (cannot reverse) instead of transitions.
- Durations out of range: small elements ~`150ms`, menus ~`250ms`, modals/drawers `350–450ms`; exits shorter than enters.
- `ease-in` on enters; springs with bounce other than `0`; springs on color/opacity changes.
- Popovers scaling from center instead of their trigger (`transform-origin`); anything scaling from `0`; modals entering below `0.98`.
- Press scale below `0.96` without a project convention; press scale applied to disabled buttons.
- Animation on high-frequency interactions (keystrokes, row hover, command menu open).
- Color transitions firing on theme switch with no suppression.
- `will-change: all` or on elements that never animate.

## Severity

The numbers in this file are leads, not findings. A finding that rests only on one of them, with no project token, convention or visible break behind it, is Low at most.

- **Critical**: the UI is unusable or hides content for every user at a supported size. Example: a fixed-height modal clips its only submit button on any laptop-height viewport.
- **High**: content or an action is clipped, overlapped or unreachable in a realistic case, or the visual system breaks visibly. Example: a German label overflows a `width: 96px` button and hides the action; dark mode renders hardcoded `#fff` cards on a dark page.
- **Medium**: a visible inconsistency, hierarchy break or token bypass that will drift. Example: `text-gray-500` and `#6b7280` used beside the existing `text-muted` token; a hover state stuck after tap on mobile.
- **Low**: isolated polish, including a reused icon or style that does not impair use or break a project rule. Example: card and inner image share `rounded-xl` with `p-2`, so the corners do not nest.

## False positives

- Taste: a different but coherent choice of spacing, radius, color or font. A finding needs a visible failure or an inconsistency with the project.
- Values that differ from the numbers above when the project has its own scale, density or motion language applied consistently (a no-shadow style, a `0.95` press scale everywhere).
- Following an existing project convention, even an imperfect one, unless the change makes it worse.
- Optical nudges and heuristics (tracking, scale ratios) where nothing visibly breaks.
- Contrast pairs that fail WCAG, focus rings, hit areas, reduced motion: report under accessibility.
- Copy, empty/error states and flow issues: report under ux.
- Pre-existing styling the diff does not touch.
- Generated, vendored or third-party component styles the project does not own.
