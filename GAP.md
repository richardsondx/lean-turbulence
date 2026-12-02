# GAP, lean-turbulence

One line per unproved hypothesis. Each line names a paper and a theorem, or the word open.

- G1: Coexisting energy and enstrophy cascades in two-dimensional quantum turbulence: the two flux directions and their coexistence range. Source: open. Status: stated in Lean as a recorded schema form, EnergyCascadeStatement, with `CascadeClass` as a parameter, not proved. Commons id: PC-000744.
- G2: A first-principles prediction of intermittent velocity scaling in turbulence. Source: Kolmogorov 1962 names the refined similarity class; a first-principles prediction of the exponents stands open. Status: stated in Lean as a recorded schema form, IntermittencyStatement, with `IntermittencyClass` as a parameter, not proved. Commons id: PC-000715.
- G3: A predictive statistical closure for incompressible turbulence. Source: open. Status: not built here. No closure or statistical layer is defined in this file. Commons id: PC-000714.
- G4: Global stability of plane Couette flow at every Reynolds number, as a bench proof class. Source: Romanov 1973 proves asymptotic stability of plane Couette flow at every Reynolds number, by the energy method; the bench proof class stands open in Lean. Status: stated in Lean as a recorded schema form, CouetteStabilityStatement, with `CouetteClass` as a parameter, not proved. Bench id: couette-global-stability.
- G5: Optimal wall-to-wall heat transport and its branch structure. Source: open. Status: stated in Lean as a recorded schema form, WallTransportStatement, with `TransportClass` as a parameter, not proved. Bench id: wall-transport-branching.
- G6: Universality of the logarithmic mean-velocity law at smooth walls, and directed-percolation scaling at the onset of sustained pipe and channel turbulence. Source: open. Status: not built here. Commons ids: PC-000740, PC-000741.
- G7: The link from the recorded algebra of this file to the flow layer: from fluxes, spectra, and scale values as real numbers, to solutions of the Navier-Stokes equations and their statistics. Source: open in Lean. The fluid regularity library of this program holds the recorded regularity layer and is named as background. The recorded class is proved in this file. The flow layer is not built here.

## Non-claims

- This library proves recorded algebra in the problem-level class: cascade flux positivity and doubling, spectrum positivity, doubling, and additivity, Kolmogorov scale value positivity and viscosity growth, Reynolds number positivity and doubling, and flatness positivity.
- It states the energy cascade class, the intermittency class, the Couette global stability class, and the wall-to-wall transport class as recorded schema forms. It does not prove them.
- It does not build a cascade, a scaling law, a stability proof, or an optimal transport branch.
- It does not rebuild any Physlib field. Physlib holds no turbulence file. It does not rebuild the fluid regularity library of this program, which holds the regularity layer.
