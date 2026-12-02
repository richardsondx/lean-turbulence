# lean-turbulence

[![Lean](https://github.com/richardsondx/lean-turbulence/actions/workflows/lean.yml/badge.svg)](https://github.com/richardsondx/lean-turbulence/actions/workflows/lean.yml)
[![Lean 4](https://img.shields.io/badge/Lean-v4.36.0-blue)](https://github.com/leanprover/lean4/releases/tag/v4.36.0)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)


Turbulence in Lean. The library builds the recorded problem-level layer of turbulence: the cascade energy flux is recorded as E / t, the energy spectrum value as C * e / k, the Kolmogorov scale value as nu^3 / eps, the Reynolds number as U * L / nu, and the flatness factor as m4 / m2^2. It proves cascade flux positivity and doubling, spectrum positivity, doubling, and additivity, Kolmogorov scale value positivity and viscosity growth, Reynolds number positivity and doubling, and flatness positivity. It states the energy cascade class, the intermittency class, the Couette global stability class, and the wall-to-wall transport class as recorded schema forms with named parameters. No cascade, intermittency, stability, or transport result of that layer is proved. Lean checks every theorem.

## Part of Physics in Lean

This project is part of [Physics in Lean](https://github.com/richardsondx/physics-in-lean). Physics in Lean builds the Lean libraries that physics needs. Lean checks every definition in the program.

## Where it sits

| **UPSTREAM** · [Mathlib](https://github.com/leanprover-community/mathlib4) ↑ |
| --- |
| Mathlib gives the base: manifolds, analysis, and algebra. This project builds on that base. |
| **THIS PROJECT** |
| A Tier 1 pilot. It builds on Mathlib v4.36.0. It states its problems at the level of the recorded problem-level class: cascade flux algebra, spectrum algebra, and scale algebra, with the flow layer as recorded schema forms. Physlib holds zero files on turbulence. This pilot builds the missing problem-level layer only, which Physlib does not hold. The fluid regularity library of this program is named as background: it holds the recorded regularity layer of the Navier-Stokes equations. |
| **ADJACENT** · [Physlib](https://github.com/leanprover-community/physlib) → · [CSLib](https://github.com/leanprover/cslib) → |
| Physlib is the community physics library in Lean. CSLib is the community computer science library in Lean. This project is separate from both. Physlib holds zero files on turbulence, Kolmogorov spectra, intermittency, energy cascades, Couette flow, and Reynolds numbers. The Mathlib hits for the name Kolmogorov are probability theory files, not turbulence files. The fluid regularity library of this program holds the recorded regularity layer. This library records the turbulence layer on top of it. The two layers are separate. |

## Status

Pilot done. Tier 1, 2 Dec 2026, independent checker verdict v01.

Audit, 2 Dec 2026: turbulence 0 files in Physlib, 0 in Mathlib. Turbulent 0 and 0. Kolmogorov 0 in Physlib, 13 in Mathlib, all probability theory files. Intermittency 0 and 0. Energy cascade 0 and 0. Couette 0 and 0. Reynolds number 0 and 0. Structure function 0 and 0. Energy spectrum 0 and 0. No Physlib or Mathlib file holds a cascade flux, a turbulence spectrum, or a flatness factor.

## What Lean has checked

Ten named theorems, all inside the axiom allowlist. Each one depends on exactly these axioms: propext, Classical.choice, Quot.sound.

- `energyFlux_pos` in [lean/Turbulence.lean](lean/Turbulence.lean): the cascade energy flux is positive at positive data. The positivity of E and of t are hypotheses of the theorem.
- `energyFlux_double_E` in [lean/Turbulence.lean](lean/Turbulence.lean): doubling the energy doubles the cascade energy flux. The transfer time is nonzero, a hypothesis of the theorem.
- `spectrum_pos` in [lean/Turbulence.lean](lean/Turbulence.lean): the spectrum value is positive at positive data. The positivity of C, of e, and of k are hypotheses of the theorem.
- `spectrum_double_e` in [lean/Turbulence.lean](lean/Turbulence.lean): doubling the dissipation value doubles the spectrum value.
- `spectrum_add_e` in [lean/Turbulence.lean](lean/Turbulence.lean): the spectrum value is additive in the dissipation value.
- `kolmogorovScale_pos` in [lean/Turbulence.lean](lean/Turbulence.lean): the Kolmogorov scale value is positive at positive data. The positivity of nu and of eps are hypotheses of the theorem.
- `kolmogorovScale_double_nu` in [lean/Turbulence.lean](lean/Turbulence.lean): doubling the viscosity multiplies the Kolmogorov scale value by 8. The dissipation value is nonzero, a hypothesis of the theorem.
- `reynoldsNumber_pos` in [lean/Turbulence.lean](lean/Turbulence.lean): the Reynolds number is positive at positive data. The positivity of U, of L, and of nu are hypotheses of the theorem.
- `reynoldsNumber_double_U` in [lean/Turbulence.lean](lean/Turbulence.lean): doubling the velocity doubles the Reynolds number.
- `flatness_pos` in [lean/Turbulence.lean](lean/Turbulence.lean): the flatness factor is positive at positive data. The positivity of m2 and of m4 are hypotheses of the theorem.

Four statements sit in the same file, stated and not proved:

- `EnergyCascadeStatement`: a recorded schema form of the energy cascade class, Commons PC-000744. `CascadeClass` is a parameter that marks a flux value as a cascade flux of the two-dimensional quantum turbulence class in the recorded class. The schema says a positive flux value exists in the recorded class.
- `IntermittencyStatement`: a recorded schema form of the intermittency class, Commons PC-000715. `IntermittencyClass` is a parameter that marks an exponent value as an intermittent velocity scaling exponent in the recorded class. The schema says a positive exponent value exists in the recorded class.
- `CouetteStabilityStatement`: a recorded schema form of the Couette global stability class, bench task couette-global-stability. `CouetteClass` is a parameter that marks a Reynolds value as a Reynolds number at which plane Couette flow is globally stable in the recorded class. The schema says a positive Reynolds value exists in the recorded class.
- `WallTransportStatement`: a recorded schema form of the wall-to-wall transport class, bench task wall-transport-branching. `TransportClass` is a parameter that marks a transport value as an optimal wall-to-wall heat transport value in the recorded class. The schema says a positive transport value exists in the recorded class.

Lean exits 0, no sorry, no admit.

## What this project covers

- The recorded cascade class: energy flux positivity and doubling.
- The recorded spectrum class: spectrum value positivity, doubling, and additivity in the dissipation value.
- The recorded scale class: Kolmogorov scale value positivity and viscosity growth, Reynolds number positivity and doubling, flatness positivity.
- Recorded schema forms, in Lean, of the energy cascade class, the intermittency class, the Couette global stability class, and the wall-to-wall transport class.

## What this project does not claim

- It does not build an energy cascade and it does not predict an intermittency exponent.
- It does not prove global stability of Couette flow and it does not build an optimal transport branch.
- It does not build a statistical closure for turbulence.
- It does not rebuild the fluid regularity library of this program. That library holds the regularity layer.

Those items stay open. See [GAP.md](GAP.md).

## How to build and check it

Baseline: Lean v4.36.0, Mathlib v4.36.0.

```bash
lake build Turbulence
```

Exit 0, no sorry. The check script in the expansion kit compiles lean/Turbulence.lean against the pinned Mathlib and prints the axioms.

Every file must pass with exit 0. Every file must have no sorry. Every file may use only three axioms: propext, Classical.choice, and Quot.sound.

## The rules

- Every item needs Lean exit 0, no sorry, and only three axioms: propext, Classical.choice, and Quot.sound.
- A definition with no theorem is a definition. We label a theorem about algebra as algebra.
- We claim no proof unless Lean checks it. Each gap file lists every hypothesis with no Lean proof. For each one, it names the paper and theorem that prove it in mathematics. If no paper proves it, the file says `open`.
- AI tools draft the Lean code. Lean checks every claim. An independent judge pass checks each claim against the files. A human approves each push.

## Prior work

Physlib holds zero files on turbulence, Kolmogorov spectra, intermittency, energy cascades, Couette flow, and Reynolds numbers. Mathlib holds none of these topics as physics: its Kolmogorov files are probability theory. This project builds the recorded problem-level class and proves its first theorems. The audit is in the expansion run workspace, file evidence/audit-z3.txt.

## Citing the project

To cite this library, use:

```bibtex
@misc{lean-turbulence,
  author = {Dackam, Richardson and the Physics in Lean community},
  title = {lean-turbulence: Turbulence in Lean},
  year = {2026},
  publisher = {GitHub},
  journal = {GitHub repository},
  howpublished = {\url{https://github.com/richardsondx/lean-turbulence}},
}
```

Cite the hub for the program as a whole. Cite this repo for this library only.

## Author

Richardson Dackam, independent researcher, Toronto, Canada.
LinkedIn: https://linkedin.com/in/richardsondx
X: https://x.com/RichardsonDx

## License

MIT. See LICENSE.
