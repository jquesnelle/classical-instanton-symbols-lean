# Uniform Exterior-Quotient Instanton Symbols for Three Classical Compact Symmetric-Space Families (Lean 4)

Standalone Palomar-ready Lean 4 (`module`-system) formalization.

- **Companion paper & verification record:** [NousResearch/math-and-science (`classical_instanton_symbols`)](https://github.com/NousResearch/math-and-science/tree/4b8b4f146622a6a6f1438a64589c05ccb72d5380/classical_instanton_symbols)
- **Target specification:** [`Challenge.lean`](Challenge.lean)
- **Verified proof entrypoint:** [`Solution.lean`](Solution.lean)
- **Comparator config:** [`comparator.json`](comparator.json)
- **Formalization metadata:** [`formalization.yaml`](formalization.yaml)

## Verified theorems

- `CartanClassicalInstantonSymbols.universal_Q1_criterion`
- `CartanClassicalInstantonSymbols.bdi_2q_obstruction`
- `CartanClassicalInstantonSymbols.aiii_p2_p3_obstruction`
- `CartanClassicalInstantonSymbols.cii_1q_complete_classification`

All theorems use only Lean's standard axioms (`propext`, `Classical.choice`, `Quot.sound`).

## Reproducing locally

```bash
lake exe cache get
lake build
export PATH="$(lean --print-prefix)/bin:$PATH"
lake comparator --paranoid
```

## License

MIT — see [LICENSE](LICENSE).
