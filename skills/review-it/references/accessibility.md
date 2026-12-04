# Accessibility

## Scope

Whether everyone can perceive and operate the interface, judged against WCAG 2.2 Level A and AA: keyboard and focus, semantics and ARIA, accessible names, forms, screen-reader announcements, hit areas, color as the only cue, contrast that fails WCAG, motion, timing, zoom and reflow.

Cite the WCAG criterion number, or name the concrete task an assistive-technology user cannot complete. AAA criteria, APG conventions, heading-outline style (one `<h1>`, no skipped levels) and the 44px/40px target sizes are recommendations, never above Medium.

Not this category:
- **ui**: visual craft, tokens, spacing, typography polish, and contrast pairs that pass WCAG but drift from the system.
- **ux**: flows, empty/loading/error states as behavior, copy quality. Wording of labels, errors and alt text belongs to ux; their presence and wiring belong here.
- **performance**, **refactor**, **security**, **edge-case**, **tests**: never here.

## Code checklist

**Semantics and names**
- `<div onClick>` / `<span onClick>` instead of `<button>`, or `<a href>` when it navigates. A "button" that navigates should be a link (Cmd/Ctrl/middle-click must work).
- `role="button"`, `role="tab"` or other interactive roles without `tabindex="0"` and the full key handling; `role="menu"` on site navigation.
- Icon-only button with no `aria-label`; the icon itself not `aria-hidden="true"`.
- `aria-label` that omits the visible label text (2.5.3): visible "Send", name "Submit message".
- `aria-label` on a plain `div`/`span`; `aria-labelledby`/`aria-describedby` pointing at a missing id; redundant `<button role="button">`.
- `aria-hidden="true"` on or above a focusable element.
- `<img>` with no `alt` (screen readers read the file name); decorative images without `alt=""`; functional images described by appearance ("magnifying glass") instead of action ("Search").
- Meaningful inline SVG without `role="img"` + name; decorative SVG not `aria-hidden`.
- Multiple `<nav>`/landmarks of the same type without distinguishing labels; no `<main>`; no skip link when repeated chrome precedes main content.
- Headings chosen by size instead of level; `<title>` not updated per view (2.4.2).
- Video without captions (1.2.2), audio without transcript (1.2.1), autoplay with sound (1.4.2).

**Keyboard and focus**
- `outline: none` / `outline-none` / `focus:outline-none` with no visible `:focus-visible` replacement (2.4.7).
- Custom focus ring under 3:1 against adjacent colors (1.4.11); `forced-color-adjust: none` hiding the ring in forced-colors mode.
- Positive `tabindex`; `tabindex="0"` on natively focusable elements.
- Pointer-only interactions: hover-only menus, click handlers with no key path, drag with no single-pointer alternative (2.5.7), swipe/pinch with no alternative (2.5.1).
- Composite widgets (tabs, menus, toolbars, radio groups, listbox) not using roving tabindex or arrow keys; combobox not using `aria-activedescendant`.
- Overlays: no focus move on open, no return to the trigger on close, Escape not closing, background not `inert` (or not using `<dialog>` + `showModal()`), missing `role="dialog"`, `aria-modal`, accessible name.
- Destructive confirmations focusing the destructive action first.
- Client-side route change without `document.title` update and focus moved to the new `<h1>` or `<main>`.
- Focused element fully hidden under a sticky header, footer or banner (2.4.11); no `scroll-padding-block-start`/`-end`.
- Tooltip on a natively `disabled` control (never reachable by keyboard or touch).
- Both `disabled` and `aria-disabled` on one element; `aria-disabled` without blocking activation in code.

