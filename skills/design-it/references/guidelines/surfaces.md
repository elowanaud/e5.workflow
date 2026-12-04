# Surfaces

Exact values for radius, shadows, image outlines, icons and optical alignment in generated HTML/CSS.

## In an existing codebase

The project's existing tokens, components, radii, shadows and icon library win. These rules decide only how they are used, never introduce a new value or style. A deliberate, consistent convention (e.g. no shadows) stays. The same detail done two ways is the thing to fix.

## Exact values

Values here are exact, not ranges: `oklch(0 0 0 / 0.1)` is not `0.15`, a `1.5px` stroke is not `2px`. Only the optical nudges and the concentric padding cutoff are starting points, judged by eye.

## Concentric radius

- Nested surfaces with a visible, even inset: `outer = inner + padding + borderWidth`.
- Example: outer `20px`, padding `8px`, inner `12px`. Never the same radius on parent and child.
- Past `24px` padding, or deliberately asymmetric padding, treat layers as separate surfaces and keep each one's radius.

## Optical alignment

- Button with text + icon: icon side gets `2px` less padding (e.g. `padding-inline: 16px 14px`), then judge by eye.
- Play triangle: shift toward its point, e.g. `transform: translateX(2px)` (physical; playback icons never mirror).
- Asymmetric glyphs (stars, arrows, carets): fix the `viewBox`/path in the SVG; else nudge a wrapper by `1px`.

## Shadows for elevation, borders for structure

- Replace a border that exists only for depth with layered transparent `box-shadow`.
- Keep borders on dividers, separators, table cells, selected states and form inputs (input boundary needs 3:1 non-text contrast).
- Always keep `border: 1px solid transparent` under a shadow ring: forced-colors mode drops `box-shadow` and paints the border. It also keeps the box size.

Light mode (ring, lift, ambient):

```css
:root {
  --shadow-border:
    0px 0px 0px 1px oklch(0 0 0 / 0.06),
    0px 1px 2px -1px oklch(0 0 0 / 0.06),
    0px 2px 4px 0px oklch(0 0 0 / 0.04);
  --shadow-border-hover:
    0px 0px 0px 1px oklch(0 0 0 / 0.08),
    0px 1px 2px -1px oklch(0 0 0 / 0.08),
    0px 2px 4px 0px oklch(0 0 0 / 0.06);
}
```

Dark mode keeps one white ring (depth shadows vanish on dark):

```css
--shadow-border: 0 0 0 1px oklch(1 0 0 / 0.08);
--shadow-border-hover: 0 0 0 1px oklch(1 0 0 / 0.13);
```

Usage: `border: 1px solid transparent; box-shadow: var(--shadow-border); transition: box-shadow 150ms ease-out;` and `--shadow-border-hover` on hover.

## Image outlines

- Content images: `outline: 1px solid var(--image-outline); outline-offset: -1px;`.
- `--image-outline`: `oklch(0 0 0 / 0.1)` light, `oklch(1 0 0 / 0.1)` dark.
- Never a palette near-black (`#111827`), tinted neutral (slate, zinc, neutral) or the accent: it shows as a colored fringe.
- Use `outline`, not `border`: it never changes size and follows the corner radius.
- Skip transparent artwork (logos, illustrations).

## Hover and touch

- Put hover-only styling behind `@media (hover: hover)`; on touch, `:hover` latches after a tap.
- Where a control draws its own pressed state, set `-webkit-tap-highlight-color: transparent`.

## Overlays

- Scrollable dialogs, drawers, menus, side panels: `overscroll-behavior: contain`.

## Icon stroke matches text weight

| Adjacent text | Rendered stroke |
| --- | --- |
| Regular (400), 14–16px | `1.5px` |
| Medium/semibold (500–600) | `2px` |
| Bold (700), or emphasized standalone icon | `2.5px` |

- Widths are rendered pixels. A 24px-grid icon drawn at 16px scales its stroke by 16/24; use `vector-effect: non-scaling-stroke` on shapes (or the library's absolute-stroke option).
- One icon library per surface. Never mix libraries on one toolbar. No stroke variants: keep native stroke, use size or color for emphasis.
- Size inline icons at `1em`–`1.25em` of the adjacent font size.
- Always SVG, never raster. Recognizable at the smallest render size (often `16px`); prefer a simplified glyph there. Use the per-size grid (16/20/24) matching render size.

## One SVG, recolored per state

- Draw with `currentColor`; strip hardcoded `fill="#..."`/`stroke="#..."`.
- States from CSS color and opacity, never separate assets (e.g. disabled `opacity: 0.4`).
- Outline variant is the default (toolbars, rows, inline); fill marks selected/active. Never use them interchangeably.

## Icons in RTL

Under `dir="rtl"`, mirror (`scale: -1 1`) only direction-bound icons; one flip mechanism per element.

| Flip | Don't flip |
| --- | --- |
| Back/forward arrows, nav chevrons | Logos, brand marks |
| Text alignment, list, indent glyphs | Checkmarks |
| Speaker/volume waves | Physical objects (clocks, cups, pencils) |
| Directional glyphs ("send") | Media playback (stays LTR) |

Composite icons: analyze part by part; a badge or slash may stay put while the base flips.
