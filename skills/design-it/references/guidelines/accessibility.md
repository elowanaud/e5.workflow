# Accessibility

WCAG 2.2 A/AA rules every generated design meets in its HTML/CSS: semantics, focus, keyboard, hit areas, forms, contrast, announcements, motion and zoom.

## In an existing codebase

The project's existing tokens, components and focus styles win. These rules decide only how they are used, never introduce a new value or style. Keep an established, usable density. When unsure, take the platform default over a custom rebuild, and remove ARIA rather than add it.

## Native elements first

- `<button>` for actions, `<a href>` for navigation. Never `<div onclick>`/`<span onclick>`. A "button" that navigates is a styled `<a>`.
- No ARIA when a native element exists. Never `<button role="button">`, never `role="menu"` on site nav, never `aria-label` on a plain `<div>`/`<span>`.
- Any ARIA role promises its full keyboard model. Every interactive element has an accessible name.

## Structure

- One visible `<main id="main">`; `<header>`, `<nav>`, `<aside>`, `<footer>` landmarks. Same-type landmarks get labels (`<nav aria-label="Primary">`).
- Headings describe sections and form a coherent outline; pick level by structure, style with CSS.
- `<title>` most specific first: `Billing · Settings · Acme` (2.4.2).
- Repeated chrome before `<main>`: a "Skip to content" link is the first focusable element, hidden off-screen until `:focus`.

## Focus

- Style `:focus-visible`, not `:focus`. Prefer the browser ring: `:focus-visible { outline-offset: 2px; }`.
- Custom ring: `outline: 2px solid var(--focus-ring); outline-offset: 2px;` with an explicit color reaching 3:1 against every adjacent color it crosses (1.4.11), `currentColor` included.
- Never `outline: none` without a verified replacement. Preserve system colors in forced-colors mode.
- A focused element is never fully hidden behind sticky chrome (2.4.11): `scroll-padding-block-start`/`-end` on the scroller.
- `:focus-within` lights a wrapper (e.g. search box with an inner icon).

## Keyboard

- Every pointer interaction has a keyboard path. Escape closes overlays (last opened first); arrows move within composite widgets; Tab between widgets; Enter/Space activate buttons.
- `tabindex="0"` only for custom focusables, `-1` for programmatic focus. Never positive values.
- Tabs, menus, toolbars, radio groups: one Tab stop, roving tabindex (active `0`, others `-1`). Combobox keeps focus in the input with `aria-activedescendant`.
- Tabs: arrows wrap, Home/End jump. Menu button: Enter/Space/ArrowDown opens on first item, ArrowUp on last. Disclosure: `<button aria-expanded>`.

## Dialogs

- Prefer `<dialog>` with `showModal()`. Custom: `role="dialog"`, `aria-modal="true"`, `aria-labelledby`, `inert` on the background (dialog rendered outside it).
- On open focus the first focusable element; destructive confirmations focus the least destructive action. On close return focus to the trigger.

## Hit areas

- Minimum 24×24 CSS px (2.5.8 AA), or the spacing exception (20px targets need a 4px gap). Aim for 44×44px on touch, 40×40px on desktop where density permits.
- Keep the visual small, extend with a centered `::after` (e.g. 44×44px) on the `<button>` or wrapping `<label>`, never on `<input>`. Or use `min-width/min-height: 44px`.
- Extended hit areas never overlap; shrink to the largest non-colliding size. Anything that looks clickable is clickable across its whole extent.
- Decorative layers over controls (scrims, glows, sheens): `pointer-events: none` and `aria-hidden="true"`.
- Every drag has a single-pointer alternative (2.5.7); multipoint/path gestures too (2.5.1). `touch-action: none` only on the gesture surface.

## Disabled

- Native `disabled` when genuinely unavailable. `aria-disabled="true"` only when it must stay focusable; style it explicitly. Never both.
- Never a tooltip on a natively disabled control; put the reason in visible text beside it.

## Forms

- Every control has `<label for>` or a wrapping `<label>`; a placeholder is never a label. No dead zone between a checkbox and its text.
- Required: native `required` + visible indicator explained once ("* required").
- `autocomplete` on user fields (1.3.5): `name`, `email`, `tel`, `street-address`, `postal-code`, `cc-number`, `username`, `current-password`, `new-password`, `one-time-code`. Plus a descriptive `name`.
- Types: `email`/`url`/`tel`; OTP, PIN, card `type="text" inputmode="numeric"`; money `inputmode="decimal"`; true quantity `type="number"`. `spellcheck="false"` on emails, codes, usernames. Never block paste.
- Validate on submit; never disable submit until valid (except a type-to-confirm destructive dialog). `novalidate` when rendering own errors.
- Errors: `aria-invalid="true"`, `aria-describedby` → inline error beside the field with icon or text, never a red border alone. Focus the first invalid field.
- Pending submit: spinner beside the original label, `aria-disabled="true"`.

## Names and images

- Icon-only buttons: `aria-label`, icon `aria-hidden="true"`. Visible label text appears in the accessible name (2.5.3).
- `aria-hidden` never on or above a focusable element.
- Alt: decorative `alt=""`; informative describes meaning; functional describes the action; never omit `alt`.
- SVG: decorative `aria-hidden="true"`; meaningful `role="img"` + `aria-label`.
- Visually hidden text: `.sr-only` pattern (1px box, `clip-path: inset(50%)`), never `display: none`.

## Color and contrast

| Criterion | Applies to | Minimum |
| --- | --- | --- |
| 1.4.3 AA | Text | 4.5:1 |
| 1.4.3 AA | Large text (≥`24px` or `18.67px` bold) | 3:1 |
| 1.4.11 AA | UI boundaries, states, meaningful graphics | 3:1 |

Status pairs color with an icon, text or underline (1.4.1). Inactive controls and logos are exempt.

## Announcements

- Field errors: `aria-describedby`. Toasts, "Saved", result counts: `role="status"`, rendered empty before its text updates. Urgent untied errors only: `role="alert"`.
- Never move focus to a toast.

## Motion and timing

- Movement, scale, blur inside `@media (prefers-reduced-motion: no-preference)`; reduce to opacity cross-fades. Kill parallax and autoplay; carousels start paused. Spinners, instant state changes, brief press scale stay.
- Moving content >5s, or any auto-updating content, needs a visible pause control (2.2.2); looping video too.
- Toasts with an action or error stay until dismissed; timed toasts ≥5s, paused on hover/focus. Never critical info only in a timed element.
- Never autoplay with sound; always render media controls.

## Zoom and reflow

- Text survives 200% (1.4.4); reflow at 320px width with no horizontal scroll (1.4.10), except tables, maps, code scrolling in their own container.
- Text containers use `min-height`, not `height`. Media queries in `rem`/`em`. Never `maximum-scale=1` or `user-scalable=no`.
