---
name: review-code
description: Use when reviewing a diff, PR, or critical change. Performs a mandatory independent, evidence-based P0/P1/P2 code review.
---

# Review Code

Inspect changes independently to catch real defects without nitpicking or inventing risks.

## Independence Rule (Mandatory)

- **Producer != Reviewer**: Must run in a **fresh session or independent read-only sub-agent (`code-reviewer`)**, never in the authoring context. If already that reviewer, finish directly (no nested reviewer).
- **No self-review pass**: If independent execution is unavailable, report observations honestly, but use verdict `Blocked (No Independent Review)`—never `Pass` or `Pass with Notes`.
- Rely strictly on `git diff`, complete affected files, call sites, and test output—never an author's summary.

## Review Dimensions (Priority Order)

1. **Correctness & Edge Cases**: Logic bugs, null/empty/zero bounds, off-by-one, swallowed errors, inconsistent state.
2. **Contracts & Compatibility**: Broken callers, schema/serialization drift, changed error semantics, bypassed boundary primitives, or stale repo rules (`AGENTS.md`/`CLAUDE.md`).
3. **Security & Data Integrity**: Auth/permission gaps, injection, secret/PII leaks, races, partial writes.
4. **Scope & Restraint**: Unrelated edits, speculative abstractions, unnecessary shims, defensive clutter.
5. **Verification Quality**: Missing critical/edge tests or weakened assertions masking regressions.

## Severity Rubric

- **P0 (Blocker)**: Confirmed wrong behavior, data loss/corruption, security flaw, or broken public contract.
- **P1 (Significant)**: Likely edge-case failure, real perf regression, missing critical verification, or severe maintainability hazard.
- **P2 (Optional)**: Non-blocking clarity or minor cleanup.

## Evidence Discipline

- **No evidence, no severity**: Every `P0`/`P1` must cite `path:line`, trigger path, and impact; prefer source-level simplification over downstream patches.
- **Verify before claiming or dismissing**: Check callers first; never dismiss an issue solely because it matches comments, a plan, or a "fail-closed" default if valid inputs break with no recovery path.
- **Proportional probing**: Read source and callers first; skip heavy probes for low-probability guesses, and run at most one minimal non-mutating reproduction per unresolved high-impact hypothesis (scratch outside the repo, cleaned up before reporting).
- **Respect scope**: Put unverified suspicions under *Unverified Scope / Assumptions*, skip style nits on untouched code, and label serious adjacent bugs as *Out-of-scope pre-existing issue*.

## Output Format

```markdown
## Review Verdict: <Pass | Pass with Notes | Request Changes | Blocked (No Independent Review)>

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
- Checks not executed or hypotheses not verified locally (or "None").
```

If there are no `P0`/`P1` findings, say so plainly—never invent issues.
