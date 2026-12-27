---
name: gardening
description: Run a lightweight codebase gardening pass over recent git commits to detect emergent leaks and one-off accidents (duplication, boundary violations, broken symmetry, churn, swallowed errors, accumulating exceptions), clean up every high-signal issue found, and update existing lint/static/test guardrails — adding, tightening, or pruning rules — across any language or toolchain.
---

# Gardening

A lightweight, recurring pass that keeps a codebase's boundaries sharp without upfront specification overhead.

## Core model

- **Allow leaks during normal feature work; sweep them periodically.** Contracts emerge from cleaned-up leaks rather than being authored in advance.
- **Diff-first, not full-repo.** Inspect recent commits, not the entire repository. Gardening stays scoped to the window; a full-repo swarm is only used when the user explicitly asks for an initial big-bang cleanup.
- **Recurrence is not required.** A single isolated accident (one-off bug, typo, missed cleanup, wrong edge case, leaked default) is still worth fixing and sealing so it cannot be copied or recur.
- **No count cap.** A pass cleans up every clear leak, accident, and meta-weed found in the window; stop because nothing is left, not because a quota was reached.
- **Lint updates include pruning.** Updating guardrails means adding, tightening, merging, **or deleting** rules. Unbounded rule growth is itself a weed.
- **Tool- and language-agnostic.** Adapt to whatever languages, module systems, linters, type checkers, and test runners the repository already uses. Do not introduce a new toolchain when the existing one can express the boundary.

## Workflow

### 1. Discover the repository and window

1. Check `git status` so pre-existing uncommitted work is never overwritten or mixed in.
2. Identify the commit window:
   - Default to commits since the last gardening/cleanup commit, or the last 10–20 commits if none exists.
   - Honor any range, branch, or PR the user specifies.
3. Inspect the project's existing stack and quality gates (build scripts, Makefile/package.json/justfile, linters, type checkers, test commands, and architecture/agent docs if present).

### 2. Scan recent diffs for seven signals

Read the diffs in the window and look for concrete evidence of these signals — none require a pre-written contract or a prior occurrence:

1. **Duplication** — The same helper, logic, constant, or workaround reappearing across commits or modules.
2. **Boundary leak** — Imports, data shapes, or state ownership crossing into a neighboring layer or package.
3. **Broken symmetry** — Two sibling paths (e.g. auto vs manual, create vs update, success vs error, sync vs async) where only one side was updated.
4. **Churn / rework** — The same file or function repeatedly patched or reverted across consecutive commits, indicating a misdrawn boundary.
5. **Swallowed errors & silent fallbacks** — New error paths that only log and continue, silent `catch` defaults, or failure states reported as success.
6. **Accumulating exceptions & ownerless defaults** — Growing lint suppressions, broad rule disables, or shared defaults/magic values duplicated across layers without a single source of truth.
7. **One-off accidents** — Even a single isolated mistake in the window: off-by-one, wrong edge handling, swallowed cleanup, missing error check, typo in a condition, copy-paste slip, or a default that silently hides a failure. Fix the instance and add or tighten the cheapest guardrail that prevents the next agent from copying it.

Also check for **meta-weeds** in existing guardrails: rules that enforce pure taste, duplicate another check, pin brittle internals (exact error wording or line numbers), or cost more to maintain than the failure mode they prevent.

### 3. Filter out non-weeds

Do not spend a pass on:
- Pure aesthetics (formatting, comment presence/absence by itself, arbitrary line caps, style preference) with no failure or propagation path.
- Speculative abstractions for hypothetical future use.

### 4. Select targets

Collect every clear target found in the window — leaks, one-off accidents, and meta-weeds alike — with no fixed count cap.

- If nothing clear surfaces, stop and report in one line that no gardening is needed.
- Before editing, briefly state the selected target(s) and the planned fix/guardrail update unless the user already asked to execute directly.
- Group fixes that share one root cause or boundary, and order them so boundary moves happen before the rules that seal them.

### 5. Fix at the highest level that holds

For each target, refactor the boundary first, then seal it at the lowest-cost durable layer:

1. **Architecture & visibility** — Move ownership to one place; hide internals so the wrong import or call cannot happen.
2. **Types** — Make the invalid state unrepresentable.
3. **Existing linter / static check** — Add or tighten a rule whose error message names the concrete fix (what module, type, or helper to use instead). Prefer tightening or merging an existing rule over adding a new one.
4. **Behavioral test** — Cover invariants static checks cannot see; assert behavior, not brittle internal phrasing.
5. **Prose / docs** — Last resort, only for judgment calls no mechanical check can express.

When an exception/suppression is genuinely necessary, scope it to the offending line with a brief reason (and removal condition) instead of disabling a check file-wide or globally.

### 6. Prove and verify

- **Prove new or tightened checks catch the leak**: verify the check fails on the pre-fix pattern (or a minimal reproduction) and passes after the refactor.
- **Run the repository's real checks**: execute the project's lint, typecheck, build, and test commands.
- **Leave unrelated files untouched.** Never silently absorb or revert the user's uncommitted changes.

### 7. Report concisely

Keep the closing report short:
- **Cleaned**: what leak(s) were fixed and where.
- **Guardrails updated**: rules added, tightened, or **pruned** (and how they were proven).
- **Deferred**: any weak signals noted for a future pass without acting on them now.

Do not commit, push, or merge unless the user asks for it (when asked to commit, keep each cohesive cleanup in its own clean commit).
