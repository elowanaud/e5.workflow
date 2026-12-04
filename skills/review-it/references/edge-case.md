# Edge case

## Scope

Edge-case asks one question: does the logic hold? It owns every incorrect behaviour on a reachable path, the happy path and explicit requirements of the intent included (behaviour the changed docs describe as deliberate is not a bug), and above all correctness at the boundaries: null, empty, huge, unicode, negative and boundary values; concurrency and races; double submit; retries and idempotency; partial failure; timeouts and network loss; time zones, DST and dates; pagination ends; permissions changing mid-flow; stale data; migrations on existing data; error-path handling.

Not edge-case, leave to the sibling category:
- **security**: whether input can be abused. Injection, auth bypass, IDOR, exploitable input of any kind goes to security, even when it is also an odd value.
- **ux**: whether the person gets through it well. A correct but unexplained error is ux; an error path that corrupts state is edge-case.
- **ui**, **accessibility**: how it looks and whether everyone can operate it.
- **performance**: speed and scale. A list that is slow at 10,000 items is performance; one that drops the last item at a page boundary is edge-case.
- **refactor**: structure and readability. **tests**: missing coverage, unless the gap hides a real bug you can name.

Find bugs by reading, not by speculating. Every finding names the input or sequence of events and the wrong result it produces.

## Code checklist

### Values
- Null and undefined: non-null assertions or unchecked access on values that can be absent (optional relations, missing config, empty query results, `find` returning nothing).
- Optional chaining or defaults that hide a value that must exist, turning a bug into silent wrong output.
- Empty: empty string, empty array, empty object, zero rows; `arr[0]`, `max()` of nothing, division by a count of zero.
- Boundaries: off-by-one in loops, slices and ranges; inclusive vs exclusive limits; `<` vs `<=` on quotas and expiry.
- Numbers: negative quantities or amounts, zero, floating-point money, integer overflow, `NaN` from parsing, string vs number comparison.
- Strings: whitespace-only, leading or trailing spaces, case sensitivity in comparisons and uniqueness, unicode normalization, emoji and multi-byte length vs byte limits, truncation splitting a character.
- Huge inputs: very long strings, large files, deep nesting, arrays above an implicit limit.
- Enums and status: unhandled branches, a `default` that silently no-ops, new enum values not handled by existing switches, impossible state combinations the types allow.

### Concurrency and repetition
- Check-then-act on shared state (read balance, then write) without a lock, transaction or atomic update.
- Multi-write operations with no transaction: a failure between writes leaves inconsistent data.
- Double submit: two clicks or two tabs create duplicates; no unique constraint or idempotency key backs it.
- Retries: webhooks, queue jobs and client retries re-run side effects (email, charge, increment) with no dedup.
- Out-of-order responses: a slow earlier request overwrites a newer result; no cancellation or sequence check.
- Async hazards: unawaited promises, fire-and-forget work whose failure is lost, listeners or timers never cleaned up, stale closures.

### Failure paths
- Partial failure in batches or loops: one item fails, the rest are committed or lost with no record of which.
- Swallowed errors: empty catch, log-and-continue on a critical path, returning a default that looks like success.
- Timeouts and network loss: no timeout on external calls, no handling when the call times out after the remote side succeeded.
- External services returning unexpected shapes, empty bodies, rate limits or 5xx.
- Cleanup on error: locks, temp files, reserved stock or pending records left behind.

### Time and data over time
- Time zones: dates stored or compared in local time, "today" computed on the server for a user elsewhere, date-only values shifted by UTC conversion.
- DST: days of 23 or 25 hours, schedules at a skipped or repeated hour, durations computed from wall-clock time.
- Calendar: month ends, Feb 29, year boundaries, week start, expiry at midnight.
- Pagination: last page, empty page, items inserted or deleted between pages (offset skips or repeats), cursor on a non-unique sort key.
- Stale data: acting on a record another user or process changed or deleted; cached permissions or prices used after they changed.
- Permissions changing mid-flow: role revoked, membership removed or plan downgraded between page load and submit.
- Migrations: new non-null columns on existing rows, backfills on large or dirty data, renamed values still in old rows, code deployed before or after the migration runs.

## Severity

- **Critical**: data loss, corruption, money or irreversible side effects going wrong on a reachable path. Example: a retried payment webhook charges the customer twice because the handler has no idempotency check.
- **High**: wrong results or broken state on a realistic path, without permanent damage. Example: a double-click on "Create invoice" creates two invoices with consecutive numbers.
- **Medium**: wrong behaviour on a rare but reachable path, or a failure that is visible and recoverable. Example: the last item of a paginated list is skipped when the total is an exact multiple of the page size.
- **Low**: minor incorrectness with negligible impact. Example: a "3 days ago" label shows "2 days ago" for an hour around a DST change.

## False positives

Do not report:
- Values the types, schema validation, database constraints or upstream callers already rule out; trace the path upstream, as far as needed, before claiming a null or out-of-range value can arrive.
- Cases the framework or library already handles (ORM transactions wrapping the request, built-in request dedup, validated route params).
- Purely hypothetical inputs no caller can produce, or sequences that require a broken invariant elsewhere.
- Missing handling in internal scripts or one-off tooling where failure is visible and harmless.
- Exploitable input (injection, tampering, privilege bypass): that is security.
- Slowness at scale with correct output: that is performance.
- Style or structure concerns with no wrong result: that is refactor.
