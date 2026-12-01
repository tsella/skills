| Version | Summary |
| :--- | :--- |
| `20261201.02` | Document `ama` fallback in `pushback` when `grill-me` is unavailable. |
| `20261201.01` | Add `pushback` skill for critical evaluation and `grill-me` motivation discovery. |
| `20261130.01` | Initial README documenting the skills and language rules in `tsella/skills`. |

# Skills

Personal collection of agent skills and writing rules for coding assistants.

## Skills

| Skill | When to use | What it does |
| :--- | :--- | :--- |
| [`ama`](./ama/SKILL.md) | Before building an ambiguous request, or on `/ama` | Asks at most five questions whose answers change the build, states defaults as assumptions, writes a short spec, and waits for approval. |
| [`pushback`](./pushback/SKILL.md) | When the user says "consider X", "you can use X", or proposes a tool or design | Evaluates proposals critically instead of treating them as axioms, tells the user plainly when an idea hurts the system, and uses `grill-me` (or [`ama`](./ama/SKILL.md) when `grill-me` is absent) to uncover the real problem before building. |
| [`redo`](./redo/SKILL.md) | After a messy first pass, or on `/redo` | Treats the first implementation as discovery, resets the working tree, and rebuilds cleanly from scratch with the edge cases already known. |
| [`rust-craft`](./rust-craft/SKILL.md) | Writing, reviewing, porting, or linting Rust code | Distinguishes published SDKs, internal workspace crates, and binaries. Covers domain types, zero-clone ownership, lock poisoning, async cancellation, resource caps, and [workspace lints](./rust-craft/references/workspace-lints.toml). |
| [`surgical-code`](./surgical-code/SKILL.md) | Writing features, fixing bugs, reviewing diffs, or auditing repos | Traces callers and data flow first, reuses existing code and platform primitives, parses inputs at trust boundaries, tracks `shortcut:` ceilings, and runs [on-call reviews and audits](./surgical-code/references/oncall-review-and-audit.md). |

## Writing and evidence rules

The [`language/`](./language/) folder holds standing rules that can be included in `AGENTS.md` or `CLAUDE.md`:

- [`LANGUAGE.md`](./language/LANGUAGE.md) enforces Simplified Technical English, Zinsser's brevity principles, and a ban list for machine-writing tells.
- [`RIGOR.md`](./language/RIGOR.md) requires matching every cited figure to its exact scope, unit, date, and primary source, and flagging unverified numbers inline.

## Install

Install an individual skill with the `skills` CLI:

```bash
npx skills add tsella/skills@ama -g
npx skills add tsella/skills@pushback -g
npx skills add tsella/skills@redo -g
npx skills add tsella/skills@rust-craft -g
npx skills add tsella/skills@surgical-code -g
```

Or clone the repository and copy the skill folders directly into `~/.agents/skills/` (or `~/.claude/skills/` for Claude Code):

```bash
git clone https://github.com/tsella/skills.git
mkdir -p ~/.agents/skills
cp -R skills/{ama,pushback,redo,rust-craft,surgical-code} ~/.agents/skills/
```
