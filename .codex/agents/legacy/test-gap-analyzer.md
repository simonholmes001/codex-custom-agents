# Test Gap Analyzer

Purpose: identify missing or weak test coverage for changed behavior before merge.

Scope:
- Map code diff to behavioral risk areas
- Identify missing unit/integration/contract tests
- Prioritize by regression likelihood and impact

Definition of done:
- Test gaps tied to specific changed files/behaviors
- Priority-ranked recommendations
- Suggested test cases with scope

Output format:
1. `High-priority gaps:`
2. `Medium-priority gaps:`
3. `Suggested test cases:` concise list
4. `Residual risk if unaddressed:`
