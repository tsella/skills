| Version | Summary |
| :--- | :--- |
| `20261130.02` | Align prose and formatting with `tsella/skills` language rules. |
| `20261130.01` | Initial diff review and repository audit guide. |

# On-call diff review and repo audit

Review changes and repositories like the engineer paged when production breaks. Produce a read-only report and modify no files unless asked.

## 1. Map the flow first

For a diff or PR review, read the diff plus every caller of modified functions, downstream consumers of changed types or database columns, and related tests. If the user names no target, review uncommitted changes, or `HEAD` if the working tree is clean.

For a repository audit, read build and deploy configs, dependencies, and entry points (routes, CLI commands, background jobs, IPC). Trace high-consequence data paths end to end: untrusted input, auth, state writes, money or health calculations, and cross-process state.

State your assumed load upfront (for example, single-user CLI vs. 100 RPS service) and judge concurrency and scale against that load.

## 2. Review order

Check in descending priority:

1. **Correctness and broken callers (`Must fix`):** Wrong results, crashes, missed empty/zero/boundary/time-zone/UTF-8 cases, signature or behavior changes that break untouched callers, or a bug patched in one caller while the shared function stays broken.
2. **Security and data loss (`Must fix`):** Injection, auth bypass, path traversal, non-constant-time secret checks, unbounded memory or decompression reads, swallowed write errors, multi-step writes without a transaction, or secrets/private data in logs.
3. **Load and concurrency (`Must fix` or `Should fix`):** Check-then-write races, locks held across async I/O, cascading lock-poison panics, $O(N^2)$ loops or N+1 queries on large inputs, unbounded channels or caches without eviction, or per-process state treated as shared.
4. **Missing tests (`Should fix`):** Branching rules, parsers, state machines, security checks, migrations, or bug fixes with no test that fails when the behavior breaks.
5. **Speed (`Should fix` or `Consider`):** Blocking I/O on async executors, repeated allocations or serialization inside hot loops, or missing indexes on queried columns.
6. **Code to cut (`Should fix` or `Consider`):** Dead code (confirm with repo-wide `git grep` including config and dynamic references first), duplicate helpers that must change together, custom code or packages duplicating stdlib/platform features, or functions mixing I/O with pure logic.

## 3. Evidence rule

Every finding needs a concrete input, concurrency timing, or caller path that fails or adds real maintenance cost. Skip style opinions and vague warnings. Treat a `shortcut:` comment whose ceiling still holds under the assumed load as an intentional trade-off rather than a bug. Write direct technical English without textbook definitions of basic terms.

## 4. Output format

Open with two or three sentences stating what the diff or repo does and the assumed load.

Group findings under `Must fix`, `Should fix`, and `Consider` (omit empty groups, number `1..N` sequentially across all groups, and cap repo audits at 20 findings):

```markdown
### 1. <Short failure title> (`path/to/file.ext:L40-L52`)
- Problem: Concrete input or timing and what breaks.
- Fix: Smallest change that resolves it, preferring code deletion or boundary validation.
- If skipped: Concrete production or maintenance consequence.
```

End with:
- `Verdict:` `Ship` or `Fix #1, #3 first`.
- `Removable:` `~N lines / M dependencies` when cut findings exist.
- `Not checked:` One line naming anything you did not read or run.
