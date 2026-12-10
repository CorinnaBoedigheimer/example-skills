---
name: test-writing
description: Add focused automated tests for a behavior change or bug fix. Use when asked to implement tests or when a code change needs regression coverage.
---

# Test writing

Add the smallest set of tests that proves the requested behavior and protects relevant edge cases.

1. Inspect nearby tests and follow the project's test framework, naming, and fixture conventions.
2. Prefer tests that exercise observable behavior over implementation details.
3. Cover the regression or new behavior, including a meaningful boundary case when relevant.
4. Run the narrowest applicable test command and report its result.

Avoid unrelated test cleanup, redundant assertions, and changes to production code unless the request also requires them.
