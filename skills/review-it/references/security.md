# Security

## Scope

Report what lets a lower-trust actor (anonymous user, other tenant, low-privilege role, attacker-controlled content, third-party input, compromised dependency) read, change, or execute something it should not, or exhaust a shared resource on purpose.

In scope: authentication, authorization, data isolation, injection, unsafe input/output handling, secrets, crypto, SSRF, files and paths, client-side attacks, supply chain, LLM delegation, and resource exhaustion driven by attacker-controlled input (unbounded size, count, depth, regex, fan-out, spend).

Not in scope, leave to the sibling category:
- Plain slowness, N+1 queries, missing cache without an attacker lever: **performance**.
- Missing validation that only crashes or corrupts the caller's own data, with no exploit: **edge-case**.
- Confusing error messages, missing confirmation without a trust impact: **ux**. Visual issues: **ui**. Screen-reader or keyboard issues: **accessibility**.
- Duplication, naming, structure: **refactor**. Missing security tests: **tests**, unless the gap hides a reachable vulnerability you can name.

## Code checklist

Trace every new or changed entry point (route, handler, job, webhook, CLI arg, message consumer, file import, model output) to the sinks it reaches.

**Authentication and authorization, IDOR**
- New endpoint, action, resolver, or job trigger with authentication but no authorization, or no check at all.
- Resource fetched by an id from the request without scoping to the caller (owner, tenant, role): `find(id)` instead of `where(owner=current).find(id)`.
- Check on the wrong resource, wrong permission, or only in the UI; a sibling path (bulk, export, import, batch, GraphQL field, admin API) reaching the same state with a weaker check.
- Mass assignment: request body sets `role`, `ownerId`, `tenantId`, `isAdmin`, `price`, `status`.
- State machine skips: completing, approving, or refunding without the prior step; replaying a consumed token, invite, or reset link; check-then-act races (double spend, double redeem).
- Tokens and sessions: JWT `alg`/signature/audience/expiry not verified, session not rotated on login or privilege change, not revoked on logout, password change, or role removal; reset, invite, and magic-link tokens not single-use, not expiring, or not bound to the account.
- OAuth/OIDC: missing `state`/PKCE, unvalidated `redirect_uri`, account linking by unverified email.
- Open redirect from a `next`/`returnTo` parameter.

**Injection**
- String-built SQL/NoSQL queries, raw query fragments, user-controlled column, sort, or operator keys (`$where`, `$ne`).
- Shell commands built from input, `shell=true`, unquoted args, user input as an option (`--` missing).
- Server-side templates compiled from user strings; `eval`, dynamic `require`/`import`, reflection on user-supplied names.
- Unsafe deserialization (pickle, YAML full load, native object streams), XML with external entities enabled.
- Header/log injection (CRLF), LDAP, XPath, regex built from input.
- Second-order: a value stored safely and later used as a path, URL, query, template, or raw HTML.

**Input and output handling**
- Validation missing on a trust boundary, or done on the client only; type coercion bypasses (`"0"`, arrays, `null`).
- Responses or serializers returning more fields than the screen needs: password hashes, tokens, emails, internal flags, other users' data.
- Error messages or stack traces exposing internals; different responses for "not found" and "forbidden" enabling enumeration.
- Unbounded input: no size, count, page-size, depth, or time limit; catastrophic regex; decompression or archive bombs; per-request fan-out or paid API calls with no rate limit or quota.

**Secrets**
- Credentials, API keys, private keys committed in code, config, fixtures used in production, or client bundles.
- Secrets in logs, URLs, error reports, analytics, or exposed via public env prefixes.
- Non-constant-time comparison of secrets, signatures, or tokens.

**Data isolation and multi-tenancy**
- Queries, caches, search indexes, queues, file keys, or analytics missing the tenant key; cache keys omitting user or tenant.
- Exports, backups, reports, and webhooks including data above the caller's access.
- Soft-deleted, draft, or revoked records still reachable through listing, search, or a cached copy.
- Shared or guessable object-storage URLs, public buckets, long-lived signed URLs.

