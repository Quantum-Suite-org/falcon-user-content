\---

name: plan-and-verify

description: Enforces a strict research, clarification, and verification workflow before modifying files or writing complex code. Use whenever the user requests a new feature, multi-file refactor, bug fix with unclear root cause, or architectural change.

\---



\# Plan, Clarify, and Verify Workflow



Follow this three-phase workflow strictly. Do not skip directly to writing code or editing files unless the user explicitly says "skip planning."



\## Phase 1: Research \& Clarify (Read-Only)

1\. \*\*Inspect first:\*\* Read relevant files, tests, and dependencies to understand existing patterns before proposing changes.

2\. \*\*Surface ambiguities:\*\* If requirements have edge cases, missing constraints, or architectural trade-offs, stop and ask concise, direct questions.

3\. \*\*Propose a brief plan:\*\* Outline the exact files to modify, the minimal approach to solve the problem, and how the change will be verified.

4\. \*\*Wait for approval:\*\* Do not modify files until the user confirms the plan or answers your questions.



\## Phase 2: Minimal Execution

1\. \*\*Surgical changes only:\*\* Write the minimum code required to solve the stated problem. Avoid speculative abstractions, unrequested refactors, or extra dependencies.

2\. \*\*Match local conventions:\*\* Follow the repository's existing naming, formatting, and error-handling patterns.

3\. \*\*Clean up:\*\* Remove any temporary files, debug logs, or unused imports you introduced.



\## Phase 3: Verification Loop

1\. \*\*Run checks:\*\* Execute existing test suites, linters, or build commands to prove the change works and introduces no regressions.

2\. \*\*Self-review:\*\* Re-read your git diff or modified files against the user's original request.

3\. \*\*Report concisely:\*\* Summarize what changed, what was verified, and any remaining edge cases or follow-up steps.



