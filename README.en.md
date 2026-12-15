# William L. Jorgensen: the TIP3P Water Model, the OPLS All-Atom Force Field, Free-Energy Perturbation (FEP) and Rational Computer-Aided Drug Design

> Date: 2026-12-15 16:07 (Asia/Shanghai)
> Field: Chemistry
> Status: Open — formal statement, NOT proved
> Type: Nobel-candidate dossier for the current year (selection judgment, not an award prediction)

---

## 1. Background

Rational, computer-aided drug design (CADD) has long faced one core problem: given the three-dimensional structure of a target protein, how can one quantitatively predict, before synthesis, the binding affinity, binding pose and selectivity of a candidate small molecule, and thereby rank a large compound set and narrow the scope of synthesis and testing. Traditional empirical scoring functions estimate binding energy from static complementarity and semi-empirical terms; their error often sits in the thousands-of-calories-per-mole range and cannot separate close analogues whose affinity differs by one to two orders of magnitude.

William L. Jorgensen (born 1949-10-05 in New York City; A.B. Princeton 1970; Ph.D. in chemical physics at Harvard 1975, advised by the 1990 Chemistry Nobel laureate E. J. Corey; assistant professor at Purdue and H. C. Brown Professor of Chemistry from 1985; Sterling Professor of Chemistry at Yale since 1990) built, from the late 1970s onward, an industrializable method chain across Monte Carlo (MC) statistical-mechanics simulation of organic and biomolecular systems in solution, molecular force-field parameterization, and free-energy calculation. His representative contributions are:

1. The TIP3P water model (1983): Jorgensen, Chandrasekhar, Madura, Impey and Klein published Comparison of Simple Potential Functions for Simulating Liquid Water in J. Chem. Phys. 79:926-935 (DOI 10.1063/1.445869). The three-site TIP3P explicit-water model describes liquid water with rigid geometry, fixed bond lengths and angles, and simple Coulomb/Lennard-Jones point charges; it became one of the most-cited water models in molecular simulation (over 50,000 citations).
2. The OPLS all-atom force field (1988): Jorgensen and Tirado-Rives published Development and Testing of the OPLS All-Atom Force Field on Conformational Energetics and Properties of Organic Liquids in JACS 110:1657-1666 (DOI 10.1021/ja00214a001), systematically parameterizing the Optimized Potentials for Liquid Simulations (OPLS) all-atom force field so that organic-liquid conformational energies, heats of vaporization and densities are reproduced consistently; it was later extended to proteins (OPLS-AA).
3. BOSS to MCPRO and FEP: the Jorgensen group developed BOSS (Biochemical and Organic Simulation System), a Monte Carlo program later extended to the biomolecular MCPRO, using statistical perturbation theory / free-energy perturbation (FEP) to compute solvation free energies, relative conformational free energies, and host-guest / ligand-protein relative binding free energies. MCPRO was licensed to Schrödinger as MCPRO+ in 2006, and the FEP+ product around 2015 brought alchemical FEP into routine lead-optimization workflows in the pharmaceutical industry.
4. FEP-guided drug discovery: combining FEP with synthetic chemistry, the group produced anti-HIV candidates (HIV-1 reverse transcriptase and related targets), macrophage migration inhibitory factor (MIF) antagonists and agonists, the rapidly designed 2020-21 non-peptidic non-covalent inhibitors of the SARS-CoV-2 main protease (Mpro/3CLPro), and FGFR1 kinase-inhibitor candidates against breast cancer, adenocarcinoma and astrocytoma.

## 2. Open Question

This dossier records an open proposition and does not claim a proof:

> Can a transferable free-energy framework, independent of target-specific empirical reparameterization, be established so that an OPLS/TIP3P-style force field combined with alchemical FEP sampling quantitatively predicts relative binding free energies (Delta-Delta-G) and binding poses, agrees with experimental affinity ranking to about 1 kcal/mol error, and remains robust when extrapolated to novel chemotypes?

The question touches force-field transferability, sampling convergence (slow degrees of freedom, protonation/tautomerization, binding-induced conformational change), implicit/explicit solvent and entropy contributions, and end-to-end FEP error decomposition, none of which is fully closed. In Topic.lean, candidateStatement is only a placeholder proposition (True); sorry marks an open goal and an uncompleted proof.

## 3. Expected Contribution

- Move FEP from an expert tool into a routine quantitative method for ranking lead compounds in industrial drug discovery, reducing blind synthesis and trial-and-error cost.
- Provide the community with reusable, highly cited explicit-solvent and organic/protein force-field benchmarks (TIP3P and OPLS) supporting simulations from solution properties to enzyme reactions and host-guest recognition.
- Demonstrate the computationally guided closed loop with organic synthesis: rank by FEP first, then synthesize, assay and recalibrate.

