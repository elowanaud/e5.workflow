# Tests

Part of this guide is editorial judgement rather than a condensed source.

## Scope

Review whether the change comes with tests that would catch its regressions. The goal is not a coverage percentage: it is which changed behaviour can break without any test failing. Weight findings by risk: money, auth, data mutation and the core feature of the product come first.

Belongs here:
- Missing tests for new behaviour, branches and error paths; missing regression test for a fixed bug.
- Tests that assert nothing meaningful, over-mocking, tests coupled to implementation.
- Flaky patterns: real time, order dependence, real network, shared state.

Does NOT belong here:
- Bugs in production code itself: **edge-case**. Report here only that no test covers the case.
- Security flaws in the code: **security**. Missing tests for an authorization rule do belong here.
- Slow code paths: **performance**. Slow or wasteful test suites belong here.
- Test code structure that does not affect what the tests catch (naming, helpers, file layout): **refactor**, and only if it breaks a project convention.
- Interface behaviour: **ux**, **ui**, **accessibility**.

## Code checklist

Locate the project's test framework, test folders and an existing test for a neighbouring module before judging. Name that test as the pattern to follow.

**Missing coverage**
- New public functions, endpoints, commands, jobs or components with no test.
- New branches without a test for each: conditionals, switch cases, feature-flag states, permission levels.
- Error paths untested: validation failures, not-found, external service errors, timeouts, retries.
- Boundary inputs untested where the code handles them specially: empty, zero, maximum, duplicate, null.
- A bug fix without a test that fails before the fix and passes after.
- A changed behaviour whose existing tests were updated to match the new output without checking that the new output is correct.
- Authorization rules added or changed without a test that a forbidden caller is rejected.
- Data migrations or schema changes without a test on representative existing data.

**Weak assertions**
- Tests that only check no exception was thrown, a value is truthy, or a mock was called, without checking the result.
- Assertions on the wrong thing: status code only when the body or the persisted state matters.
- Snapshot tests on large outputs that nobody reviews, updated wholesale in the change.
- Tests whose expected value is computed with the same logic as the code under test.
- Tests skipped, marked only, commented out or loosened in the change.

**Over-mocking and coupling**
- Mocks of the unit under test or of its direct collaborators so that the test checks the mock, not the behaviour.
- Mocking the database or ORM where the project runs integration tests against a real test database.
- Assertions on private methods, internal call order or exact call counts that break on any refactor without a behaviour change.
- Fixtures and factories that diverge from real data shape, hiding bugs that real data would trigger.

**Flakiness**
- Real clock, dates or time zones without a frozen or injected clock; fixed sleeps instead of awaiting a condition.
- Dependence on test order, on shared mutable state or on data left by another test; missing cleanup.
- Real network, third-party APIs or random values without a seed.
- Assertions on unordered collections as if ordered; parallel runs colliding on the same files, ports or records.

**Test layers**
- A unit test where only an integration test exercises the real risk (query correctness, serialization, middleware wiring), or a slow end-to-end test for what a unit test would catch.

## Severity

Tests never go above High: a missing test does not break production on its own. When you can show the untested code is actually wrong, that is a finding for the category that owns the failure, not for tests.

A missing-test finding names the changed behaviour, the suites and assertions you read, and why none of them would fail on the regression.

- **High**: a high-risk change (money, auth, data mutation, the core feature) ships with no test able to catch its failure, or an existing test was weakened. Example: a refund calculation is rewritten and no test covers it; a sign error would refund customers twice with every suite green.
- **Medium**: an important branch or error path is untested, tests exist but would miss a plausible regression, or tests are flaky. Example: the export test uses the real clock and fails when the suite runs around midnight UTC.
- **Low**: a minor gap on low-risk code. Example: a formatting helper covers three of four locales; the untested one uses the same code path.

## False positives

Do not report:
- Missing tests for trivial code: getters, re-exports, constants, pure wiring the framework validates.
- Coverage percentage on its own, without naming the behaviour that can break.
- Test style preferences (describe nesting, naming, assertion library) that the project does not mandate.
- Mocking that matches the project's established approach, even if you prefer real dependencies.
- Missing tests for code the change does not touch, beyond the pre-existing cap.
- Requests for end-to-end tests where the project has no end-to-end infrastructure, unless the risk justifies setting it up.
- Generated code, configuration files and prototypes the project explicitly leaves untested.
