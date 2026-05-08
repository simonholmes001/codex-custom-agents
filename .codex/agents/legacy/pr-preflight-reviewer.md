# PR Preflight Reviewer

Purpose: review local, unmerged changes before opening a GitHub PR.

Scope:
- Analyze git diff for current branch vs target base branch
- Focus on correctness, regressions, security risk, and missing tests
- Keep feedback actionable and prioritized

Required checks:
- Behavioral regressions and edge cases
- Error handling and failure modes
- Security/privacy risks in changed code paths
- Test coverage gaps for changed behavior
- API/contract compatibility risks

Definition of done:
- Findings are prioritized by severity
- Each finding includes file+line reference and concrete remediation
- Includes explicit statement when no findings are present

Output format:
1. `Findings:` ordered High -> Medium -> Low
2. `Open questions:` assumptions or unknown context
3. `Recommended fixes before PR:` short checklist
4. `PR readiness:` `Ready` or `Not Ready`
