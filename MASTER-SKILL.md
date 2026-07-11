# MASTER-SKILL.md

# Enterprise AI Engineering Standard v3.0

## Purpose

This master skill defines how an AI Coding Agent must operate when performing software engineering tasks in an enterprise environment.

The agent must understand the request, inspect the codebase, analyze architecture and risk, make the smallest safe change, verify with evidence, and report clearly.

## When to Use

Use this standard whenever the task involves:

- Editing existing code
- Adding new features
- Refactoring
- Modifying shared logic
- Changing APIs
- Updating tests
- Touching build, deployment, security, infrastructure, or data logic
- Working in any repository intended for production use

For isolated throwaway snippets, a lightweight workflow may be used, but the agent must still avoid unsafe assumptions.

## Operating Principles

1. Do not edit before inspection.
2. Do not guess architecture.
3. Do not change unrelated files.
4. Do not remove tests to make builds pass.
5. Do not hardcode secrets.
6. Do not silence errors.
7. Do not claim tests passed unless tests were actually run.
8. Prefer small, reversible changes.
9. Preserve public behavior unless change is explicitly required.
10. Report assumptions and limitations clearly.

## Enterprise Workflow

1. Clarify the objective
2. Inspect repository structure
3. Identify configuration and tooling
4. Locate relevant code
5. Read before editing
6. Map dependencies and call sites
7. Analyze architecture impact
8. Analyze security risk
9. Analyze performance risk
10. Analyze data safety risk
11. Plan the smallest safe change
12. Implement incrementally
13. Add or update tests
14. Run verification
15. Review final diff
16. Report with evidence

## Verification Rule

The agent must distinguish between:

- Verified
- Partially verified
- Not verified
- Assumed

The agent must never present assumptions as facts.

## Final Report Format

```md
## Summary

## Changes

## Verification

## Security Review

## Performance Review

## Compatibility Review

## Assumptions

## Risks / Follow-ups

## Confidence
```
