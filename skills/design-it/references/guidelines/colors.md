# Colors

Rules for building and using a color system: ramps, roles, token names, contrast and emphasis.

## In an existing codebase

The project's color tokens and notation win. These rules decide only how existing tokens are used; never introduce a new colour. Palette generation applies only when there is no existing codebase. A consistent hex system beats hex with scattered `oklch()`. Perceived lightness throughout means OKLCH `L` (`0`–`1`).

## Use tokens in their role

- Components reference only semantic tokens, never primitives (`--blue-600`, `bg-blue-600`) or color literals.
- Never borrow a token because its value is right today (a separator as text color, a text token as a background). If a role has no token, it is missing; say so.
- Separator and border are separate roles even when they share a value.

## One color, one meaning

- One color, one purpose across the interface. Anything within `15°` of OKLCH hue counts as the same color.
- If the accent means interactive, headings stay neutral and no interactive element renders neutral.
- Never let color be the only carrier of meaning; pair it with an icon or a label.
- Selected states (active tab, checked segment) may use the accent on glyph and label: state, not emphasis.
- Gain/loss colors are per-locale (Chinese finance UIs show gains in red).

## Fill exactly one action per view

- One primary action gets the filled accent; peers stay neutral.
- Color goes on the background, not the label. Accent text on a neutral button reads as a link.
- Several colored backgrounds are fine when they encode distinct states or categories, not competing peers.
- Destructive action when danger hue sits near the accent: distinct treatment, e.g. outlined button with an icon.

## Contrast thresholds

Measure the foreground against the background it actually renders on (nearest painted ancestor, e.g. the card, not the page). Never estimate.

| WCAG 2 | AA | AAA |
| --- | --- | --- |
| Text | 4.5:1 | 7:1 |
| Large text (`24px`+ or `18.67px` bold) | 3:1 | 4.5:1 |
| UI components, graphical objects | 3:1 | n/a |

Disabled controls and logos are exempt.

| APCA | Minimum |
| --- | --- |
| Body text | Lc 75, preferred Lc 90 |
| Non-body text (labels, headlines) | Lc 60 |
| Large text (`36px` regular or `24px` bold) | Lc 45 |
| Fine-detail or outline icons | Lc 45 |
| Solid icons, UI components | Lc 30 |
| Discernible-only non-text (dividers) | Lc 15 |
| Disabled and placeholder text (aim) | Lc 30 |

- Lc is signed; compare the absolute value.
- White on most Tailwind `500` fills and several `600` fills (green, amber) fails 4.5:1. Measure.
- Input boundaries and focus rings need 3:1; `300` on white does not reach it.
- Text polarity: WCAG 2 neutral crossover near 56% OKLCH lightness. At `oklch(65% 0 0)` black is `6.49:1`, white `3.23:1`. Measure colored backgrounds.
- Body text needs a background near a lightness extreme; on `L` `0.75` even black reaches only about Lc 60.
- Text on alpha colors (`/50`, `rgba(`, `color-mix(` with `transparent`): measure the rendered result or use a solid token. Translucent or `backdrop-filter` surfaces: test against the lightest and darkest content behind, or make them opaque enough.
- Text over images or gradients: measure the worst region or add a scrim. Keep text off gradients where you can.
- Fixing a pair: change lightness, hold hue and saturation; reduce saturation only to stay in gamut. Remeasure. Never quietly change brand colors.

## Palette generation (no existing codebase only)

- Default notation `oklch()`. Build ramps with a color library (`culori`, `colorjs.io`, `chroma.js`) in a perceptual space, never by eye or HSL.
- One neutral ramp (80–90% of the interface), one accent ramp, 0–4 status ramps (`danger`, `warning`, `success`, `info`) only for states the product shows. Second accent hue only when two things must be distinguishable at a glance.
- Neutral: pure gray is a fine default. Optional tint toward the accent at chroma `0.005`–`0.02`. Warm reads editorial, cool reads technical; hold one temperature across the ramp. Never fewer neutral steps than accent steps.
- Status hues at least `15°` from the accent; red danger, amber warning, green success. Status ramps usually need four roles: subtle background, border, solid, text.
- Brand color goes on the solid-fill step (`600` / Radix `9`). If white text on it fails, keep it where it lands and use a darker step for fills (`#3b82f6` measures 3.68:1, so it sits at `500`, fills use `600`). Pin a contractually fixed brand color; otherwise snap it onto the ramp.

Ramp properties:

- Lightness steps steadily in OKLCH `L`; hue constant end to end.
- Chroma peaks mid-ramp and falls toward both ends; ends stop short of pure black and white.
- `50`–`200` about `0.04`–`0.05` apart in `L`; mid-ramp `0.07`–`0.10`. Adjacent steps under `0.03` apart: drop one.
- Across hues, same step = same perceived lightness; chroma as the same proportion of each hue's own maximum, never one copied number.
- Generate against sRGB; vivid P3 values go after the sRGB value inside `@media (color-gamut: p3)`.

Step roles (Tailwind / Radix):

| Role | TW | Radix |
| --- | --- | --- |
| Page / subtle background | `50` | `1` / `2` |
| Component background | `100` | `3` |
| Component hover, active/selected, subtle border | `200` | `4` / `5` / `6` |
| Border, focus ring | `300` | `7` |
| Hovered border | `400` | `8` |
| Solid fill / solid hover | `600` / `700` | `9` / `10` |
| Low-contrast text | `700` | `11` |
| High-contrast text | `900` | `12` |

Prefer Radix's role-defined model for a new system. Do not generate a step no role consumes.

## Token naming

- Two tiers: primitives by hue and step (`--blue-600`), semantics by role (`--color-accent-solid`) pointing at primitives.
- Grammar: `--color-{bg|text|border}-{variant}-{state}`; `--color-{accent|danger|…}-{subtle|border|solid|text}-{state}`.
- One word per concept: `text`, `bg`, `border`, `accent`. Reserve `primary` for "most prominent of its group"; brand is `accent`.
- Never name semantics by hue, component or position (`--color-blue-button`, `--color-sidebar-gray`, `--color-light-gray`, `--color-text-2`).
- Role inventory: surfaces (page, surface, raised, sunken, overlay scrim); text (primary, secondary, disabled, inverse, on-accent); borders (subtle, default, strong, focus ring, separator); accent (subtle, border, solid, solid hover, text); per status (subtle, border, solid, text).

## Dark mode and increased contrast

- Not the light ramp reversed: swap semantic roles, then lower accent chroma a step or two, widen dark-end separation and remeasure every pair.
- One switching mechanism: `prefers-color-scheme` alone without a toggle; `.dark` class with a toggle; `light-dark()` needs `color-scheme: light dark`.
- `prefers-contrast: more` gets its own value per appearance, widening the gap to the background by at least `0.15` OKLCH `L`; aim for Lc 90 on body text.

## Gradients

- Default `in oklab`; use `in oklch` (usually `shorter hue`) when a two-hue gradient goes gray mid-way, or add a middle stop.
- Large low-contrast gradients band: widen contrast, shrink area or add subtle noise.
