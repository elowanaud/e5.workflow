# Craft

Craft principles every product-UI variant follows, so each one reads as decided rather than generated.

## In an existing codebase

The project's tokens, token names, fonts and components win. The principles below then shape structure, hierarchy, composition and states. Picking a direction, a palette, a type pairing or token names applies only in free mode.

## The bar

- Generic output is the default failure. If another model given a similar prompt would produce substantially the same variant, it fails.
- Differ because the design came from this user, this task, this world, never for its own sake.
- Defaults hide in what feels like infrastructure: typography, navigation, data display, token names. Everything is design; when you stop asking "why this?", defaults win.
- Token names evoke a world (`--ink`, `--parchment`), not a template (`--gray-700`, `--surface-2`).

## Intent first

Answer before building:
- **Who is this human?** The actual person, where they are, what they did 5 minutes before and will do 5 minutes after.
- **What must they accomplish?** The verb. It decides what leads, follows, hides.
- **What should it feel like?** Words that mean something. "Clean and modern" means nothing.

If too vague to answer, state the most responsible assumption and let the round show it.
Intent is systemic: "warm" means warm surfaces, text, borders, accents, semantic colors, type. Be able to say why for every choice; "it's common" means you defaulted.

## Choosing a direction (no codebase)

Produce all four before proposing a direction:
- **Domain**: at least 5 concepts, metaphors, vocabulary from the product's world.
- **Color world**: at least 5 colors that exist naturally in the physical version of this space.
- **Signature**: one visual, structural or interaction element that could only exist for this product.
- **Defaults**: 3 obvious choices for this interface type, visual and structural, then reject each for an alternative.

Test: remove the product name. Could someone tell what it is for? If not, explore deeper.
Also place it on: quiet or loud, dense or spacious, serious or playful, geometric or organic.

## Hierarchy and composition

- **One focal point per view.** Name it, then make it win by size, contrast, position or surrounding space. Demote the rest deliberately.
- **Type scale is a ratio.** ~1.2 dense/calm, ~1.25 most product UI, ~1.333 expressive. 14px base at 1.25: `caption 11 · body 14 · h4 16 · h3 18 · h2 22 · h1 28 · display 44+`. Whole pixels. Detail in typography.md.
- **Weight and color beat size.** One 14px size holds three tiers: `value 600/primary`, `label 500/secondary`, `meta 400/muted`. Use size, weight and color together, never size alone. If squinting cannot separate headline, body, label, hierarchy is too weak.
- **Density is a decision in px.** 12–16px panel padding reads workbench-tight; 24px reads brochure. Pick it, name it, hold it.
- **Breathe unevenly.** Group related things tightly, put real air between groups. Same card size, gap and density everywhere is no one deciding.
- **Proportions speak.** A 280px sidebar says navigation serves content; 360px says peers. Every width states a relationship.
- **~60/30/10**: dominant neutral, secondary tone, ~10% accent. One accent used with intention. Gray builds structure; color communicates status, action, identity.
- **Space and weight before lines.** Reach for whitespace and tonal shift before borders and dividers.
- **Optical sizing.** Slightly negative tracking on large headings; body line-height ~1.5.
- **Infinite expression.** A metric can be hero number, inline stat, sparkline, gauge, progress bar, delta or badge. The same icon-left-number-big-label-small box everywhere signals generated.

## Surfaces and depth

- **Elevation is numbered.** Base, then levels a few lightness points apart (dark: base → +7% → +9% → +12%); light mode stays light and adds shadow. Felt, not seen. Detail in surfaces.md.
- Sidebars share the canvas background, separated by a subtle border.
- Dropdowns and popovers sit one level above their parent surface.
- Inputs are slightly darker than their surroundings (inset).
- **Borders** low-opacity rgba, not solid hex. Dark around `rgba(255,255,255,0.06–0.12)`, light slightly higher. Progression: standard, softer, emphasis, focus ring.
- **Depth: choose one and commit.** Borders-only, subtle shadows, layered shadows, or surface-color shifts. Never mix.
- **Squint test:** blurred, hierarchy still reads and nothing jumps out.

## Tokens and system

