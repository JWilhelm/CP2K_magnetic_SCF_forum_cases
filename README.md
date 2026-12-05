# Magnetic SCF cases from the CP2K Google Group that converge with Broyden mixing

This repository collects 15 spin-polarised SCF calculations from 12 threads of the [CP2K Google Group](https://groups.google.com/g/cp2k) (Dec 2023 - Dec 2026) in which users reported that the SCF did not converge. All 15 converge with one fixed Broyden mixing setting of the current CP2K master, without any tuning for the single system. For each system the repository holds the input as posted in the forum, the input that was run and its output.

## How the set was chosen

The set was fixed before the runs. Of the forum threads on magnetic SCF problems in this period, 32 cases had enough material to judge (input and structure). 14 of them were sensible and complete (no missing atoms, no broken structures; small omissions such as file names or paths were fixed), and they gave 17 SCF systems. **15 of 17 converge.** The 2 that were not reached are not in this repository:

- DyFe3(BO3)4, all-electron, 60 atoms: not converged after 1500 SCF steps; the residual stays at about 1e-4.
- bcc Fe(111) slab with r2SCAN, 144 atoms: not converged; cancelled after about 510 core-hours.

## The setting

Only the `&SCF` section of the user's input was changed: diagonalisation (`ALGORITHM STANDARD`), `SCF_GUESS ATOMIC`, `MAX_SCF 300`, `EPS_SCF` = the smaller of 1e-6 and the user's value, and

```
&MIXING
  METHOD BROYDEN_MIXING
  ALPHA 0.2
  BETA 0.5
  NBUFFER 32
  ALPHA_MAG 0.8
  BETA_MAG 0.0
&END MIXING
```

For GAPW inputs `GMIX_P T` is set in addition. The user's `ADDED_MOS`, smearing and `MULTIPLICITY` are kept. One energy calculation at the posted geometry is run (`RUN_TYPE ENERGY`, no `&MOTION` section). Two systems needed more than 300 steps and were continued from the restart file of step 300.

The total density and the magnetisation are mixed with one common Broyden history. This is in CP2K since [PR #6754](https://github.com/cp2k/cp2k/pull/6754) (merged on 3 Dec 2026).

## CP2K version

CP2K master, commit `0fa5e2d5b4`, plus PR #6754, which is identical to what is now in the current CP2K master. Any CP2K version that contains PR #6754 can be used.

## Folder layout

```
cases/<system>/
  run.inp                       input that was run (plus structure files it reads)
  run.out                       CP2K output of this run
  input_as_posted_in_forum/     the user's input, unchanged
  continuation_from_step_300/   run.inp and run.out of the continuation (ruo2_110_oer, fe2o3_co3o4)
```

`diff input_as_posted_in_forum/<file>.inp run.inp` shows every change.

## Table of all test cases

Energies are total energies in Hartree as printed by CP2K. The integrated absolute spin density is the integral of |n_up - n_down| over the cell, in electrons. The last column is explained below the table.

| system folder | thread | atoms | what the user saw | SCF steps | total energy (Ha) | integrated absolute spin density | lower state found by a start-configuration search (meV per cell) |
|---|---|---|---|---|---|---|---|
| [cr2o2](cases/cr2o2) | [SCF convergence issues in CP2K - oscillating energy behavior](https://groups.google.com/g/cp2k/c/jHAkC_c4_qA) | 4 | residual 0.015-0.37 | 49 | -205.58735 | 8.30 | -160 |
| [limnpo4_pbe](cases/limnpo4_pbe) | [SCF not converging when using hybrid functional - wildly varying multiplicity](https://groups.google.com/g/cp2k/c/pjA9yrthhXo) | 224 | PBE converged | 23 | -57617.73990 | 160.1 | not searched |
| [fe_silicate_melt](cases/fe_silicate_melt) | [Persistent SCF convergence issues for a spin-polarized Fe(II)-bearing silicate melt](https://groups.google.com/g/cp2k/c/6_yw9RkGyhU) | 153 | not converged (VASP converges) | 259 | -4046.60118 | 1.23 | -2927 |
| [ni111_amine_144](cases/ni111_amine_144) | [SCF is a convergent trend, but rebound in Ni(111) optimization](https://groups.google.com/g/cp2k/c/CPYBY9wfokY) | 144 | residual 0.006-0.02 | 64 | -24387.50305 | 84.5 | none |
| [ni111_amine_96](cases/ni111_amine_96) | [SCF is a convergent trend, but rebound in Ni(111) optimization](https://groups.google.com/g/cp2k/c/CPYBY9wfokY) | 96 | residual 0.006-0.02 | 54 | -16253.15339 | 36.8 | -490 |
| [nisb2o6_slab](cases/nisb2o6_slab) | [Inquiry about SCF convergence issues with the diagonalization method](https://groups.google.com/g/cp2k/c/I6FoK32-Hr8) | 54 | residual 0.16-0.45 | 84 | -1658.33309 | 13.7 | -683 |
| [fe2o3_co3o4](cases/fe2o3_co3o4) | [SCF convergence issue for Fe2O3/Co3O4 heterojunction using diagonalization](https://groups.google.com/g/cp2k/c/mgskoGChELo) | 92 | residual 0.1 | 335 (300 + 35) | -5953.49713 | 119.1 | none |
| [fen4_graphene_kp](cases/fen4_graphene_kp) | [Fe-N4 graphene slab geometry optimization with k points - not converging](https://groups.google.com/g/cp2k/c/FEHgFrf4Evs) | 143 | residual 0.005-0.035 | 115 | -949.41354 | 1.31 | -471 |
| [ruo2_110_oer](cases/ruo2_110_oer) | [Help needed: CP2K SCF convergence issues on RuO2(110) surface with OER intermediates](https://groups.google.com/g/cp2k/c/szM1LMFjYR4) | 110 | residual 0.01 | 414 (300 + 114) | -4579.65304 | 0.0076 | -545 |
| [fen4_molecule_kp](cases/fen4_molecule_kp) | For hard convergence of geo_opt (Feb 2025) | 25 | SCF not converged in 64 of 66 geometry steps | 37 | -277.70270 | 2.77 | none |
| [ni111_16](cases/ni111_16) | [Convergence issue for Ni(111) slab](https://groups.google.com/g/cp2k/c/7Ur-IcQyqms) | 16 | residual 0.002-0.14 | 221 | -2708.09988 | 15.06 | -79 |
| [ni111_64](cases/ni111_64) | [Convergence issue for Ni(111) slab](https://groups.google.com/g/cp2k/c/7Ur-IcQyqms) | 64 | residual 0.002-0.14 | 102 | -10835.80787 | 52.7 | none |
| [hkust1](cases/hkust1) | [HKUST1 MOF convergence issue](https://groups.google.com/g/cp2k/c/hp2KnN1dVd8) | 156 | diagonalisation diverges (OT converges) | 53 | -1763.27385 | 14.1 | none |
| [fe_ni_cn_sco_m06l](cases/fe_ni_cn_sco_m06l) | [Spin crossover Fe(pz)[Ni(CN)4] with three functionals](https://groups.google.com/g/cp2k/c/-k8LxQsnlgY) | 20 | residual 1e-2 to 1e-3 | 71 | -401.05220 | 4.52 | none |
| [fe_ni_cn_sco_pbe](cases/fe_ni_cn_sco_pbe) | [Spin crossover Fe(pz)[Ni(CN)4] with three functionals](https://groups.google.com/g/cp2k/c/-k8LxQsnlgY) | 20 | residual 0.05-0.25 | 21 | -400.37585 | 4.33 | none |

`limnpo4_pbe0` (same thread as `limnpo4_pbe`) is an additional calculation, see below.

## A converged SCF is not always the lowest magnetic state

The same systems were also run with a search over many start magnetic configurations (a CP2K extension under development, not in CP2K). The last column gives the energy of the state found by this search minus the energy of the Broyden run. In 7 systems the search found a lower state, by 79 meV to 2927 meV per cell. The largest case is the silicate melt: with smearing the total moment is free, and the Broyden run ended almost non-magnetic (integrated absolute spin density 1.2) although Fe2+ is high spin; the lower state has 14.9. "none" means that the search found no lower state: in 5 systems it ended within 15 meV of the Broyden energy, in 2 systems (ni111_amine_144, fe2o3_co3o4) it ended higher. LiMnPO4 was not searched. So after the SCF has converged, check the moments in the output and try other start moments (`MAGNETIZATION` per kind or `&BS`).

## LiMnPO4 with PBE0

The user's PBE calculation (224 atoms, all-electron GAPW) had converged; with the setting above it takes 23 steps. The user's problem was PBE0, where the energy blew up. This is not a mixing problem. The cause are two settings of the `&HF` section together: `SCREEN_ON_INITIAL_P T` (the screening is fixed on the start density matrix, and the atomic guess has no elements between atoms) and the loose screening `EPS_SCHWARZ 1e-6` with `EPS_STORAGE_SCALING 0.1`. Each change alone still blows up. With `SCREEN_ON_INITIAL_P` removed, `EPS_SCHWARZ 1e-10` and no `EPS_STORAGE_SCALING`, PBE0 converges in 28 steps to -57618.91722 Ha with an integrated absolute spin density of 160.3 (folder [limnpo4_pbe0](cases/limnpo4_pbe0)).
