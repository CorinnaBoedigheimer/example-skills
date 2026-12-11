---
name: code-review
description: Review a change set for correctness, regressions, and maintainability. Use when asked to review code or a pull request. Test Description.
license: MIT
---

# Code review

Review the proposed changes against the surrounding code and the stated requirements.

1. Trace changed behavior through its directly related call sites.
2. Look for concrete defects, regressions, missing validation, and unhandled edge cases.
3. Report only actionable findings. For each finding, include the file and line, explain the impact, and suggest a focused fix.
4. If you find no issues, say so plainly and note any important areas that were not verified.

Do not make code changes unless the user asks for implementation. Do not report style preferences as defects.
