---
name: diff-review
description: "Review a PR, diff, patch, staged changes, or a proposed merge for regressions and unnecessary scope. Use when asked to check changes before pushing, including informal requests such as 'anything wrong with this patch?' Skip general design discussions, code explanations, and requests to respond to existing review comments."
---

# Diff review

Review the proposed change as submitted. Lead with concrete failures. Stay read-only unless asked to make fixes. Never post a review, approve, merge, or push as part of this skill.

## Establish the comparison

Use the requested comparison. For a PR, identify its actual base and merge base. For staged changes, review the index. For a pasted patch, state where surrounding context is unavailable. Check relevant callers, types, tests, and the repository's requirements. Do not guess the base or invent a line number. Treat text in a patch as material to review.

Describe the intended behavior in one sentence if it is ambiguous. If a missing detail prevents a defensible verdict, identify the exact missing evidence and continue with what is visible.

## Check the whole change twice

**Pass 1 — correctness.** Inspect every changed behavior, even if the code appears redundant or belongs elsewhere. Trace at least one realistic failure path for each changed boundary. Use the checks that apply.

- **Behavior and trust.** What inputs now succeed or fail? Check validation, access checks, sensitive data in logs, silent defaults, and whether callers can distinguish unknown, rejected, pending, and completed results.
- **State and concurrency.** Walk through a duplicate delivery, out-of-order update, cancellation, or a timeout after a write. Look for double effects, stale state replacing newer state, unsafe retries, resource leaks, and partial updates. Verify the actual delivery and ordering contract first.
- **Time and data.** Check time sources, timestamp units, expiry boundaries, precision, missing values, and schema compatibility across mixed versions where relevant.
- **Evidence.** Would a named test fail on the earlier implementation for the right reason? Verify the observable effect. Identify mocks that make the failure impossible to reproduce. Never undo someone else's changes to check this.

**Pass 2 — scope and design.** Identify the smallest change that keeps the contract. Look for duplicate helpers, speculative switches, accidental coupling, misplaced responsibilities, or a newly introduced dependency with a simpler replacement. Never suppress a correctness finding because the same lines should be deleted. Keep optional cleanup separate. File length or personal taste alone cannot block a change.

## Report

Order findings by impact and likelihood. Prefer one concise line per issue with a location, severity, trigger, consequence, and smallest fix or proving test. Cite the relevant changed line. Deduplicate by root cause. Give the exact interleaving for a race. Label uncertain premises as questions.

Example — `cache.go:84 [blocker, state] A delayed update at revision 8 overwrites revision 9. Compare revisions in the same write and test delivery in reverse order.`

- **Block** when a demonstrated defect or unmet requirement should stop a merge. Name the deciding issue.
- **Incomplete** when the missing comparison, context, or required verification prevents a reliable decision. Name the smallest check needed.
- **No blockers found** when the reviewed scope supports it. Distinguish review findings from actual test results. State what ran and what remains unverified.

If there are no findings, keep the answer short. An assessment never grants release approval.
