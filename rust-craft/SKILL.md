---
name: rust-craft
description: >
  Opinionated Rust engineering, review, and porting skill for workspaces,
  async services, FFI boundaries, and published crates. Use when writing,
  refactoring, reviewing, porting, or configuring lints for Rust code (.rs,
  Cargo.toml, clippy, tokio, axum, unsafe).
---

| Version | Summary |
| :--- | :--- |
| `20261130.02` | Align prose and formatting with `tsella/skills` language rules. |
| `20261130.01` | Initial opinionated Rust skill. |

# Rust craft

Write Rust that encodes domain invariants in types and keeps internal workspaces simple.

## Three crate kinds

Most Rust guides split code into library versus application. That two-way split breaks multi-crate workspaces because internal crates get buried under SemVer ceremony meant for `crates.io`. Pick rules by who depends on the crate:

| Crate kind | Error type | Enums and visibility | Signatures and docs |
| :--- | :--- | :--- | :--- |
| Published SDK (`crates.io`) | `thiserror` enum or opaque struct (`Error + Send + Sync + 'static`); never `anyhow` | Private fields; `#[non_exhaustive]` on evolving public enums; sealed traits when needed | General borrows (`&str`, `&[T]`, `impl AsRef<Path>`); `///` plus `# Errors`, `# Panics`, `# Safety` |
| Internal workspace crate | Focused `thiserror` enum per domain | Exhaustive enums by default (no `#[non_exhaustive]`, no catch-all `_ =>` arms); `pub(crate)` first | Concrete `&str` and `&[T]`; document invariants and reasons, skip `/// Returns the id` filler |
| Binary or service | `anyhow` or `eyre` with `.context("...")` at I/O edges, or HTTP error mappers | Private modules; concrete state structs | Concrete types; parse config once at startup into immutable state |

Inside your own workspace, exhaustive `match` catches unhandled cases at compile time. Adding `#[non_exhaustive]` and `_ =>` wildcards to internal enums turns compile errors into silent runtime fallthroughs.

## Parse at the boundary

Model valid states directly in types. Replace correlated `Option` fields with data-carrying enums. Wrap distinct units and identifiers (`Kilograms(f64)`, `Sha256Hex`) in validated newtypes using `TryFrom` or `FromStr`, keep the inner field private, and omit infallible `From` from raw primitives.

Avoid ambiguous boolean arguments. Never put two booleans in one signature (`render(true, false)`) or pass an opaque mode flag (`sync(true)`). Use a two-variant enum (`SyncMode::Commit`, `SyncMode::DryRun`) instead. A single clear setter (`set_enabled(&mut self, enabled: bool)`) or a five-line private helper is fine; skip extra enums when the call site already reads clearly.

Keep `Eq`, `Ord`, and `Hash` consistent. If you hand-write `Ord` or `PartialEq`, hand-write `Hash` over the exact same fields so `HashMap` and `BTreeMap` stay sound. Place `#[derive(Clone, Debug)]` on generic structs without repeating trait bounds on the `struct` header.

Match conversion prefixes to cost: `as_*` borrows for free, `to_*` allocates or computes, and `into_*` consumes `self`. Drop `get_` prefixes on getters.

## Ownership without reflexive `.clone()`

A `.clone()` added only to quiet the borrow checker creates a silent copy whose later mutations are lost. Try these steps in order before cloning:

1. Accept borrowed slices at function boundaries: `&str` instead of `&String`, `&[T]` instead of `&Vec<T]`, and `Option<&T>` instead of `&Option<T>`. Take owned `T` by value only when storing or consuming it.
2. Move values out of `&mut` references with `std::mem::take`, `std::mem::replace`, or `Option::take` during state transitions.
3. Split large structs along borrow lines. The compiler tracks disjoint field borrows inside one function body (`&self.config` alongside `&mut self.cache`), while `&mut self` methods lock the whole struct.
4. Narrow read borrows into a short block or local value before taking `&mut`.
5. Wrap shared service state in `Arc<Inner>` and call `Arc::clone(&svc)` so reference-count copies stay distinct from heap clones.

## Errors, panics, and lock poisoning

Do not call `.unwrap()` outside tests. Propagate failures with `?`, match explicitly (`let Some(v) = opt else { return ... };`), or call `.expect("invariant: <reason>")` when a state is unreachable by construction.

Handle lock poisoning according to what the lock protects. In an `axum` or `tokio` server, calling `.lock().expect("poisoned")` on a rate-limiter map or telemetry buffer lets one panicking request crash every subsequent request. Prefer `parking_lot::Mutex`, or recover with `unwrap_or_else(|e| e.into_inner())` when the guarded value is a cache, counter, or append-only buffer that cannot sit half-mutated. Fail closed only when a mid-write panic could corrupt a multi-field financial, clinical, or cryptographic invariant.

Use synchronous `std::sync::Mutex` or `parking_lot::Mutex` for fast in-memory state. Keep lock scopes to a few lines, never call user closures under a lock, and never hold a synchronous guard across `.await`. Reserve `tokio::sync::Mutex` for locks that must span async I/O.

## Async cancellation, resource bounds, and secrets

Any Rust future can stop at any `.await` when a client disconnects, a timeout fires, or another `tokio::select!` branch wins. Keep non-cancel-safe operations out of `tokio::select!` loops unless you pin and resume the same future across iterations. Release concurrency permits, active-stream counters, and temp files with RAII drop guards bound to a variable name (`let _permit = acquire();`), because `let _ = acquire();` drops the guard immediately.

Bound every external input:

- Use bounded channels (`mpsc::channel(N)`) on request paths so backpressure works; avoid `unbounded_channel`.
- Cap stream and decompression readers with `.take(MAX_BYTES + 1)` before `read_to_end` (`flate2`, `zstd`, multipart bodies).
- Clamp untrusted length prefixes before `Vec::with_capacity(len.min(MAX_CAP))`.
- Move CPU-heavy work over ~100 microseconds (hashing, PDF or image parsing, compression, large SQLite scans) onto `tokio::task::spawn_blocking`.

Protect secrets in logs and memory. Write a custom `Debug` implementation that prints `"<redacted>"` on structs holding API keys, tokens, or private health/user records, and store key bytes in `zeroize::Zeroizing` or `secrecy::SecretString`. Compare bearer tokens and MACs in constant time (`subtle::ConstantTimeEq`).

Keep `unsafe` inside the smallest private module that upholds its invariant, turn on `unsafe_op_in_unsafe_fn = "warn"`, and write a `// SAFETY:` proof on every `unsafe` block and `# Safety` docs on every `unsafe fn`. For numeric conversions, enable `cast_possible_truncation`, `cast_sign_loss`, and `cast_possible_wrap` instead of banning harmless widening `as` casts.

## Lints and verification

Use `#[expect(clippy::lint_name, reason = "...")]` on the narrowest item (Rust 1.81+) so stale suppressions warn automatically. Keep `#![deny(warnings)]` out of source files and pass `-D warnings` in CI instead.

Test observable behavior, round-trips, idempotency, and boundary cutoffs. Before handing code back, run:

```bash
cargo fmt --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace
```

## References

- Read [references/review-and-port.md](./references/review-and-port.md) when reviewing Rust code or porting C, C++, Python, Go, or TypeScript to Rust.
- Read [references/workspace-lints.toml](./references/workspace-lints.toml) when configuring `[workspace.lints]` and `clippy.toml`.
