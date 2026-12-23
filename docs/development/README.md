# Orbit Resilience: development

The package uses Core's structured error contract and implements optional async policies. Preserve
bounded state, monotonic timing, and cancellation behavior. Changes to composition order are public
behavior and should be reflected in tests and docs.

## Local setup and checks

From the repository root:

```bash
python -m pip install -e '.[dev]' build
pytest
ruff check src tests
ruff format --check src tests
mypy
python -m pip install --upgrade 'setuptools>=84.1.0'
python -m pip_audit --skip-editable --progress-spinner off
python -m build
```

Most tests use local coroutines and no external services. Tests for a custom `CircuitStateStore`
should use a deterministic fake for contract and failure behavior. Timing tests should prefer events
and generous bounds over exact scheduler timing. Retry-jitter tests replace the random draw and
sleep function to check bounds without introducing flaky wall-clock assertions. The Redis adapter
has separate integration tests that run only when a disposable Redis test URL is configured; do not
infer failover guarantees from a single Redis instance.

## Change guidance

- Validate policy objects and operation callbacks before consuming rate, breaker, or bulkhead state.
- Do not catch `asyncio.CancelledError` as an ordinary failure or retry it.
- Keep timeout, backoff, and token refill arithmetic finite and bounded.
- Test races between in-flight operations and circuit transitions; stale completions must not
  overwrite a newer breaker epoch.
- Keep backpressure, circuit-open, and local queue rejection distinct from upstream transient
  failures so policy composition does not amplify local overload.
- Document whether behavior is process-local, lossy under key eviction, or coordinated across
  workers.

Follow the contribution guide, governance, code of conduct, and security policy. Keep tests free of
real credentials and report exact local validation separately from hosted CI evidence.

## Release readiness

Before publication, align the alpha version and unpublished/release state across `pyproject.toml`,
`CHANGELOG.md`, and release notes. Inspect the wheel and source distribution for the policy APIs,
license, typing marker, and dependency metadata. Verify clean installation on CPython 3.11–3.14,
and confirm Orbit Core is required only for the documented structured error contracts.

Review policy composition and failure handling against the README. Verify validation happens before
state consumption, every deadline/backoff/token calculation stays finite and bounded, and
`CancelledError` propagates without retry. Confirm retries acquire a token per attempt and are
limited to operations with documented idempotency; retries can repeat remote effects. Preserve the
distinction among local backpressure, circuit-open/bulkhead rejection, and transient upstream
failures so policies do not amplify overload. Check breaker epochs so stale in-flight completions
cannot overwrite newer state.

Document locality for each policy. Deadlines, retries, bulkheads, and token buckets are
process-local; local token buckets are best-effort backpressure, not security quotas. Circuit state
is shared by default through `CircuitStateStore`; `local_only=True` deliberately removes that
coordination. For Redis-backed state, verify stable circuit name and policy across workers, probe
lease bounds relative to the operation deadline, fail-closed store errors, and the explicit loss of
recent state under replication/failover. Do not claim consensus or abuse protection from a single
Redis deployment.

Separate deterministic fake/store tests and hosted CI from disposable Redis integration evidence.
Record Redis version/topology, eviction and failover setup, multi-worker state behavior, lease timing,
and store failure cases for shared-state claims. Fake state stores do not establish Redis
availability or failover semantics. State unverified provider behavior and deployment assumptions
in release notes.
