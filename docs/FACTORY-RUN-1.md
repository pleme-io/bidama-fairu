# FACTORY-RUN-1 — mutation-gated test generation (2026-12-08)

The software factory's first production run: ergo (global.amazon.ergo-1.0,
akeyless-development Bedrock, via bidama-sodan) wrote a test; a mechanical
gate judged it; heni's ratio rose.

## The loop, as run

| Step | Result |
|---|---|
| Baseline (2 authored mutations) | 2/2 caught — no survivors to kill |
| Authored new faults (3 batches, 15 injected) | 9 packages swept fully-caught first; of 15 authored: 11 caught immediately, 2 authoring noise (discarded), **1 proven equivalent** (`relative`'s redundant bound: out-of-range `to[i]` reads nil and `==` is false — verified before spending tokens), **1 genuine survivor** |
| Survivor | "relative of two equal paths answers a dot" — no test asserted `relative(x, x) == ""` |
| ergo attempt 1 (427 in / 244 out, 1992 ms, 1159 micros) | REJECTED at the parse gate: `do` block (prompt had not shown blue's test form) |
| ergo attempt 2 (retry, corrected syntax) | **accepted** |
| Gate: no regression | 26/26 green (25 prior + 1 new) |
| Gate: kills the mutant | exactly 1 failure under the fault (the new test) |
| Gate: heni ratio rises | 2/2 → **3/3 caught** |

## Cost

2 consultations, 1159 + ~1300 micros ≈ **$0.0025 total**. Budget cap $5.
No escalation needed (the frontier rung never fired).

## The accepted artifact

    test "relative returns an empty string when path and base are the same"
      assert relative("docs/guide.md", "docs/guide.md") == ""
    end

Generated verbatim by ergo; gated mechanically; landed beside its kin.
