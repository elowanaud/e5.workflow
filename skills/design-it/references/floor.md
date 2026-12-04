# Floor

The minimum bar every variant clears before it is shown to the user; any failed item blocks the variant. An item you could not check is reported as not verified.

## Rules

- The floor is identical across all variants. It is not an axis and never trades against one.
- A failed item is a blocker on sight, never averaged down because the surface is minor.
- A deliberate choice you merely disagree with (density, radius, voice) is not a floor failure. Only the items below are.
- Where a direction can only work by breaking the floor, say so and drop the direction.
- Check every state the variant has: default, empty, loading, error, narrow width.
- Level 1 checks the Layout items. Level 2 adds Accessibility, Typography and Color. Level 3 checks everything.
- A check you could not run is reported as not verified, never as passed.

## Checklist

Accessibility (guidelines/accessibility.md):
- [ ] Every interactive control has an accessible name.
- [ ] Every keyboard-reachable control has a visible focus indicator with at least 3:1 contrast against what surrounds it.
- [ ] Keyboard reaches every control and path a pointer does.

Motion (guidelines/motion.md):
- [ ] Motion and auto-playing content respect `prefers-reduced-motion`.
- [ ] No state change is carried by motion alone; a color, icon or label remains when the animation does not run.

Layout (guidelines/layout.md):
- [ ] Nothing clips, overlaps, overflows its container or becomes unreachable, at any width the toggle offers, at 320px width or at 200% zoom. A 640px-wide viewport checks reflow; when you cannot zoom text itself, report text zoom as not verified.
- [ ] Nothing hides past a scroll edge or behind a disclosure without a visible cue.

Typography (guidelines/typography.md):
- [ ] Truncated content has a way to reach the full value.

Color (guidelines/colors.md):
- [ ] Body and control text, placeholders included, pass their required contrast ratio on the rendered pair.
- [ ] Control boundaries that identify an enabled control (an input's border) reach 3:1 against the surface. Disabled controls are exempt.
- [ ] No state or meaning is carried by color alone.
- [ ] No semantic color is used against its meaning, such as the danger hue on a non-destructive action.

Writing (guidelines/writing.md):
- [ ] Every error names a way to recover.
- [ ] Every destructive action has a confirmation, an undo or a distinct treatment.
