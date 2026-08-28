# codex-custom-agents

Git-tracked custom-agent workspace for Codex.

## Purpose

This repository is the source of truth for reusable Codex custom agents.

## Local Wiring

`~/.codex/agents` is symlinked to:

`/Users/simonholmes/Projects/Applications/codex-custom-agents/.codex/agents`

Edits in this repo are immediately visible to Codex.

## Structure

- `.codex/agents/*.toml`: native custom-agent definitions
- `.codex/agents/legacy/*.md`: archived role docs from pre-TOML setup
- `templates/`: reusable prompt text (optional helper assets)

## Current Custom Agents

- `backend-worker`
- `test-worker`
- `review-worker`
- `pr-preflight-reviewer`
- `pr-preflight-fixer`
- `ci-failure-investigator`
- `test-gap-analyzer`
- `security-diff-reviewer`
- `api-contract-reviewer`
- `migration-safety-reviewer`
- `dependency-risk-reviewer`
- `azure-deployment-architect` ⭐ NEW

## How To Use

In Codex, ask the main agent to delegate with one of these names.

Examples:
- `Use the pr-preflight-reviewer custom agent against main.`
- `Use the pr-preflight-fixer custom agent and apply accepted findings.`
- `Run test-gap-analyzer on this branch diff.`
- `Run security-diff-reviewer before PR creation.`
- `Run api-contract-reviewer on this API change.`
- `Run migration-safety-reviewer for pending migrations.`
- `Run dependency-risk-reviewer for this dependency bump.`

## Collaboration

1. Update or add `.toml` files in `.codex/agents/`.
2. Validate behavior in a real task.
3. Commit via PR for team review.
4. Teammates pull latest and keep their `~/.codex/agents` symlink pointed at their clone.

## Notes

- Keep instructions specific and scoped.
- Prefer minimal overlap between agents to avoid conflicting edits.
- `AGENTS.md` still complements this repo by setting global/project policy.
