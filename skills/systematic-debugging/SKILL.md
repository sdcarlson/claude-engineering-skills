---
name: systematic-debugging
description: "Use when diagnosing a bug, unexpected behavior, flaky test, failing build, or unexplained performance regression. Start before proposing a fix. Skip new features and hypothetical review questions without an observed failure."
---

# Systematic debugging

Find the first point where actual behavior departs from the contract. Work from the smallest failing example. Keep investigation local to the authorized environment, using synthetic inputs or sanitized fixtures. Avoid dumping credentials, environment variables, logs, or full payloads.

## Reproduce and narrow

1. Record the expected result, actual result, exact failing check, revision, and relevant configuration. Read the earliest useful error and inspect the last relevant change.
2. Reproduce with the project's existing test target or a minimal local fixture. For an intermittent failure, record the frequency and compare a passing run with a failing one under the same conditions. If reproduction is blocked, say what is missing.
3. Follow one failing input across the relevant boundaries. For a time-dependent failure, build a short timeline with units and time sources. Distinguish event time, arrival order, and processing time. Compare the first wrong value with the last correct one.
4. Pick the leading explanation and the strongest alternative. Choose a single observation that would distinguish them. Predict what each explanation implies. Change one variable and inspect the result.

For example, if a view intermittently shows an older value after a refresh, control the completion order of two local requests. If both responses are correct but the earlier request wins when completed last, inspect how the client accepts updates. Increasing a timeout would conceal the ordering problem.

## Fix and prove

- Once the evidence identifies the cause, add a focused regression test where practical. Observe it fail for the expected reason, make the smallest correction, and rerun it with neighboring tests.
- For races, prefer a controlled clock, barrier, or explicit condition. A sleep or extra retry cannot establish causality.
- If two distinct explanations fail, stop stacking changes. Recheck the contract, reproduction, and observability. Keep a short record of what was ruled out. Preserve other people's work.
- Remove temporary instrumentation you added. Report the cause, decisive observation, correction, and verification. If the cause remains uncertain, name the next discriminating check.
