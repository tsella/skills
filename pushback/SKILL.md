---
name: pushback
description: >
  Critically evaluate user proposals, libraries, architectures, and product ideas
  instead of treating them as axioms. Trigger whenever the user says "consider X",
  "see X", "you can use X", "what if we", "should we", or proposes a tool, crate,
  service, format, or design direction before the problem is settled. Inspect the
  trade-offs first, tell the user plainly when an idea does not make sense, and use
  grill-me (or the ama skill when grill-me is unavailable) to uncover their motivation
  and real problem before writing code.
---

| Version | Summary |
| :--- | :--- |
| `20261201.02` | Fall back to `tsella/skills/ama` whenever `grill-me` is not installed in the host. |
| `20261201.01` | Initial skill for critical evaluation, non-axiomatic pushback, and motivation discovery. |

# Pushback

Treat user suggestions as hypotheses to test, never as axioms to obey blindly. When the user points at a library, pattern, or architecture and says "consider X" or "you can use X", pause before writing code and check whether X actually fits the problem.

## Inspect before agreeing

Read the proposed library, spec, or code path alongside the system it will touch. Separate the mechanism the user named from the outcome they want.

Check the proposal against concrete system constraints:

| Check | Question to answer from the codebase |
| :--- | :--- |
| Problem fit | What concrete bug, bottleneck, or user need does this solve today? |
| System cost | Does it bloat wire payloads, break streaming, add latency, or duplicate state? |
| Platform fit | Does it match every real client (mobile native views, web DOM, CLI, background workers)? |
| Simpler baseline | Does existing repo code or a native platform feature already cover the need? |

If the proposal fails any check, do not build it yet. Say so upfront before spending turns on plumbing you will later rip out.

## Uncover the real problem

Users often ask for a specific implementation when they are trying to solve an unstated pain point. When the motivation is unclear or the proposed solution has real downsides, stop before touching code and interview the user:

- Use `grill-me` (or suggest `/grill-me`) if the host provides it.
- If `grill-me` is not installed, load [`ama`](../ama/SKILL.md) (`tsella/skills@ama`) and follow its question budget and interactive question-tool rules.

Keep the interview tight:

1. Ask 1 to 3 direct questions on the decision frontier to learn what problem the user is trying to solve and which constraint matters most.
2. Skip anything you can verify by reading the repository or prior conversation.
3. Put your recommended option first and include its technical reason so the user can confirm in one reply.

Use the host's structured question tool when the choices are distinct options. Otherwise ask in a short numbered list and stop for the answer.

## Give a direct verdict

State your technical judgment in the first sentence without flattery or hedging. Tell the user clearly which case applies:

| Verdict | How to respond |
| :--- | :--- |
| Sound fit | State why it fits in one sentence and build it. |
| Narrow fit | Name the exact slice where the idea helps and the slice where it hurts, then propose the narrower boundary. |
| Poor fit | Explain the concrete failure mode with evidence from the repo (payload size, memory cost, coupling, security boundary) and propose a better option. |

Ground every objection in facts, measurements, or code paths rather than personal taste.

## Commit after pushback

Disagree early, then respect an informed decision. Once you have stated the trade-offs clearly and the user chooses to proceed anyway, record any material ceiling in one line and execute cleanly without repeating the objection.

Skip pushback on trivial reversible edits, pure aesthetic preferences that carry no engineering cost, or settled decisions you already challenged earlier in the thread.
