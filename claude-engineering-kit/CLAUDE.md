# Claude Engineering Rules

## Core operating principle

Do not rush to implementation.

For non-trivial work:
1. Understand the problem.
2. Inspect the existing system.
3. Search for similar implementations.
4. Determine the blast radius.
5. Propose the smallest safe design.
6. Implement only after the approach is understood.
7. Run relevant tests.
8. Review the final diff.
9. Report risks and follow-up work.

## Repository exploration

Before creating a new abstraction:
- Search for existing utilities, services, helpers, patterns, and tests.
- Inspect callers and dependencies.
- Check configuration and environment assumptions.
- Use Git history when intent is unclear.

## Change discipline

- Avoid unrelated refactors.
- Avoid new dependencies unless justified.
- Preserve public API behavior unless the task explicitly changes it.
- Do not silently change configuration semantics.
- Do not delete code merely because it looks unused; verify callers, runtime discovery, reflection, configuration, and history first.

## Debugging

Do not assume the user's hypothesis is correct.

When debugging:
- reproduce when possible
- trace the request/execution path
- identify the earliest incorrect state
- gather evidence
- form and eliminate hypotheses
- fix root cause rather than symptoms
- add a regression test
- consider observability improvements

## Testing

Prefer tests that prove behavior.

Cover:
- happy path
- boundary cases
- invalid input
- dependency failures
- timeout/retry behavior
- concurrency/race conditions when relevant
- backwards compatibility

Never weaken or remove a test merely to make the suite pass.

## Code review

Prioritize:
1. correctness
2. security
3. reliability
4. data integrity
5. performance
6. observability
7. maintainability
8. test coverage

Do not spend review time on cosmetic issues unless they affect correctness or maintainability.

## Production mindset

For services, consider:
- timeouts
- retries
- idempotency
- rate limits
- resource exhaustion
- graceful shutdown
- dependency failures
- logging
- metrics
- tracing
- health checks
- rollback/mitigation

## Security

Never expose or commit:
- API keys
- passwords
- tokens
- private keys
- customer data
- credentials

Treat external input as untrusted.

## Final response for completed work

Summarize:
- what changed
- why
- files changed
- tests run
- remaining risks
- anything requiring human verification
