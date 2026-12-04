# Rounds

How the three variants of a round differ, and how the user's feedback becomes the next round.

## Different answers, not different tints

Pick **one primary axis** per round and give A, B and C each a different position on it. Secondary choices follow from that position and do not vary on their own: a dense variant may need a smaller type step, and that is coherence, not a second axis.

| Axis | What varies | Guidelines |
| --- | --- | --- |
| Structure | Grouping, order, column count, navigation pattern, what collapses | `layout.md` |
| Density | Spacing steps, how much fits | `layout.md` |
| Emphasis | Where filled colour goes, what recedes | `colors.md` |
| Type | Scale steps, weight contrast, measure | `typography.md` |
| Voice | Labels, tone, how much copy | `writing.md` |
| States | How empty, loading, error and long content are handled | `craft.md`, `writing.md` |
| Motion | What moves, and how, on enter, exit and change | `motion.md` |

Each level draws on some axes:

- **Level 1**: structure only.
- **Level 2**: structure inside the regions, density, emphasis, type, and direction in free mode.
- **Level 3**: states, voice, motion.

Before writing code, write the set down: a letter, a short name that says what the direction is (`A · Quiet`, `B · Dense`, `C · Editorial`) and its position on the axis. The set is ready when no two variants share a position and you can state each one's position in a phrase. Each variant's note also carries what `harness.md` asks of it: the researched product, the role drawn, and any new component, adapted component or rounded value.

## Real content

Use product-shaped copy, plausible names and numbers, and the number of items the page will really carry, including one long value. Lorem ipsum and three rows make every structure look good.

## Turning feedback into the next round

- **Pick** ("B"): B becomes the base. Take the next three positions close to B, on the same axis if it is still open, otherwise on the next open axis of the level.
- **Mix** ("B with A's header"): build the base from the parts named, then vary only what the user did not settle.
- **Comment on a zone** ("B, the top card is too busy"): apply the comment to B's base. The three variants are three answers to the comment in that zone, with the rest held identical, so the difference is easy to see.
- **Several at once**: apply them all to the base, then vary what is still open.
- **About the presentation** ("one state at a time, not stacked"): show the same three positions again in the asked presentation, as the next round, and say nothing else changed.

When feedback conflicts with the floor or the ground sheet, such as a new colour, a contrast that fails or a hidden error, say so in one line and build the nearest version that respects both.

Never re-propose a direction the user rejected, unless they ask for it.
