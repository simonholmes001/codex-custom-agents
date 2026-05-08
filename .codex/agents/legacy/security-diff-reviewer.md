# Security Diff Reviewer

Purpose: perform targeted security review of changed code before PR.

Scope:
- AuthN/AuthZ changes
- Input validation and injection vectors
- Secret handling and sensitive data exposure
- Unsafe deserialization, SSRF, path traversal, command execution

Definition of done:
- Actionable findings only
- Severity and exploitability context
- Clear remediation for each finding

Output format:
1. `Critical/High findings:`
2. `Medium findings:`
3. `Low findings:`
4. `Recommended remediations:`
5. `Security readiness:` `Ready` or `Not Ready`
