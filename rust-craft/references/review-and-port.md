| Version | Summary |
| :--- | :--- |
| `20261130.02` | Align prose and formatting with `tsella/skills` language rules. |
| `20261130.01` | Initial Rust review and behavioral porting guide. |

# Rust review and porting guide

## Part 1: Code review

Review Rust code like the engineer paged when the service panics, deadlocks, or leaks memory. Report findings without rewriting files unless asked.

### 1. Establish context

Check `Cargo.toml` first for the crate kind (published SDK, internal workspace crate, or binary) and the Rust edition/MSRV. Do not fault an internal workspace crate for omitting `#[non_exhaustive]` or `crates.io` doc blocks.

Run `cargo clippy --workspace --all-targets -- -D warnings` and `cargo test` when a toolchain is available. Group repeated warnings into one finding instead of pasting compiler output. When reviewing a diff, grep callers of changed signatures, error variants, and shared state across the workspace.

### 2. Priority order

1. **Must fix (soundness, cancellation, panics, security):** Unsound `unsafe`, missing `// SAFETY:` proofs, `MutexGuard` held across `.await`, cascading `.lock().expect(...)` on request-path caches, `tokio::select!` dropping half-finished state, `.unwrap()` or unchecked indexing or lossy casts reachable from external input, unbounded channels or decompression reads, `Eq`/`Ord`/`Hash` mismatches, non-constant-time token checks, or secrets leaked through `Debug`/`Serialize`.
2. **Should fix (domain types and error fidelity):** Swallowed error causes (`map_err(|_| ...)`), `anyhow` in public SDK signatures, catch-all `_ =>` arms hiding new internal enum variants, borrow-checker `.clone()` copies that drop later mutations, or string/boolean flags that belong in an enum or newtype.
3. **Consider (ergonomics and cleanup):** `&String` or `&Vec<T>` parameters, avoidable allocations in measured hot loops, dead code, or missing regression tests on branching logic.

### 3. Report structure

Every finding requires a concrete input, concurrency interleaving, or caller path that fails. Skip style preferences.

Number findings `1..N` across the whole report so the reader can reference them by number:

```markdown
### 1. <Short failure title> (`src/file.rs:42`)
- Consequence: One or two sentences naming the trigger and what breaks.
- Fix: Minimal code snippet showing only the changed lines.
```

Close with two or three specific strengths worth keeping and a one-line verdict.

---

## Part 2: Porting to Rust

Port observable behavior instead of copying the source language's structure. C translated into raw pointers or Python translated into `HashMap<String, Value>` keeps the original bugs and fights the borrow checker.

### 1. Pin behavior and tests first

List every public entry point, its inputs and outputs, and its edge cases: empty inputs, tie-breaking, rounding, integer limits, time zones, and UTF-8 handling. Separate real behavior from source-language mechanics like `NULL` pointers, out-parameters, exception hierarchies, and module globals.

Write the Rust tests before writing the implementation, keeping a clear 1:1 map to the original test suite. Preserve odd observable behavior by default and list suspected upstream bugs in the notes so the user can choose whether to change them.

### 2. Common translation traps

| Source pattern | Rust target | Trap to check |
| :--- | :--- | :--- |
| C `malloc`/`free`, out-pointers, `-1`/`errno` | Owned types, return structs/tuples, `Result<T, Error>` | Drop fixed C buffer limits unless truncation is part of the spec |
| Python `dict` | `IndexMap` or `Vec<(K, V)>` if order is visible; `HashMap` if unordered | Python `dict` preserves insertion order; `HashMap` randomizes order per run |
| Python unbounded `int` or JS `number` (`f64`) | Sized integer (`i64`, `u64`, `i128`) with `checked_*`, or `f64` | Silent integer overflow or `f64` precision loss above $2^{53}$ |
| Closed string sets or bit flags (`"pending"`, `0x04`) | Exhaustive `enum` (`FromStr`/`Display`) or `bitflags!` | Case or whitespace tolerance on wire inputs |
| Exceptions, Go `(val, err)`, TS `null \| undefined` | `Result<T, E>` and `Option<T>` | Collapsing distinct error cases into plain strings |
| Mutable globals and singletons | Owned state struct passed explicitly | Shared mutable state across parallel Rust tests |

### 3. Keep scope proportional

Use Rust's standard library (`str::lines`, `trim`, `sort_by_key`) instead of reimplementing Python's or C's runtime helpers. Note exotic Unicode or locale differences unless the workload requires exact quirk matching. Expose only the API callers need plus standard Rust traits (`Debug`, `Clone`, `PartialEq`, `Error`), verify with `cargo test` and `cargo clippy --all-targets -- -D warnings`, and list deliberate behavioral differences at the end.
