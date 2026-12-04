# UX

## Scope

UX asks one question: does the person get through the task well? Review flows, friction, the states a screen can be in (empty, loading, error, success, partial, disabled), feedback after every action, destructive-action safeguards, the messages the user reads (including API error messages surfaced to them), copy and microcopy, navigation and discoverability.

Not UX, leave to the sibling category:
- **edge-case**: whether the logic holds under unusual input or state. A double submit that creates two orders is edge-case; a button that gives no sign it was pressed is UX.
- **security**: whether it can be abused. An error message that leaks a stack trace or confirms an email exists is security.
- **ui**: how it looks: spacing, color, radius, typography, visual polish.
- **accessibility**: keyboard, focus, screen-reader names, ARIA, contrast, motion preferences.
- **performance**: actual speed. A slow query is performance; a slow action with no progress indicator is UX.
- **refactor**, **tests**: code structure and test coverage.

Before judging, inventory locally: the affected flow, its locale keys or string sources, and the nearest comparable screen (its nouns, verbs, empty, loading and error states, toasts and dialogs). Widen the search only when a specific finding depends on a product-wide convention. Judge against the product's own conventions, not your taste.

## Code checklist

### States
- Every data-backed view renders loading, empty, error and success. Look for a fetch whose result is mapped without a branch for "no items" or "failed".
- Loading keeps the layout stable and says what is loading; a blank region or a frozen screen during a request is a finding.
- An empty state says what this place is and offers one next action ("No projects yet" plus "Create a project"), never a bare "No results".
- A filtered or searched empty state names the query and offers a way out ("No results for 'q3'. Clear filters").
- Partial outcomes report both counts and a retry for the failed part ("9 of 12 files uploaded. Retry 3 failed").
- Disabled controls say why and what unlocks them, beside the control ("Add a payment method to publish").
- Persistent information is never parked in an empty state; it disappears once content exists.

### Feedback
- Every action that writes produces visible feedback: pending state on the trigger, then a success or failure message.
- The trigger is disabled or shows progress while the request is in flight; otherwise the user clicks again.
- Success copy is object plus past tense ("Changes saved"), parallel to the in-progress copy ("Saving changes…").
- Optimistic updates roll back visibly on failure and tell the user what was reverted.
- Background or long-running work shows progress or a way to find the result later.
- Form input survives a failed submit; an error that wipes what the user typed is a finding.

### Errors the user sees
- Each error says what failed and how to fix it, next to where it broke: the field for validation, the action for a request failure.
- No "Oops", "Something went wrong", "Invalid input", exclamation marks or blame.
- API errors surfaced to the user are mapped to human messages; raw codes, exception text or English-only server strings shown in a localized UI are findings.
- A changed API error code or message is checked against every client that displays it.
- Known constraints (format, length, allowed values) appear as helper text before input, not only after failure.
- Errors have a recovery path: retry, edit, contact, or a link to the setting that fixes it.

### Destructive actions
- Reversible, frequent actions act at once and offer undo ("Project archived. Undo").
- Irreversible, bulk or shared-impact actions confirm first. The title names the action and the object ("Delete 'Q3 report'?"), the body states what is lost with counts, the buttons are verb plus object (`Delete report` / `Cancel`), never `Yes` / `No` or "Are you sure?".
- High-stakes deletions (account, workspace, repository) require typing the object's name.
- The safe option is the default focus; a destructive action is never one stray click or keypress away.

### Flows and navigation
- The happy path has no dead end: after success the user lands somewhere useful.
- Leaving a flow with unsaved changes warns or preserves the draft.
- Multi-step flows show position, allow going back without losing data, and use one vocabulary ("Continue" or "Next", not both).
- A new feature is reachable from where users would look for it; an orphan route with no entry point is a finding.
- Redirects after login, permission loss or session expiry return the user to where they were.
- Deep links and refresh restore the same state (tab, filter, step) where users expect it.

### Copy
- Terms match the inventory: one object, one name ("Archive" in the menu is not "Move to storage" in the toast).
- Buttons start with a verb naming the action; links name their destination, never "Click here".
- Toggles describe the ON state ("Send read receipts", not "Don't send read receipts").
- Sentences are built whole with placeholders and real plural rules, never `"You have " + n + " item" + (n === 1 ? "" : "s")`.
- Dates, numbers and currency are formatted for the user's locale, not hand-built.
- One capitalization policy per element type; no "successfully", no routine "Please".

## Severity

- **Critical**: the user loses data or takes an irreversible action without meaning to, or cannot complete a core task. Example: "Delete workspace" fires on a single click with no confirmation and no undo.
- **High**: the user is blocked, misled or left without a way forward on a common path. Example: a failed payment shows "Error 422" with no explanation and clears the card form.
- **Medium**: friction or confusion that costs time but has a workaround. Example: an empty project list shows a blank panel with no "Create a project" action.
- **Low**: copy or consistency polish with limited task impact. Example: the toast says "Item removed successfully!" where the menu says "Archive".

## False positives

Do not report:
- States that cannot occur: an empty state for a list the backend guarantees is never empty, a loading state for synchronous local data.
- States already handled by a shared wrapper, layout, error boundary or data-fetching component one level up; check callers before reporting.
- Copy that follows the product's established voice or glossary, even if you would word it differently.
- Developer-facing messages: logs, admin-only debug output, CLI internals, API responses no client displays.
- Missing confirmation on actions that are trivially reversible or have undo.
- Visual polish (ui), keyboard or screen-reader issues (accessibility), and pure speed (performance).
- Hypothetical flows the change does not touch.
