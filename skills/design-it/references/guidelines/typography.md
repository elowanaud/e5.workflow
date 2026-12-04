# Typography

Rules for how text renders: type scale, spacing, weights, wrapping, numbers, truncation and punctuation.

## In an existing codebase

The project's fonts, type scale, line-heights and tokens win. These rules decide only how existing values are used; never introduce a new font, size or weight. Never propose a new typeface unless the task asks for a type change.

## Exact rules

- Unitless line-height; weight `400`+ below `18px`; 60–75 character measure; `16px` inputs on iOS; `tabular-nums` on changing values.
- Letter-spacing, pairing and scale ratios are heuristics: follow the project's scale.

## Fewer fonts, sizes and weights

- Rarely more than three fonts; marketing pages can carry more than apps.
- Weight and size carry hierarchy; each extra weight or size dilutes it.
- Pair for contrast: serif headline over sans body reads deliberate; two near-identical sans-serifs read as a mistake.
- Weights `100`–`300` only at `28px` and up.
- Use a family's `Display` cut for large sizes and `Text` cut for small ones.
- Load every face the design uses; browsers synthesize missing weights/styles and distort the face. Never `font-synthesis: none` on body or interface text.
- Type change fallback stacks: `system-ui, sans-serif`, or a brand face with fallbacks (`"Helvetica Now", "Helvetica Neue", Arial, sans-serif`). Serve `.woff2`.

## Type scale

Define a small set of sizes; pair each with line-height and weight so a role is one decision. Name by role on teams (`text-body-sm`). Starting scale for a product interface:

| Role | Size | Line-height | Weight |
| --- | --- | --- | --- |
| Display | `2.25rem` (36px) | `1.1` | `600` |
| Title | `1.5rem` (24px) | `1.2` | `600` |
| Heading | `1.125rem` (18px) | `1.3` | `600` |
| Body | `1rem` (16px) | `1.5` | `400` |
| Caption | `0.8125rem` (13px) | `1.4` | `400` |

- Emphasis within a role is one weight step up (`400` → `500`), not a size change.
- Headings descend with level (h1 display, h2 title, h3 heading). A subordinate heading never overpowers its parent. Deep levels may share a size if weight or letter-spacing keeps them distinct. A heading is never smaller than body text unless it is a deliberate overline.

## Size floors

- Long-form body starts at `16px`; move off only for a nameable reason (typeface runs small, narrow measure, dense professional tool).
- UI text: inputs and menus `14px`, captions `13px`, rarely below `12px`.
- `font-size` in `rem`, never `px`.

## Line-height

- Display `1.1`, headings `1.2`–`1.3`, body `1.5`–`1.6`. Always unitless.
- Anything wrapping to 3+ lines needs at least `1.4`, even in a height-constrained row (card descriptions included).

## Letter-spacing

- Headings `24px`+: `-0.01em` to `-0.02em`. Uppercase labels `14px` or smaller: `0.05em`. Body: `0`.
- Always `em`, never `px`. Never `font-kerning: none`.

## Measure

- Cap long-form text at 60–75 characters per line: about `45ch`–`60ch`, roughly `420px`–`570px` at `16px` body. `max-w-md` (448px) and `max-w-lg` (512px) fit; `max-w-prose` (65ch) runs 80+ characters.

## Wrapping and alignment

- `text-wrap: balance` on headings and short descriptions; never on paragraphs.
- `text-wrap: pretty` on paragraphs to avoid a lone last word.
- `overflow-wrap: break-word` where a long word, link or ID could escape.
- `white-space: nowrap` on labels and badges where a break looks broken.
- Interface text `text-align: start`. Never `justify` in application UI.

## Numbers

- `font-variant-numeric: tabular-nums` on timers, counters, prices and numeric table columns. Prose figures stay proportional.
- Prefer `tabular-nums` on the interface face over a monospace font.
- Use properties over raw tags: `font-weight: 650`, not `font-variation-settings: "wght" 650`; `tabular-nums`/`slashed-zero`, not `font-feature-settings`. Leave `font-optical-sizing: auto`. Raw tags only for custom axes (`"GRAD" 80`) or features with no property (`"ss01" 1`).
- Real small caps via `font-variant-caps`, superscripts/subscripts via `font-variant-position` (font must include the glyphs).

## Truncation

- One line: `overflow: hidden; text-overflow: ellipsis; white-space: nowrap` (Tailwind `truncate`).
- Several lines: `display: -webkit-box; -webkit-box-orient: vertical; -webkit-line-clamp: 3; overflow: hidden` (`line-clamp-3`).
- A truncated value always needs a way back to the full text.

## Case and punctuation

- Write text in natural case; set case with `text-transform`.
- Typographic characters in rendered text: curly quotes, en dash for ranges (`2010–2020`), em dash for asides, `…` not `...`, `&nbsp;` in `10 km`. Code keeps straight quotes.
- `&shy;` or `hyphens: auto` with correct `lang` for controlled word breaks.

## Underlines

- `text-underline-position: from-font; text-decoration-thickness: from-font`, or tune by hand (e.g. `1px` thickness, `3px` offset).
- Dotted underline signals extra information (abbreviation, defined term).
- Never `text-decoration-skip-ink: none`. Only underline color animates reliably.

## Inputs at 16px on mobile

iOS Safari zooms when input text is below `16px`. Either size up on mobile (`text-base sm:text-sm`), or keep `font-size: 16px` and render smaller with `transform: scale()` (widen by the inverse scale, divide line-height by the factor, transparent input inside a wrapper that draws the surface). Style hints with `::placeholder`, caret with `caret-color`.

## Rendering details

- `-webkit-font-smoothing: antialiased; -moz-osx-font-smoothing: grayscale` once on the root (`antialiased`), never per component.
- Set `lang`; set `dir` on the document and wherever direction changes. Wrap mixed-direction values (names, numbers, URLs) in `<bdi>`. A paragraph of 3+ lines aligns to its own script; short snippets follow the UI direction.
- Buttons and badges: `text-box: trim-both cap alphabetic` as progressive enhancement to stop text sitting low.
- Decorative text (drop caps, gradient text via `background-clip: text`, outlines, `text-shadow`) in CSS, never images. Use a static cut for `-webkit-text-stroke` if a variable font shows inner lines.
- Keep text selectable. `user-select: none` only on drag or gesture surfaces. A branded `::selection` must stay legible.
