---
name: test-driven-development
description: "Use for implementing a new observable behavior, changing a contract, or fixing a reproduced bug. Start with a focused test before changing the implementation when possible. Skip prose, exploratory analysis, and pure configuration changes without a testable contract."
---

# Test-driven development

First read a nearby test and its target. Follow the project's existing tooling, naming, and fixture patterns. State the behavior in terms a caller can observe. Pick the smallest test boundary that would catch a real mistake.

1. **Red.** Add one deterministic test for the new behavior or known failure. Run it and inspect the failure. A missing dependency, broken fixture, or unrelated error is a setup problem. If the test already passes, check the premise and whether the assertion reaches the intended path.
2. **Green.** Make the smallest change that satisfies the case while preserving existing contracts. Run the focused test and nearby cases. Keep failures visible. Avoid weakening assertions or adding logic solely for the test.
3. **Refactor.** Once green, remove duplication introduced by this change. Keep the public behavior fixed. Rerun the relevant suite after the last edit.

Use a fake clock or controlled scheduling for time and concurrency. Prefer observable results over counts of internal calls. Mock external boundaries only where needed. Ensure the fake preserves the behavior under test. For example, deliver a duplicate event and assert the resulting state changed once. Add reversed arrival order only if ordering is part of the contract.

If implementation already exists, retain it. Use an isolated earlier revision or an existing failure record when feasible, otherwise label the coverage as added after implementation. For behavior-preserving refactors, begin with a green characterization test. Never discard or reset work to force a particular sequence.

State which behavior failed before the change and what passed afterward. If the initial failure was never observed, say so.