**Client-side, XSS, CSRF**
- Raw HTML sinks: `innerHTML`, `dangerouslySetInnerHTML`, `v-html`, `|safe`, `{!! !!}`, `bypassSecurityTrust*`, markdown rendered without sanitizing.
- `javascript:` URLs in `href`/`src` from user data; `postMessage` handlers without an origin check or posting to `*`.
- State-changing request authenticated by cookie with no CSRF token or SameSite protection; state change on `GET`.
- CORS reflecting any origin with credentials; tokens stored in `localStorage` alongside an XSS sink.
- Prototype pollution through recursive merge of user objects.

**SSRF, files, paths**
- Server fetching a user-supplied URL (webhook, avatar, import, preview) without blocking internal, loopback, link-local, and metadata addresses, including after redirects and DNS resolution.
- File paths built from input without normalization and containment (`../`, absolute paths, symlinks); zip slip on extraction.
- Uploads: type trusted from the extension or `Content-Type`, served inline from the app origin, stored under a user-chosen name, no size limit.

**Crypto**
- `Math.random` or equivalent for tokens, ids, or codes; short or reusable OTPs without attempt limits.
- Weak password hashing (MD5, SHA-x, unsalted) instead of bcrypt/scrypt/argon2; ECB, static IV, nonce reuse, unauthenticated encryption.
- TLS verification disabled; failure paths that fall back to no encryption or no signature check.
- Webhook signatures not verified, or verified on a re-serialized body.

**Dependencies and supply chain**
- New dependency that is unmaintained, typosquat-like, or pulled from a git URL or unpinned branch; install scripts.
- CI workflows running untrusted PR code with secrets (`pull_request_target`, write tokens), unpinned third-party actions.
- Known-vulnerable version only when the vulnerable function is reachable from this code.

**LLM and AI (when present)**
- Untrusted content (user input, documents, web pages, tool output) concatenated into prompts that drive tools with the requester's or a higher authority.
- Tools executing model-chosen actions without resource-scoped authorization or user confirmation of the exact action.
- Model output rendered as HTML, executed, or used as a query, path, or URL.
- Retrieval or memory shared across users or tenants; secrets or other users' data in the context window.

## Severity

- **Critical**: unauthenticated or any-user path to full compromise: remote code execution, auth bypass, account takeover, cross-tenant read or write of sensitive data at scale, leaked production secret. Example: an `/api/invoices/:id` handler without tenant scoping lets any user enumerate all customers' invoices.
- **High**: authenticated attacker reaches significant unauthorized access or action, or a reliable exploit needs one realistic precondition. Example: stored XSS in a comment field rendered to admins; a member promotes themselves via `role` in the profile update body.
- **Medium**: limited impact, narrow data, or an exploit that needs an unusual precondition or victim interaction. Example: CSRF on a low-impact settings change; enumeration of registered emails through the reset form; SSRF limited to a fixed internal port with no response returned.
- **Low**: defense-in-depth gap with a real but minor scenario. Example: session not rotated after password change while other controls still expire it within minutes; verbose error revealing framework version on an authenticated route.

Severity cannot exceed the impact you can trace. When the configuration is in the repository, quote it. When a deployment fact you cannot read there (proxy, CDN, bucket policy) only affects the impact, name it and cap the severity at Medium. When it decides whether the exploit works at all, the finding is unverified: name the missing fact.

## False positives

A finding needs a reachable attacker path: name the actor, the input they control, the code path from entry point to sink, and the concrete result. Without all four, drop it.

Do not report:
- Theoretical issues with no reachable untrusted input (constants, server-side config, admin-only CLI on a trusted machine, values already validated upstream that you checked).
- Output escaped by the framework by default (auto-escaping templates, JSX text, ORM parameter binding) unless the code opts out.
- Test fixtures, seed data, example `.env` files, and mocks with dummy credentials, unless they ship to production.
- A missing header, cookie flag, or rate limit on its own; report it only with the attack it enables here.
- Prompt injection alone, without a tool, data, or sink it reaches beyond the requester's own authority.
- A vulnerable dependency whose affected function is not used.
- An action the requester is already allowed to do through another path.
- Controls enforced elsewhere that you verified (middleware, policies, database row-level security, gateway); read them before claiming a gap.
