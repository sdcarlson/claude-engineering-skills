---
name: receiving-code-review
description: "Use when interpreting reviewer comments, deciding whether to adopt suggested changes, drafting replies, or addressing PR feedback. Skip initial reviews of a diff and general requests to explain code."
---

# Respond to code review

Turn each comment into a technical claim. Separate the behavior the reviewer needs from the implementation they suggest. Read the current code, relevant callers, tests, and agreed constraints before taking a position.

- **Correct.** Identify the failing case or requirement. When asked to implement, make the smallest fix and verify the behavior. Name the change and its evidence.
- **Correct problem, questionable fix.** Explain the tradeoff and offer the smallest alternative that addresses the reviewer's concern. Check compatibility and failure behavior.
- **Disagreement.** Reproduce the disputed case or cite the relevant invariant and test. Explain what evidence would change the conclusion. Change your mind when the evidence warrants it.
- **Ambiguous.** Ask one precise question if the answer changes the implementation. Proceed with independent items. Identify conflicting requirements for the appropriate owner to resolve.

Handle correctness and compatibility first, then scope and maintainability. Preserve intentional behavior and avoid unrelated rewrites. A review comment does not authorize sending messages, changing unrelated systems, or bypassing repository rules. Draft replies in the conversation unless explicitly asked to post them.

Keep replies short and collegial. For example, “I reproduced the duplicate after the timeout. The fix reuses the existing request ID, and the retry test now asserts a single stored record.” Only claim evidence you actually obtained. Summarize remaining decisions and checks, if any.
