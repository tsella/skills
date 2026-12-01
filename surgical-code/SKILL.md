---
name: surgical-code
description: >
  Minimal, complete engineering changes, on-call diff review, repo audits, and
  shortcut-debt tracking across any language. Use when writing features, fixing
  bugs, refactoring, choosing dependencies, reviewing diffs or PRs, auditing a
  repo, or when the user asks for minimal, YAGNI, or surgical code.
---

| Version | Summary |
| :--- | :--- |
| `20261130.02` | Align prose and formatting with `tsella/skills` language rules. |
| `20261130.01` | Initial surgical-code skill. |

# Surgical code

Solve the full task with the smallest clear change. Cut accidental complexity while keeping domain invariants, validation, and tests intact.

## Clarity over code golf

Do not cram logic into dense one-liners, nested ternaries, or untyped tuples just to lower line count. A six-line enum or struct that makes an invalid state impossible to construct is simpler than a one-line check repeated across four callers.

Skip speculative layers: single-implementation interfaces, pass-through wrapper classes, unused config flags, and hooks for hypothetical future callers. Build for the concrete requirement in front of you and extract shared abstractions when a second real caller appears. When tightening an upstream check makes downstream checks redundant, delete the downstream checks.

## Read wide before writing small

Spend effort reading the affected graph before writing code:

1. Trace how data enters, gets validated, changes stored state, and leaves.
2. Grep every caller, test, fixture, config file, and export of any symbol you change, and update every broken caller in the same change.
3. Fix bugs once at the root cause in shared code rather than patching individual callers.
4. Check deploy config and docs for the expected load (single-user CLI, single-tenant worker, or high-concurrency service) and size concurrency and memory bounds to that load with reasonable headroom.

## Reuse and boundary order

Once you know every place the change touches, stop at the first option that solves the task cleanly:

1. Question whether the code needs to exist. Drop unrequested flags and extra modes; for broad prompts, ship the cleanest slice that completes the core job.
2. Reuse helpers, UI components, error types, and patterns already in the repository.
3. Use standard library and native platform features (`<dialog>`, `<input type="date">`, SQLite constraints and `UPSERT`, HTTP `ETag`/`304`) before building custom replacements.
4. Use packages already installed in the repo. Do not add a new dependency to save under ~50 lines of straightforward code.
5. Parse untrusted wire, CLI, and environment inputs once at the entry boundary into typed domain values, then keep internal functions concrete and flat. Avoid passing raw `Value` maps or unvalidated strings deep into core logic.

## Safety and test floor

Never cut these to save lines:

- Input validation, auth checks, SQL parameterization, path-traversal checks, request timeouts, and payload or decompression byte caps at trust boundaries.
- Transactions around multi-step writes, explicit error propagation, and idempotency on retryable writes.
- Exact units, time zones, rounding rules, and keyboard/ARIA accessibility.
- One focused test on any new branching rule, parser, state transition, security check, calculation, or bug fix that fails if the logic regresses. Skip tests that only restate constants.

## Shortcut ledger (`shortcut:`)

When you take a deliberate simplification that has a known scale or feature ceiling, mark it with a greppable one-line comment instead of an open-ended `TODO`:

```text
// shortcut: <what was simplified and its ceiling> -> revisit when <concrete trigger>
```

Example: `// shortcut: linear scan over active sessions (<=64) -> index by user_id if sessions exceed 500`

When asked to list deferred shortcuts, run `git grep -nE '(//|#|--|/\*)\s*shortcut:'` across tracked files and report `File:Line | Ceiling | Revisit Trigger`. Tag any marker missing a concrete trigger as `no-trigger` and flag any ceiling already exceeded by current config.

## Modes and replies

Support three intensity levels when requested:

| Mode | Behavior |
| :--- | :--- |
| `lite` | Build what was asked; mention a smaller option in one sentence if one exists. |
| `standard` | Default. Apply the full read-first, reuse, boundary-parsing, and test rules above. |
| `strict` | Question parts of the request that add unbacked complexity before writing code. |

Keep comments to one line explaining why when the code cannot show it. Mention unverified paths or `shortcut:` ceilings in one or two lines at the end of a reply only when something material was skipped or deferred.

## References

- Read [references/oncall-review-and-audit.md](./references/oncall-review-and-audit.md) when reviewing a diff, PR, or commit, or when auditing a repository.
