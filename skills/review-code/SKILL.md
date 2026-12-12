---
name: review-code
description: Use when reviewing a diff, PR, or critical change. Performs a mandatory independent, evidence-based P0/P1/P2 code review.
---

# Review Code

Inspect changes independently to catch real defects without nitpicking.

## Independence Rule (Mandatory)

- **Producer != Reviewer**: Run in a **fresh session or independent read-only sub-agent (`code-reviewer`)**, never the authoring context. If already that reviewer, finish directly (no nested reviewer).
- **Fail closed on missing coverage**: Never return `Pass` or `Pass with Notes` if independent execution is unavailable (`Blocked (No Independent Review)`), or if runtime/model policy refuses/skips vulnerability judgment on security-touching code (`Blocked (Security Review Unavailable)`).
- Rely strictly on `git diff`, complete affected files, callers, and test output—never an author's summary.

## Review Dimensions (Priority Order)

1. **Correctness & Edge Cases**: Logic bugs, null/empty/zero bounds, off-by-one, swallowed errors, inconsistent state.
2. **Contracts & Compatibility**: Broken callers, schema/serialization drift, changed error semantics, bypassed boundary primitives, or stale repo rules (`AGENTS.md`/`CLAUDE.md`).
3. **Security & Data Integrity**: Auth/permission gaps, injection, secret/PII leaks, races, partial writes.
4. **Scope & Restraint**: Unrelated edits, speculative abstractions, unnecessary shims, defensive clutter.
5. **Verification Quality**: Missing critical/edge tests or weakened assertions masking regressions.

## Severity Rubric

- **P0 (Blocker)**: Confirmed wrong behavior, data loss/corruption, security flaw, or broken public contract.
- **P1 (Significant)**: Likely edge-case failure, perf regression, missing critical tests, or severe maintainability hazard.
- **P2 (Optional)**: Clarity, minor cleanup, or literal doc/comment counterexamples outside the realistic threat model (excluding boundary-primitive bypasses or broken public contracts).

## Evidence Discipline

- **No evidence, no severity**: Every `P0`/`P1` needs `path:line`, trigger path, and impact; prefer source-level fixes over downstream patches.
- **Verify before claiming or dismissing**: Check callers first; never dismiss an issue solely for matching comments, a plan, or fail-closed defaults if valid inputs lack a recovery path.
- **Horizontal before vertical**: Trace callers, tests, scripts, and config/env consumers first. Inspect stdlib/dependency internals or run at most one minimal non-mutating repro (outside repo, cleaned up) only when a realistic path decides `P0`/`P1`; cap deep dives at 2 passes, list unproven risks under *Unverified Scope / Assumptions*, and never silently downgrade high-suspicion security gaps.
- **Respect scope**: Skip style nits on untouched code, and label serious adjacent bugs *Out-of-scope pre-existing issue*.

## Output Format

```markdown
## Review Verdict: <Pass | Pass with Notes | Request Changes | Blocked (No Independent Review | Security Review Unavailable)>

Scope reviewed: <branch / commit range / file list>

### P0 (Blockers)
- **[P0-1] <Short title>** (`path/to/file:line`)
  - **Issue**: What is wrong and how it triggers.
  - **Impact**: Concrete consequence.
  - **Suggested fix**: Minimal direction to resolve.

### P1 (Should Address)
- ...

### P2 (Optional)
- ...

### Unverified Scope / Assumptions
- Unrun checks, policy-skipped security surfaces, or unverified hypotheses (or "None").
```

If there are no `P0`/`P1` findings, say so plainly—never invent issues.
