---
title: "Plan verification with split main and branch landings"
date: 2026-12-13
category: workflow-issues
module: plan verification (ts-verify-implementation)
problem_type: workflow_issue
component: development_workflow
severity: medium
applies_when:
  - "A plan's deliverables land split: doc-only commits straight to main, code changes on a feature branch"
  - "Verifying a feature-branch implementation whose plan file or doc deliverables live on main"
  - "Running plan-path tooling (e.g. extract-ktds.py) from a feature-branch checkout"
  - "Dispatching verifier subagents for a plan with split main/branch landings"
symptoms:
  - "`git diff main...HEAD` excludes doc deliverables committed to main"
  - 'Plan-path tooling fails with "File not found: docs/plans/..." on the feature-branch checkout'
  - "Verifier subagents report doc deliverables as missing"
root_cause: missing_workflow_step
resolution_type: workflow_improvement
related_components:
  - development_workflow
  - documentation
tags:
  - verification
  - branch
  - doc-only
  - split-landing
  - plan-verification
---

# Plan verification with split main and branch landings

## Context

The hermes-agent repo runs a split-commit convention set by the owner: doc-only changes commit straight to main (no PR), while code changes ride a feature branch and PR. A plan that mixes both — e.g., a base-image bump plus its documentation set — lands as two separate commits in two separate places. In the v1.0.2 base-bump session, the plan's units landed split by design:

- **U1** (Dockerfile `FROM` bump v0.23.4 → v1.0.2) on branch `feat/base-bump-v1-0-2-webapp` → PR #4.
- **U3** (plan doc, `docs/hermes-upgrade-ledger.md` new file, migration-learning update, report-contract Notes, `CLAUDE.md`, `CONCEPTS.md`) as doc-only commit `cad367e` straight to main.

Verification tooling (`ts-verify-implementation`, `extract-ktds.py`) predates this convention and assumes one branch carries all plan deliverables. Three failures followed:

1. `extract-ktds.py` on the plan path returned `{"error": "File not found: docs/plans/2026-12-12-001-feat-base-bump-v1-0-2-webapp-plan.md"}` — the plan file exists only on main; the feature-branch working tree, branched before the doc commit, does not carry it.
2. The verifiers' default scope `git diff main...HEAD` showed only the single Dockerfile line. Every U3 doc deliverable was invisible; without explicit instructions the completeness verifier would have reported all six doc files missing.
3. The plan's verification criteria pinned calendar dates (ledger line "2026-12-12") that were pre-execution projections; the actual close was 2026-12-13. All four verifiers flagged this Minor/advisory — implementation correct (the never-guess rule forces the true date), plan text stale.

Split landings are CORRECT per the owner rules. The gap is orchestrator awareness, not the landing pattern.

## Guidance

Before dispatching verifiers on a plan whose units land split, do three things.

**1. Recover plan files from main explicitly — do not switch branches.** If a plan file or deliverable is missing from the feature-branch working tree, materialize it from main into a scratch path:

```bash
git show main:docs/plans/2026-12-12-001-feat-base-bump-v1-0-2-webapp-plan.md > /tmp/v1.0.2-plan.md
# run extraction against the temp copy
extract-ktds.py /tmp/v1.0.2-plan.md
```

`git show <ref>:<path>` reads the blob without touching the working tree, so the feature-branch checkout stays intact and verification proceeds against the real plan content.

**2. Carry the split-landing map into every verifier prompt.** Never rely on a verifier's default diff scope when landings are split. Each verifier subagent prompt must state inline:

- what landed on the branch (paste the branch diff — for U1, the single Dockerfile `FROM` line),
- what landed on main and how to read it (`git show cad367e` for the doc set),
- where remaining evidence lives (pointer to the PR body for the post-upgrade report).

With that map, all four verifiers PASSed and explicitly confirmed "branch checkout does not contain the U3 doc files — expected, not a defect." Without it, the completeness verifier reports every doc-only deliverable as missing.

**3. Pin formats and contents, not calendar dates, in plan verification criteria.** A criterion like "ledger line reads 2026-12-12" bakes in a pre-execution projection. When execution closes on a different day, the implementation is still correct and the plan text is what is stale — but every verifier burns a finding on it. Write criteria as "ledger entry exists with base tag, FROM version, and completion status fields populated" and let dates be whatever they truthfully are at execution time.

## Why This Matters

- **False completeness failures.** The default `git diff main...HEAD` scope structurally cannot see doc-only commits to main. Every split-landing verification without an explicit map produces the same false "all doc files missing" report — a wasted verification round, and a risk of "fixing" a correct split into an incorrect single-branch landing.
- **Missing-plan dead ends.** The file-not-found error reads as a deleted plan, not a branch-timing artifact. Without the `git show main:` recovery pattern the verification loop stalls before it starts.
- **Date-literal noise.** Stale projections in plan criteria generate advisory findings on every verifier, diluting real findings and costing a plan-text edit that was never the implementation's problem.

## When to Apply

- Any `ts-verify-implementation` run in a repo where doc-only changes commit straight to main and code rides a branch/PR (the hermes-agent owner rule).
- Any plan whose units deliberately split between a feature branch and main.
- Writing plans for such repos: verification criteria should pin formats, fields, and contents — never calendar dates.
- Orchestrating multi-verifier pipelines: pass the landing map explicitly; never let subagents infer scope from git defaults.

## Examples

**Recovering a plan file that lives only on main:**

```bash
# On the feature branch; plan exists only on main
$ extract-ktds.py docs/plans/2026-12-12-001-feat-base-bump-v1-0-2-webapp-plan.md
{"error": "File not found: docs/plans/2026-12-12-001-feat-base-bump-v1-0-2-webapp-plan.md"}

# Recovery: read the blob from main into scratch, work from the copy
$ git show main:docs/plans/2026-12-12-001-feat-base-bump-v1-0-2-webapp-plan.md > /tmp/v1.0.2-plan.md
$ extract-ktds.py /tmp/v1.0.2-plan.md
```

**Verifier prompt split-landing map (the fix that made all four verifiers PASS):**

```text
Split landing — read both:
- BRANCH (this diff, U1): Dockerfile FROM bump hermes-agent v0.23.4 -> v1.0.2 (PR #4)
- MAIN (doc-only commit cad367e, U3): plan doc, docs/hermes-upgrade-ledger.md (new),
  migration-learning update, report-contract Notes, CLAUDE.md, CONCEPTS.md —
  read with `git show cad367e`. The branch checkout does NOT contain these files;
  that is expected, not a defect.
- REPORT: see PR #4 body for the HERMES UPGRADE SUMMARY block.
Scope note: `git diff main...HEAD` shows only the Dockerfile line; doc deliverables
are invisible to it by design.
```

**Date-literal verification criterion, before/after:**

Before (stale projection baked in):

> Verification: ledger line contains "2026-12-12" and status Completed.

After (pins format and contents, not the calendar):

> Verification: ledger entry for the v1.0.2 bump exists with base tag, FROM version, and completion status fields populated; date reflects the actual close date.

## Related

- [Hermes post-upgrade report contract](hermes-upgrade-report-contract.md) — defines the post-upgrade-report deliverable class whose main-side landing is what branch-scoped verification missed.
- [SSH env passthrough: three silent failures](../integration-issues/ssh-env-passthrough-to-sandbox-three-silent-failures.md) — same family of verification-blind-spot thinking: a check that passes while being blind to the real change surface.
