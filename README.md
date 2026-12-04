# Type-Safe Monadic-Continuation Alpha-Beta Pruning in Standalone Lean 4 (`ARR-2026-79CS7K6ZE58JYRQ7` v2)

Standalone zero-Mathlib **Lean 4.36.0** mechanization (`AlphaBetaContV2.lean`, 1,628 lines, zero `sorry`, zero `native_decide`, zero `partial`, zero custom axioms; **20 audited primary theorems**: **14** strictly constructive in `⊆ {propext, Quot.sound}` + **6** adding only `Classical.choice`) paired with an AST-audited pure-integer zero-float Python verifier (`5,759` AST nodes, `0` violations) and a 6/6 passing adversarial red-team test suite.

## Five Mechanized Pillars (20 Audited Primary Theorems — 14 Constructive / 6 Classical)
1. **Type-Safe Non-Empty `GameTree`, Exact Minimax, Duality, and Bounds (4 theorems):** `leafCount_pos`, `minimax_bounds`, `minimax_neg_duality`, `minimax_swap_first_two` — eliminates v1's empty internal-node defect by construction (`maxNode c cs`, `minNode c cs`).
2. **Knuth–Moore (1975) Fail-Soft / Fail-Hard Soundness & Aspiration Search (4 theorems):** `knuth_moore_fail_soft_soundness` (all 3 fail-soft inequalities), `knuth_moore_fail_hard_clamp`, `abVal_full_window_exact`, `aspiration_search_exact`.
3. **Genuine Higher-Order `ReaderCont + callCC` Monadic Continuations (4 theorems):** `cont_and_readerCont_monad_laws`, `callCC_abort_law`, `abCPS_eq_abVal` (exact parametric equivalence across every answer type `r` and continuation `k : Int → r`), `abCPS_soundness_and_full_window` — closes v1's Reader/Cont decoupling gap.
4. **Ply-by-Ply Subgame Optimality (`IsOptimalPlay`) & Formal v1 Counterexample (3 theorems):** `isOptimalPlay_implies_followPath`, `abPlay_sound_and_optimal`, `v1_weak_cor2_counterexample` (formally proves path `[0, 0]` on `max(min(5, 1), 5)` reaches leaf `5 = minimax` yet fails `IsOptimalPlay`, whereas `abPlay` returns optimal `[1]`).
5. **Leaf-Count Instrumentation, Kernel-Certified Wikipedia 36→18 Tree, & Knuth–Moore Critical-Tree Complexity (5 theorems):** `abCount_val_and_bounds`, `wikipedia_36_leaf_kernel_certificate` (`leafCount = 36`, `minimax = 6`, `abCount = (6, 18)`, `abCPS = 6`, `abPlay = (6, [1, 0, 0, 0])`, `IsOptimalPlay`), `knuth_moore_critical_tree_exact_complexity` (`(k+1)^⌈d/2⌉ + (k+1)^⌊d/2⌋ - 1` vs `(k+1)^d`), `worst_case_adversarial_tree_exact_complexity` (`(k+1)^d` leaves), `quadratic_best_vs_worst_separation` (`2 b^m - 1 < b^(2m)`).

## Quick Verification
```bash
cd lean
lean -DwarningAsError=true -o AlphaBetaContV2.olean AlphaBetaContV2.lean
LEAN_PATH=. lean -DwarningAsError=true AuditAxioms.lean
cd ..
python3 scripts/verify_alphabeta_v2.py
python3 tests/test_redteam.py
```

## License & Citation
- Code & Lean 4 proofs: MIT (`LICENSE`)
- Manuscript PDF (`paper/ARR-2026-79CS7K6ZE58JYRQ7-v2.pdf`): CC-BY-4.0
- Author: Lluis Eriksson (Independent Researcher, Östersund, Sweden; `editor@airr.science`)
