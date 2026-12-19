# Autonomous SFT Turing Tape & Integrated Halting Problem Resolution

> **Zero axioms. Zero semantic zero. Zero external head pointers. Zero irreversible erasure.**  
> A constructive **Autonomous Smithian Fold Theory (SFT) Turing Tape** with **Three-Layer Integrated Halting Problem Resolution**, formally proved in **Lean 4.35.0** and executed live in self-compiled plain-English **FoldProse**.

- **Author:** Maria Smith · Ernos Labs (ORCID: [0009-0006-4259-6932](https://orcid.org/0009-0006-4259-6932))
- **Paper (Zenodo FP-2, Version 1.0):** [10.5281/zenodo.25264127](https://doi.org/10.5281/zenodo.25264127) (Concept DOI: [10.5281/zenodo.25264126](https://doi.org/10.5281/zenodo.25264126)) · [paper/SFT_PAPER.pdf](paper/SFT_PAPER.pdf)
- **Claim ID:** `SFT-COMP-FOLDPROSE-TAPE-001` (Five-Gate `SFT.Engine` admitted · Unique survivor `TP-CAND-00` · 520 live canonical SHA-256 digests)
- **Interactive Demos:** [ErnosLabs.com](https://ErnosLabs.com)
- **Companion Repositories:** [FoldProse](https://github.com/MettaMazza/FoldProse) (Concept DOI [10.5281/zenodo.25249866](https://doi.org/10.5281/zenodo.25249866)) · [SFT-v4-LEAN-VERIFIED](https://github.com/MettaMazza/SFT-v4-LEAN-VERIFIED) (DOI [10.5281/zenodo.25120662](https://doi.org/10.5281/zenodo.25120662))
- **Contact:** [Maria.smith.sftoe@gmail.com](mailto:Maria.smith.sftoe@gmail.com) · SFT Discord: [discord.gg/QCNkzq6kZC](https://discord.gg/QCNkzq6kZC)

---

## Monistic Foundation

Smithian Fold Theory (SFT) is a single unified monistic mathematical model derived from `SFT-ROOT-THERE-IS-NO-NOTHING` with zero classical axioms. Its physical derivations are formally proved in Lean 4 and independently validated blind against CODATA 2022 and experimental measurements ([10.5281/zenodo.25120662](https://doi.org/10.5281/zenodo.25120662)). Built strictly on the exact same zero-axiom substrate, this Autonomous SFT Turing Tape and Integrated Halting Problem Resolution provide direct cumulative constructive computational proof and supporting evidence for that unified model. `Main.lean` (456 lines) and `leanc` sit strictly outside all 24 pure proof modules as a one-way host OS / hardware compatibility bridge.

---

## Headline Verified Theorems (Zero Axioms)

Audited simultaneously via Lean `collectAxioms` across all **24 pure modules (46,035 lines · 8,300 declarations · 0 axiom violations · 0 warnings)**; the two new autonomous tape modules contribute **2,525 lines** and **440 declarations** (`0 propext`, `0 Classical.choice`, `0 Quot.sound`, `0 Lean.ofReduceBool`, `0 sorryAx`):

1. **Single-Fraction Pointer-Free Autonomous Fold Tape (`SFT/Applications/FoldProse/AutonomousTape.lean`)**:
   - `tapeEncode_exact` (L233), `tapeShift_exact` (L240), `tapeUndo_fold` (L175), `tapeRecovery` (L211), `historicalTape_exact` (L244): every finite binary tape `bs` rewinds onto structural One (`1/1`) into a single reduced positive `Part` (e.g., `[1,1,0,1,1,1,0] <-> 111/128`) and shifts autonomously one cell per `foldPart` step with no head pointer and no zero blanks.
2. **Bidirectional Reversible Two-Fraction Turing Tape (`TapeReg := Part x Part`)**:
   - `stepLeft_stepRight` (L308), `stepRight_stepLeft` (L318), `tapeReversible_bothDirections` (L344), `readHead_writeHead` (L351), `writeHead_preserves_rest` (L358): exact two-sided `n`-step bijectivity with lossless local head mutation (`SFT-QUANTUM-REVX-TAPE-MACHINE-006`).
3. **Total Constructive 2-Adic Autonomous Halting Decider**:
   - `decideAutonomousTape_sound_complete` (L691): decomposes every `Part` denominator `q = 2^a * m` (`m` odd, `decomposeTwo_spec` L518); dyadic tapes (`m = 1`) halt strictly at `1/1` at exact step `a` (`dyadic_halts_at_one` L528); non-dyadic tapes (`m > 1`) provably never reach `1/1` (`nonDyadic_never_halts_at_one` L551) and enter an exact minimal periodic cycle of period `T = ord_m(2)` right at step `a` (`nonDyadic_exact_periodic_orbit` L575).
4. **Multi-State Reversible SFT Turing Machines & Certified Loop Non-Halting**:
   - `tmRunCertified_sound` (L1092) & `tm_repeat_never_halts` (L917): certifies halting (`tmIncrementer`, `tmParity2`) and proves perpetual non-halting for all `t : Nat` whenever a finite configuration repeats (`tmOscillator_loop_certified` L1157, `tmOscillator_never_halts` L1161 at `certifiedLoop 2 2`).
5. **Unified SFT Halting Reconciliation**:
   - `sft_halting_reconciliation` (L1181): proves simultaneously in one zero-axiom conjunction total autonomous-tape decidability, certified multi-state perpetual-loop non-halting, and SFT diagonal halting boundary exclusion (`SFT.Computation.HaltingBoundary.totalInternalPredictionExcluded`, `SFT-COMP-CBL-HALTING-001`).
6. **Five-Gate `SFT.Engine` Admission (`SFT/Applications/FoldProse/AutonomousTapeAdmission.lean`)**:
   - `tape_gate1_registration_pass`..`tape_gate5_controls_pass`, `tape_unique_survivor_is_tp00` (L1271), `tapeAllFiveGatesPass_true` (L1282), `verifyAll520TapeCanonicalHashes`: bound to 7 real `model_admitted` `COVERAGE.json` claims over a `2^8 = 256`-candidate Cartesian grammar with unique survivor `TP-CAND-00` and 520 live-verified canonical SHA-256 digests.

---

## Quick Start & Reproduction (Lean 4.35.0)

```bash
./scripts/build_all.sh       # Full 24-module zero-axiom audit (8,300 decls, 0 violations) + native boot0 link
./verify_fixpoint.sh         # All 7 fixpoint, 1,040 SHA-256, 3-demo parity & negative control checks
./demos/run_tape.sh          # Launch the interactive Autonomous SFT Turing Tape & Halting Explorer
./demos/play_demos.sh        # Launch the unified ErnosLabs.com interactive demo menu (all 3 demos)
```

### Interactive Modes in `demos/autonomous_turing_tape.fp`
- `tour` (`a`) — Guided 4-theorem showcase (`111/128`, `5/8` vs `3/20`, reversible roundtrip, certified perpetual oscillator)
- `encode` (`e`) — Encode any binary bitstring into a single positive fraction and animate autonomous Fold shifts back to `1/1`
- `halt` (`h`) — Live exact 2-adic halting decider for any positive fraction `p/q`
- `tape` (`t`) — Interactive bidirectional reversible two-fraction tape (`left`, `right`, `write0`, `write1`, `roundtrip`)
- `machine` (`m`) — Multi-state SFT Turing machine runner (Binary Incrementer, Even-Ones Parity, Perpetual 2-State Oscillator caught at `certifiedLoop 2 2`, and `SFT-COMP-CBL-HALTING-001` diagonal boundary)

---

## License

Copyright 2026 Maria Smith / Ernos Labs.

- **Code & software artifacts:** [Apache License 2.0](LICENSE) — free to use, modify, and distribute for any purpose with attribution (preserve [NOTICE](NOTICE)).
- **Papers, manuscripts, and documentation:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE-DOCS) — free to share and adapt for any purpose with credit to Maria Smith / Ernos Labs.

Third-party components, external datasets, and upstream dependencies retain their own terms.
