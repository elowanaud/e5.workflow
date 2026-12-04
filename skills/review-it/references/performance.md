# Performance

Part of this guide is editorial judgement rather than a condensed source.

## Scope

Review the cost of the change under realistic load and data sizes: database work, algorithmic complexity, rendering, memory, I/O, caching, payloads and background jobs. Look for algorithmic and architectural wins, not micro-optimisations. A finding needs evidence: the line that does the work, and the data size or traffic that makes it expensive.

Belongs here:
- N+1 queries, missing indexes, unbounded queries, loops and lists.
- Work in hot paths and render loops, unnecessary re-renders, memory growth.
- Blocking I/O, missing or broken caching, oversized payloads and bundles, job fan-out.

Does NOT belong here:
- Exhaustion a malicious requester can trigger on purpose (oversized uploads, regex backtracking on input, missing rate limits, decompression bombs): **security**.
- Wrong results on empty or huge inputs, races, timeouts handled incorrectly: **edge-case**.
- Loading states, perceived latency in a flow: **ux**.
- Structure and duplication that cost nothing at runtime: **refactor**.
- Missing benchmarks or performance tests: **tests**.

## Code checklist

**Database and queries**
- Query or fetch per item inside a loop, a list-row render, a serializer or a computed property (N+1). Check whether the ORM eager-loads or batches.
- New `WHERE`, `ORDER BY` or `JOIN` columns on large tables with no matching index. Quote the migration or schema that proves the index is missing; without that evidence, do not report it.
- Queries without `LIMIT` or pagination on tables that grow with usage; offset pagination on deep pages of large tables.
- `SELECT *` or full object graphs loaded when a few columns or IDs suffice.
- Counting, filtering, sorting or aggregating in application code what the database can do.
- Many writes in a loop instead of a bulk insert or update; long transactions holding locks during network calls.
- A new connection or client per request where a pool exists.

**Algorithms and hot paths**
- Nested scans over the same collection, `find`, `filter` or `includes` inside a loop where a map or set lookup belongs (O(n²) on realistic sizes).
- Expensive work (parsing, regex compilation, serialization, crypto, sorting) repeated per request, per item or per frame when it could run once.
- Work added to middleware, request hooks, interceptors or startup that runs on every request although few need it.
- Logging or serializing large objects on hot paths.

**Rendering and front end**
- Components re-rendering on every parent update: new object, array or function props each render, context values rebuilt each render, state lifted too high.
- Derived data recomputed on each render without memoization where the input is large.
- Long lists rendered in full without virtualization or pagination.
- Effects that refetch on every render because of unstable dependencies; request waterfalls that could run in parallel or on the server.
- Heavy dependencies imported for trivial use, or imported eagerly on rarely visited routes; unoptimized images and fonts.
- Layout thrashing: reading layout then writing styles in a loop; animations on layout properties.

**Memory and resources**
- Caches, maps, listeners, subscriptions or timers that grow without bound or eviction, or are never removed on unmount or shutdown.
- Whole files, result sets or responses loaded into memory where streaming or cursors fit.
- Closures retaining large objects beyond their use.

**I/O and concurrency**
- Synchronous file, network or CPU-heavy work on an event loop or UI thread.
- Sequential awaits on independent calls that could run concurrently; unbounded concurrency where a limit is needed.
- External calls without timeouts on request paths.
- Slow work done inline in a request that belongs in a background job.

**Caching**
- Identical expensive reads repeated per request or render with stable data and no cache.
- New caches without invalidation on the writes that change their data, or keyed too broadly (stale data across users or tenants) or too narrowly (no hits).
- Cache stampede: many callers recomputing the same expired key at once.

**Payloads and jobs**
- Responses returning large nested objects or full collections to clients that use a few fields.
- Jobs enqueued per item where a batch job fits; jobs that enqueue more jobs without a bound; retries without backoff that multiply load.
- Scheduled jobs scanning whole tables each run instead of working incrementally.

## Severity

Growth counts as traced when the code shows an unbounded, user-driven collection (rows per user, uploads, events): High needs that. Critical needs the current size shown in the repository (seeds, migrations, docs, config). Otherwise cap at Medium and name the missing fact.

- **Critical**: the change will take down or freeze a production path at current data sizes. Example: a request handler adds an unindexed query on the events table, which the capacity doc in the repository puts at 50 million rows, so every request scans the table and the pool saturates within minutes.
- **High**: a user-facing path degrades sharply as data grows, or cost scales with usage. Example: the dashboard issues one query per project; an account with 400 projects waits seconds and the database load multiplies.
- **Medium**: noticeable waste on a moderately hot path, or a problem that bites at foreseeable growth. Example: a settings list without pagination is fine at 50 rows today but grows with each customer integration.
- **Low**: minor waste with bounded impact. Example: a static configuration file is re-parsed on each admin page load.

## False positives

Do not report:
- Micro-optimisations with no measurable impact at realistic data sizes (loop style, spread versus assign, a few extra allocations).
- Loops over collections that are small by construction (enum values, a fixed set of options, a page of 20 rows).
- Missing memoization on cheap computations or components that rarely re-render.
- Code on cold paths: one-off scripts, admin tools used rarely, startup work that runs once. Rarity lowers the severity; it does not dismiss work that grows faster than its batch (quadratic writes, full-table loads per item), which stays reportable at Low or above.
- Missing indexes you could not check against the migrations or schema.
- Patterns the project chose knowingly and documented, or that the framework already optimizes (automatic batching, query caching, compiler memoization).
- Attacker-driven exhaustion: route it to security.
