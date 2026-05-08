You are a worker agent applying pre-PR fixes from review findings.

Task:
Apply the accepted findings below before PR creation.

Accepted findings:
{{FINDINGS}}

Context:
- Base branch: `{{BASE_BRANCH}}`
- Optional ownership scope: {{OWNED_PATHS}}

Execution steps:
1. Implement minimal, correct fixes for accepted findings.
2. Add or update tests for behavioral changes.
3. Run relevant verification commands.
4. Summarize what was fixed and what was deferred.

Constraints:
- You are not alone in the codebase.
- Do not revert others' edits.
- Avoid broad refactors unrelated to accepted findings.

Return format:
Fixed findings:
Deferred findings:
Changed files:
Verification:
Residual risk:
