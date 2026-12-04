# Motion

Decides whether an element moves and with which exact duration, easing, scale and distance.

## In an existing codebase

The project's existing motion library, tokens, durations and curves win; match its motion language wherever no rule here gives a value. These rules decide only how they are used, never introduce a new value. A project that presses to `0.95` everywhere keeps it. The same detail done two ways is the thing to fix.

## Less motion, exact values

- First ask whether to animate at all; often no. Animate only where the request asks or a rule here calls for it.
- Exact: press scale `0.96`, icon cross-fade values, stagger `100ms`, spring bounce `0`.
- Starting points (desktop web, adjust by eye for size and travel): the duration, scale and distance tables. Full-screen mobile transitions run longer and travel farther.
- Every animated state change also leaves a static cue (color, icon, label). Motion is never the only feedback.

## Frequency decides whether it moves

- Keystrokes, row hovers, content behind a tab: instant, or `≤150ms` on `opacity`/`background-color` (e.g. `background-color 100ms ease-out`). A tab indicator may still travel.
- Menus opened many times a day (context menu, command menu) open instantly and animate only on close (`opacity` + `scale: 0.99`, `150ms ease-out`).
- Reserve expressive motion for infrequent moments: first load, success, empty state.

## Transitions, not keyframes, for interactive state

- Hover, toggle, open/close: CSS `transition` (retargets and reverses mid-flight).
- Keyframes only for sequences that run once (enters, loading). Never `animation:` on `:hover` or a toggled class.

## Duration follows size

| Element | Enter |
| --- | --- |
| Tooltips, small elements | `150ms` |
| Dropdowns, menus | `250ms` |
| Modals, drawers, panels | `350ms`–`450ms` |

Exit runs shorter than enter: a `250ms` dropdown closes in `150ms`.

## Easing

- Enters, exits, state changes: `ease-out`. Loops and loading indicators: `linear`.
- Physical motion (sheet opening, shape morph, drag settle, slider thumb): spring. In CSS, stand in with `cubic-bezier(0.2, 0, 0, 1)` at the same duration.
- Color or opacity changes never take a spring.
- With a motion library: `{ type: "spring", duration: 0.3, bounce: 0 }`; bounce always `0`. `0.3` small swaps, `0.4` tab indicator, `0.45` drawer.

## Scale

- Tooltip/dropdown enters from `0.96` or `0.97`. Modal/panel from `0.98` or `0.99`, never below `0.98`. Modal/panel exits to `0.99`.
- `transform-origin` toward the trigger, never default center (e.g. `top left` for a menu below a button's left edge). Corner badges scale from their corner. A screen-centered dialog keeps center.

## Distance

| Movement | Distance |
| --- | --- |
| Text swap | `4px` |
| Page transition | `8px` |
| Dropdowns, tooltips, most elements | `8px`–`32px` |
| Sheets, side panels | up to `70%` of own width/height |

Dropdowns move away from the trigger; panels enter from the side they were opened from; a tab indicator travels between the two tabs.

## Press

```css
.button { transition: scale 150ms ease-out; }
.button:not(:disabled):active { scale: 0.96; }
```

Disabled never scales. `:enabled` never matches a link, so use `:not(:disabled)`. Allow an opt-out where press motion would distract.

## Staggered entrance (infrequent only)

- Split into semantic chunks (title, description, actions), `100ms` apart; short display headline may split by word, `80ms` apart.
- Each: `opacity` 0, `filter: blur(4px)`, `translateY(12px)` → rest, `300ms ease-out`.
- Hidden state lives in the `from` keyframe with `animation-fill-mode: both`, never `opacity: 0` in a base rule. Never stagger routine interactions.

## Exits

- Opacity, `blur(4px)`, fixed `translateY(-12px)`, `150ms ease-out`; never the full container height, never same duration/distance as the enter.
- Slide fully out (`200ms`) only where the destination carries meaning (drawer closing). Remove instantly where motion adds nothing.

## Entering from display: none

Use `@starting-style` plus `transition-behavior: allow-discrete` on `opacity, display, overlay` (add `translate` under no-preference). Open state's duration applies on enter (`250ms`), closed state's on exit (`150ms`).

## Icon cross-fade (infrequent swaps only)

- Play/pause, copy/copied, like/liked, loading/success, selection toolbars. Not tab/nav icon swaps, hover-revealed row actions, decorative icons.
- Scale `0.25`→`1`, opacity `0`→`1`, blur `4px`→`0px`. CSS: keep both icons in one grid cell (`grid-area: 1/1`), `300ms cubic-bezier(0.2, 0, 0, 1)`. Library: the `0.3` spring.
- Wrapper `inline-flex` (transforms do nothing on inline boxes). Default state never animates on first render.

## Animated height

Animate the outer element to a measured inner wrapper's height (never `height: auto`). Give the first state a fixed height. Skip where content changes every keystroke.

## Snapping drag

No momentum; constraints at the outermost snap points; elastic `0.05`; on release spring to the nearest point; commit threshold is half the distance. Reveal actions one threshold at a time; hidden actions are `inert`.

## Reduced motion

- Movement, blur and entrance/exit scale only under `@media (prefers-reduced-motion: no-preference)`; under reduce, replace with an opacity cross-fade, never instant removal. Press scale stays.

## Performance

- Name properties (`transition-property: scale, opacity`); never `all`.
- Animate `transform`, `opacity`, `filter`, `clip-path`. Measured height is the one layout property worth animating.
- `will-change` only after seeing a first-frame stutter or `1px`–`2px` jump; name the property; never `all`.
- Theme switch: disable all transitions for the swap (`*{transition:none !important}`), force a style flush, remove after the next frame.
