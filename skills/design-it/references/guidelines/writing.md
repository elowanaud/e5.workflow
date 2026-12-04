# Writing

Rules for interface copy in a design: labels, buttons, errors, empty states, confirmations and status text.

## In an existing codebase

Match the product's existing voice. Read the copy around the screen first (locale files, components) and list the noun for each object, the verb for each action and the case per element type. New copy uses those terms; never invent a new voice or a synonym. A deliberate brand voice is not a defect.

## One voice, one vocabulary

- If it's "Archive" in the menu, it isn't "Move to storage" in the toast.
- One vocabulary per flow: "Get started" to enter, either "Continue" or "Next" to advance, "Done" to finish.

| Context | Tone |
| --- | --- |
| Success, onboarding, empty states | Warm, can be light |
| Routine actions, settings | Neutral, minimal |
| Errors, destructive confirmations | Calm, plain, zero playfulness |
| Data loss, security | Serious, explicit |

## Address the reader

- Instructional copy says "you", never "the user". In errors, avoid "we": "Unable to load content. Check your connection and try again."
- Possessives sparingly: "Favorites" over "Your favorites". Never mix "My account" with "Your settings" in one flow.

## Plain words

- Words a tired reader gets on the first pass; delete every word that does no work.
- No idioms, colloquialisms or humor that won't translate. Skip unnecessary gender.
- "tap" on touch, "click" with a pointer, "select" when both are possible.
- Cut "Please" in routine instructions and "successfully" everywhere.

## Whole strings

Never assemble a sentence from fragments around a variable; word order changes per language. Use plural forms per locale, not `"s"` suffixes. Format numbers, dates, currencies and lists in the locale's format (`Intl`), never by hand.

## Buttons

- Start with a verb naming the action: "Send", "Save draft", "Delete project". Never "OK!", "Let's go!", "Yes", "No".
- Icon-only button names name the action ("Delete project", "Close dialog"), never the glyph ("Trash icon", "X").

## Links

- Text makes sense out of context: "Read the billing docs", never "Click here".
- Suffix every "Learn more": "Learn more about exports".

## Capitalization

One policy per element type, applied everywhere. Sentence case by default. Never "Save Changes" beside "Discard changes".

## Settings

- Label toggles for the ON state: "Send read receipts", never "Don't send read receipts" (no `Don't`, `Disable`, `Hide`).
- Link straight to a referenced setting ("Notification settings"), not a path ("Settings > Notifications > Email").

## Errors

Beside the field that failed, as an instruction:

| Bad | Good |
| --- | --- |
| That password is too short | Choose a password with at least 8 characters |
| Invalid date | Enter a date as DD/MM/YYYY |
| Oops! Something went wrong. | Unable to save. Check your connection and try again. |

- No blame, no "oops", no exclamation marks. Phrase positively: "Use at least 8 characters".
- Show a known requirement as helper text before input, not only in the error.

## Undo vs confirmation

- Reversible, frequent (archive, move, trash): act at once, offer undo: toast "Project archived" + `Undo`.
- Confirm when irreversible, affecting other people or destroying many items:
  - Title names action + object: "Delete 'Q3 report'?", never "Are you sure?".
  - Body says what is lost, with counts: "This permanently deletes the report and its 4 comments."
  - Buttons verb + object: `Delete report`, `Cancel`.
  - Many items: "Delete 12 files?" / "You can't undo this." / `Delete 12 files`.
  - Affects others: name who: "The 8 members of Design lose access."
  - Account, workspace, repository: "Type 'acme-web' to confirm"; button disabled until it matches.

## Empty states

- Say what this place is and how to fill it, with one clear next action: "No projects yet" / "Projects keep your tasks and files together." / `Create a project`. Never a bare "No results."
- Filtered: name the query and offer an exit: "No results for 'quarterly'. Clear filters".
- Never park persistent information in an empty state.

## Status copy

| State | Pattern | Example |
| --- | --- | --- |
| In progress | `-ing` verb + object | "Saving changes…" |
| Done | Object + past tense | "Changes saved", "Invite sent to sam@example.com" |
| Failed | What didn't happen + next step | "Changes not saved. Check your connection and try again." |
| Unavailable | Why + what unlocks it, beside the control | "Add a payment method to publish" |
| Partial | Counts for both outcomes | "9 of 12 files uploaded. Retry 3 failed files" |

Keep in-progress and done strings parallel.

## Placeholders

A realistic example in the accepted format (`name@example.com`, `DD/MM/YYYY`), never an instruction and never a label.
