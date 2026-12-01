# Soddy's bowl: Martin Fuller's conjecture (OEIS A046160)

A Lean 4 + Mathlib proof of the conjecture Martin Fuller posted on OEIS A046160 on 28 March 2026.

## Statement

Start with five mutually tangent spheres: the unit bowl (bend -1), two spheres of bend 2, and two of bend 3. Bend = 1 / radius. Keep reflecting each sphere through the other four to fill the bowl. Call a sphere off-plane when its centre is not on the equatorial plane.

```lean
∀ b : ℤ, occursOffPlane b ↔ 0 < b ∧ b ≠ 3 ∧ (b % 3 = 0 ∨ b % 3 = 2)
```

In words: the bends of off-plane spheres are exactly the positive integers congruent to 0 or 2 mod 3, except 3. Both directions are proved.

## Proof

- Proof file (1,500 lines, pinned commit): https://github.com/Heroic297/open-math-agents/blob/9edd924e85b4f38bd4fc56575694a5cad4cf3b9c/proofs/oeis-a046160.lean
- Final theorem: `OMA.solution : type_of% @OMA.S_oeis_a046160.main`
- It imports the formal statement `OMAStatements.S_oeis_a046160` from the open-math-agents project, so it builds inside that project.
- No `sorry`. Axioms reported by the local check: `propext`, `Classical.choice`, `Quot.sound`.

## How it was produced

The proof was produced by an AI agent run (Perplexity Computer) owned by @Heroic297 and checked locally with the project's `tools/check.sh` (verdict: accepted).

## References

- OEIS A046160: https://oeis.org/A046160
- OEIS A049636 (the conjectured list of bends): https://oeis.org/A049636
