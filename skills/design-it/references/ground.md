# Learn the ground

What every variant must stand on. Decide the mode first, then build the ground sheet.

## Pick the mode

- **Existing codebase**: the working directory has a front-end, meaning UI framework dependencies, style files, a components folder or tokens. The design must look as if it shipped with the product.
- **Free**: no front-end to read, such as a new product or an isolated page. The first visual round explores directions.

## Existing codebase: read before drawing

Read, in this order:

1. **Styling system**: Tailwind config or `@theme`, CSS custom properties, CSS modules, CSS-in-JS. Note how dark mode is switched (a class, an attribute or a media query), if there is one.
2. **Tokens with their resolved values**: semantic colours (light and dark), spacing scale, radius, type scale, font families and how they load, shadows, borders, durations and easings, breakpoints.
3. **Components**: the project's own components folder and any UI kit it uses (shadcn, MUI, Radix, etc.). Note each one's variants, sizes and states, and for each call site the piece will reuse, its props, its className overrides and its path. Copy classes verbatim from source, never a summary. Note the icon set and the project's images (logo, favicon).
4. **The project's design docs**: `DESIGN.md`, `.interface-design/system.md`, Storybook stories, or any design reference it keeps. They record past decisions, so follow them.
5. **Where the piece renders**: the neighbouring pages and components, the density, the voice of the existing copy, which roles see which actions (the permission checks around each control), and, for each action the piece offers, its server-side preconditions and the responses it can return.

Write the **ground sheet** to `ground.md` in the run's temporary folder. It lists every token by name and resolved value, the fonts with how to load them, the components with their full source paths from the repository root, the dark-mode switch and the breakpoints. Every round copies its values from that sheet, never from memory.

## Existing codebase: the rules

- Never add a font, colour, spacing, radius, shadow, duration or any other value that is not on the sheet. The guidelines decide how existing tokens are used, never which new ones to create.
- When a guideline conflicts with a pattern the project already uses, such as a filled button on every row, follow the project and say so in the variant note. The floor (`floor.md`) is the exception: when anything from the project fails it (a component, a colour, an error message in the product's voice), the floor wins. Use the nearest existing token or pattern that passes, and list the change as adapted. An adaptation that applies to every control of a kind (a focus ring that fails 3:1) is listed once, as systemic, and does not stop those components counting as reused otherwise.
- A generated scale (Tailwind spacing, for example) counts only at the steps the project already uses. Any other step is a rounded value, listed as such.
- Reproduce an existing component by reading its source and its resolved styles: same structure, same variant and colour, same paddings, same radius, same states, as at the call site it comes from. Never "improve" it, because the variant has to show what the product really renders. When a variant deliberately changes one (a neutral button where the source is primary), name it adapted in the note.
- A component the design needs that does not exist yet may be created. Build it only from sheet tokens, and copy the patterns of the closest existing component: radius, border, padding rhythm, type steps, icon size. Label it **new** in the variant note.
- Before calling a component reused, compare it with its source call site. Any difference, however small, or a use for a different meaning than at its source, makes it adapted, listed once with what changed.
- From level 2, draw the scenario as one real role, named in the variant note, and show each control only to the roles the source shows it to.
- A wanted value with no token is rounded to the nearest token. A token swapped for another token is adapted, not rounded. List it as rounded in the variant note and in the hand-off. When the rounding would show (more than 2px, or a different colour step), say so in the variant note.
- Inspirations, from the research or from the user, shape structure and organisation only.
- Offer the light/dark toggle only when the project has a dark theme.

## Free mode

- The first round that carries visuals explores three clearly different directions. That is level 2 round 1, because level 1 is greyscale. Each direction is a small token set: palette, type pairing, spacing scale, radius, surfaces. Build each one with `guidelines/colors.md`, `guidelines/typography.md` and `guidelines/craft.md`.
- Inspirations the user gave steer these directions.
- Once the user picks a direction, its token set becomes the ground sheet. Later rounds stay within it unless the user asks to change it.
- With nothing to steer, start from neutral greys, one accent and the system font stack, and say so.