- Every color traces to primitives: foreground, background, border, brand, semantic (destructive, warning, success). No random hex. Detail in colors.md.
- Text has four levels: primary, secondary, tertiary, muted.
- Spacing: base unit 4 or 8px, multiples only, scaled micro / component / section / major. Padding symmetrical unless content demands otherwise. Detail in layout.md.
- Radius is a scale: small for inputs and buttons, medium for cards, large for modals. Never mix sharp and soft randomly.
- Controls get dedicated background, border and focus tokens, not reused surface tokens.
- Dark mode: lean on borders over shadows, desaturate semantic colors slightly, keep one hue and shift only lightness.

## Use what exists

- **Read the ground first:** existing app, tokens, component patterns, and the project's design docs (`DESIGN.md`, `.interface-design/system.md`) if present. Apply their decisions and hold to their values.
- **Controls: native → headless primitive → hand-roll.** Never `<div onClick>` what the platform provides. Hand-rolling owes the full contract: arrow keys, Enter, Escape, focus trap and return, ARIA roles and state, click-outside, scroll-lock. Detail in accessibility.md.
- **Styling order: design system → component → semantic token → utility.**
  1. Use the project's design system and variants before a one-off.
  2. Extract a component on the second real reuse.
  3. Bind to semantic tokens: `bg-card border-border text-muted-foreground`, not `bg-white border-gray-200 text-gray-500`.
  4. Inline utilities only for genuine one-offs.
- **Banned literals:** hardcoded `gray-200`, `#fff`, `px-4`-style raw values where a token exists. They break theming and dark mode.
- **Match the codebase's styling convention** (Tailwind, CSS modules, CSS-in-JS). Never introduce your own.

## States and polish

- **States are not optional.** Interactive: default, hover, active, focus, disabled. Data: loading, empty, error.
- **Concentric radius:** `outerRadius = innerRadius + padding`.
- **Tabular numbers** on every dynamic number: `font-variant-numeric: tabular-nums`.
- **Optical alignment:** icon-side padding ≈ text-side − 2px; nudge play triangles ~2px right.
- **Hit areas** 44×44px, 40 minimum; extend small controls with a pseudo-element. Never overlap hit areas.
- **Lift with shadow, not border.** Light: `0 0 0 1px rgba(0,0,0,.06), 0 1px 2px -1px rgba(0,0,0,.06), 0 2px 4px rgba(0,0,0,.04)`. Dark: `0 0 0 1px rgba(255,255,255,.08)`. Keep borders for dividers and input outlines.
- `text-wrap: balance` on headings, `pretty` on body; `-webkit-font-smoothing: antialiased` on the root.
- Image outlines: 1px inset, pure `rgba(0,0,0,0.1)` light / `rgba(255,255,255,0.1)` dark, never tinted.

## Motion essentials

Detail in motion.md.
- No animation on actions repeated 100+ times a day. Standard animation for modals, drawers, toasts.
- Under 300ms: press 100–160ms, tooltips 125–200ms, dropdowns 150–250ms, modals/drawers 200–500ms.
- Enter with `cubic-bezier(0.23, 1, 0.32, 1)`; on-screen movement `cubic-bezier(0.77, 0, 0.175, 1)`. Never `ease-in`.
- Press: `scale(0.97)` on `:active`, never below 0.95. Never animate from `scale(0)`; start at `scale(0.95)` + `opacity: 0`.
- Popovers scale from their trigger; modals stay centered. Stagger 30–80ms; exits faster than enters.
- Animate only `transform` and `opacity`. Never `transition: all`. Respect `prefers-reduced-motion`.

## Avoid

Harsh borders · dramatic surface jumps · flat hierarchy · monotone layout · inconsistent spacing · mixed depth strategies · missing states · dramatic drop shadows · large radius on small elements · thick decorative borders · decorative gradients and color · multiple accents · different hues per surface · default typography (system/Inter, size-only hierarchy) where a direction was set · structural hacks (negative margins undoing padding, escape-hatch `calc()`, absolute positioning to dodge flow).

## Checks before showing

- **Swap:** swap in the usual typeface and a standard template. Where nothing changes, you defaulted.
- **Squint:** hierarchy readable, nothing harsh.
- **Signature:** point to five specific elements carrying it.
- **Token:** read the variables aloud; they belong to this product, not any project.