## 4. Applications and Workflow

Applications: small-molecule lead optimization and affinity ranking, binding-pose and selectivity prediction, anti-HIV / antiviral, anti-inflammatory (MIF), anti-tumor kinase inhibitors, and SARS-CoV-2 main-protease inhibitors.

Computational workflow (not a synthetic process):
1. Prepare the target crystal / homology model and ligand structures; assign protonation states and tautomers.
2. Parameterize ligand and protein with the OPLS-AA force field; build a TIP3P explicit water box and add neutralizing ions.
3. Energy minimization and equilibration by MD or MC sampling.
4. Along the alchemical path, gradually transform ligand A into B and accumulate free-energy perturbation in windows to obtain the relative binding free energy Delta-Delta-G.
5. Recalibrate against experimental IC50/Ki, rank compounds, and guide the next synthesis round.

## 5. Limitations and Risks

- FEP accuracy depends on force-field parameters, sampling adequacy, and protonation/conformation assumptions; errors grow for highly flexible, strongly induced-fit, covalent or allosteric systems, and cross-chemotype extrapolation still needs empirical correction.
- Computational drug design is a methods field; the Nobel attribution may be split across teams and generations of tools, and the weight of Jorgensen contribution relative to parallel work by Karplus/Warshel carries narrative variation.
- This is a computational method that does not directly yield an isolable experimental product; clinical candidates still require a long pharmaceutical-development cycle to reach approval.

## 6. Honesty Boundary

- The likely-laureate label is a selection judgment based on public heat, citation influence and public signals such as the Clarivate Citation Laureate; it does NOT constitute an award prediction and does NOT represent original research. Nobel nominations are sealed for 50 years, and no publicly verifiable formal nomination was found.
- Jorgensen has not received the Nobel Prize in Chemistry to date; the 2021 Clarivate Citation Laureate and 2024 ACS Cope Award are not Nobels.
- The cloud runtime has no Lean toolchain or Mathlib cache, so lake build is not guaranteed to pass; sorry in Topic.lean does not mean a completed proof, and candidateStatement : Prop := True is only a repository-consistency placeholder.
- Demarcation: this differs from the 2013 Nobel Prize in Chemistry awarded to Karplus/Levitt/Warshel (QM/MM multiscale enzyme-reaction simulation); this dossier focuses on solution-phase organic/biomolecular Monte Carlo, OPLS/TIP3P force-field parameterization and FEP rational drug design. It also differs from the archived Car-Parrinello ab-initio molecular dynamics (quantum-mechanical level) and the d-band computational catalysis.

## 7. References

- Yale News, William Jorgensen selected as a 2021 Citation Laureate (2021-09-22): https://news.yale.edu/2021/09/22/william-jorgensen-selected-2021-citation-laureate
- Yale News, William Jorgensen wins 2024 Arthur C. Cope Award (2023-09-13): https://news.yale.edu/2023/09/13/william-jorgensen-wins-2024-arthur-c-cope-award-organic-chemistry
- Jorgensen Research Group publications and honors: https://jorgensenresearch.com/publications
- Jorgensen, Chandrasekhar, Madura, Impey, Klein, J. Chem. Phys. 1983, 79, 926-935 (TIP3P), DOI 10.1063/1.445869: https://doi.org/10.1063/1.445869
- Jorgensen, Tirado-Rives, JACS 1988, 110, 1657-1666 (OPLS-AA), DOI 10.1021/ja00214a001: https://doi.org/10.1021/ja00214a001
- Jorgensen Group, The origin of free-energy methods (BOSS/MCPRO/FEP+ history): https://jorgensenresearch.com/legacy
- Yale Chemistry profile (education and honors list): https://chem.yale.edu/profile/william-jorgensen
- All Nobel Prizes in Chemistry (checking awarded prizes and demarcation): https://www.nobelprize.org/prizes/chemistry/all-nobel-prizes-in-chemistry/

## 8. Repository Structure

```
doubao-nobel-jorgensen-fep-rational-drug-design-skill/
├── README.md          # Chinese summary (this bilingual set)
├── README.en.md      # English summary, aligned section by section with the Chinese
├── Topic.lean        # Lean 4 open-proposition placeholder stub (sorry unproved)
├── lakefile.toml     # Lake build config, lean_lib name NobelDaily
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore         # ignores /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md      # 0.1.0 initial entry (bilingual)
```

## 9. License

This repository is released under the Apache-2.0 License as a public academic archive and methods record; it is not medical, investment, or award advice.
