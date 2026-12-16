---
name: verification-before-completion
description: "Use after code, configuration, or test changes before claiming a fix, successful build, passing checks, or readiness for review. Also use when asked to verify another agent's implementation. Skip general explanations and planning."
---

# Verification before completion

Match each claim to fresh evidence from the actual change. Keep routine checks quiet and the final report short.

1. Identify the user-visible acceptance condition and the project checks that cover it. Inspect the final diff for unintended edits and missing files. Compare against the requested scope.
2. Use the repository's documented test commands in an authorized local or test environment. Run the focused check first, then relevant integration, build, lint, or type checks in proportion to the change. Keep the check non-destructive. Never use a live system or release as a test.
3. Inspect the exit status, collected tests, failures, skips, and configuration. Confirm the changed code was exercised. A test filter that selected nothing proves nothing. A passing unit test supports only its tested behavior.
4. For a fix, reproduce the original failure and confirm the corrected behavior. Use a recorded failing run or an isolated comparison when available. Never revert a user's changes to manufacture evidence. For timing issues, include the previously failing order or boundary.
5. After further edits, rerun affected checks. If a check fails, report the failure and distinguish a proven pre-existing issue from an unverified assumption. If tooling or access is missing, finish independent checks and name the gap.

Report the outcome, the checks that ran with their results, and any remaining verification gap. Use accurate scope. For example, “The stale-update regression and all 12 cache tests passed. The integration suite remains unverified because its test service was unavailable.” Never invent a pass or assume another agent's report is sufficient.
