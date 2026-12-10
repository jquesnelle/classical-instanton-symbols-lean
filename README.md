# Uniform Exterior-Quotient Instanton Symbols for Three Classical Compact Symmetric-Space Families (Lean 4)

Standalone Palomar-ready Lean 4 (`module`-system) formalization.

- **Companion paper & verification record:** [NousResearch/math-and-science (`classical_instanton_symbols`)](https://github.com/NousResearch/math-and-science/tree/4b8b4f146622a6a6f1438a64589c05ccb72d5380/classical_instanton_symbols)
- **Target specification:** [`Challenge.lean`](Challenge.lean)
- **Verified proof entrypoint:** [`Solution.lean`](Solution.lean)
- **Comparator config:** [`comparator.json`](comparator.json)
- **Formalization metadata:** [`formalization.yaml`](formalization.yaml)

## Verified theorems

- `CartanClassicalInstantonSymbols.universal_Q1_criterion`: for any real subspace $K \subseteq \Lambda^2(\mathbb{R}^n)$ of two-forms, degree-one symbol cohomology vanishes at every nonzero covector $\xi \neq 0$ if and only if $K$ contains no nonzero decomposable two-form.
- `CartanClassicalInstantonSymbols.bdi_2q_obstruction`: for every $q \ge 3$ and every nonzero covector $\xi \neq 0$, $\mathrm{BDI}(2, q)$ satisfies $\dim H^2(\xi) \ge \binom{q+1}{2} - 2$, ruling out degree-two symbol exactness in every nonzero direction.
- `CartanClassicalInstantonSymbols.aiii_p2_p3_obstruction`: for every $q \ge 3$, $\mathrm{AIII}(2, q)$ admits a nonzero covector $\xi$ with $\dim H^2(\xi) \ge 2$, and $\mathrm{AIII}(3, q)$ admits a nonzero covector $\xi$ with $\dim H^3(\xi) \ge 5$.
- `CartanClassicalInstantonSymbols.cii_1q_complete_classification`: for $\mathrm{CII}(1, q) = \mathbb{H}P^q$, the degree-three quotient collapses at $q = 2$; at $q = 3$, the degree-four quotient collapses and exactness holds in degrees one and two at every nonzero covector; for every $q \ge 4$, exactness holds in degrees one through three at every nonzero covector.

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