**Forms**
- Input without `<label for>` or wrapping `<label>`; placeholder used as label; dead zone between a checkbox and its text.
- Fields about the user missing `autocomplete` tokens (1.3.5): `email`, `name`, `tel`, `street-address`, `postal-code`, `cc-number`, `username`, `current-password`, `new-password`, `one-time-code`.
- Wrong `type`/`inputmode` (OTP and card numbers: `type="text" inputmode="numeric"`).
- Paste blocked; characters filtered while typing.
- Submit disabled until valid (`disabled={!isValid}`) instead of validating on submit.
- Errors without `aria-invalid="true"` + `aria-describedby` to inline text; red border as the only error cue; focus not moved to the first invalid field on submit; custom errors without `novalidate`.
- Pending submit using native `disabled` (drops focus to `<body>`) instead of `aria-disabled` + ignored repeat clicks; bare spinner replacing the button label.
- Re-render or hydration resetting a typed value or stealing focus.

**Announcements**
- Live region mounted together with its text (`{msg && <div role="status">}`): render the empty region first, then update.
- `role="alert"` / `aria-live="assertive"` on success toasts or non-urgent updates; `role="status"` is the default.
- Async results, result counts, "Saved" with no announcement; loading regions without `aria-busy`.
- Focus moved to a toast.
- Content hidden with `display: none` when it should be visually hidden only (`sr-only`).

**Perception, motion, zoom, targets**
- Status or meaning carried by color alone (1.4.1).
- Contrast below 4.5:1 for text, 3:1 for large text (`24px`, or `18.67px` bold), 3:1 for input borders, focus rings, icons and meaningful graphics (1.4.3, 1.4.11). Measure against the actual rendered background, in every theme, including translucent surfaces and text over images. Disabled controls and logos are exempt.
- Movement, scale, blur, parallax not gated by `prefers-reduced-motion` (`motion-safe:`, `MotionConfig reducedMotion="user"`, `useReducedMotion()`); under reduced motion, cross-fade instead.
- Auto-moving or auto-updating content lasting over 5s without pause (2.2.2); auto-dismissing toasts carrying an action or error; timed toasts under 5s or not paused on hover/focus.
- `maximum-scale=1` or `user-scalable=no` in the viewport meta.
- Text clipped at 200% text resize (1.4.4) or horizontal scrolling at 320px width (1.4.10); fixed `height` on text containers.
- Targets under 24x24px without enough spacing (2.5.8: a 24px circle on each target must not intersect another); extended hit areas overlapping; decorative overlays (glow, scrim, full-bleed `::after`) without `pointer-events: none` swallowing clicks.

## Severity

A checklist match is a lead. Report it only with the concrete failure: what a keyboard, screen-reader or low-vision user cannot do, or the WCAG criterion the rendered result fails.

- **Critical**: a core task is impossible for a group of users. Example: the checkout "Pay" control is a `<div onClick>`, so keyboard and screen-reader users cannot complete payment.
- **High**: a WCAG A/AA failure that blocks or hides something, or a systemic failure. Example: `outline-none` on the shared `Button` with no replacement removes visible focus app-wide (2.4.7); a modal that does not trap or return focus.
- **Medium**: an interaction made meaningfully harder, or a recommendation-level issue with clear impact. Example: form errors render inline but lack `aria-describedby`, so screen readers announce the field without the error.
- **Low**: isolated polish or AAA/APG convention. Example: a heading level skipped in a settings panel; an icon button at 32px where 44px is achievable.

## False positives

- AAA criteria, APG preferences and the 44px/40px target guideline reported as High.
- Undersized targets that meet a 2.5.8 exception (spacing, inline in text, equivalent control elsewhere, user-agent default, essential).
- Contrast "failures" on disabled controls, logos, or measured against the wrong background.
- Native elements and established accessible primitives (Radix, React Aria, Headless UI, native `<dialog>`) assumed broken without evidence in the diff.
- Opacity fades, spinners, color changes and brief press feedback outside a reduced-motion gate: allowed.
- A destructive confirmation keeping its button disabled until the stated requirement (typing the name) is met.
- Visual taste or token drift on a passing contrast pair: report under ui.
- Wording of labels, errors or alt text: report under ux, unless the name is missing or omits the visible label.
- Untouched pre-existing issues outside the changed area.
