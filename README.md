# Data and results for: *Revisiting Quantum Autoencoders: How Close Do Trained Circuits Get to the Compression Limit?*

Data archive for the paper

> Sweta, A. Chougule, K. S. V. Anurag, and R. Solium, "Revisiting Quantum Autoencoders: How Close Do Trained Circuits Get to the Compression Limit?", Symposium on Quantum Science and Technology (SQST), COMSNETS 2027.


[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24993493.svg)](https://doi.org/10.5281/zenodo.24993493)

**Dataset DOI (Version 1.0.0):** https://doi.org/10.5281/zenodo.24993494

**Concept DOI (all versions):** https://doi.org/10.5281/zenodo.24993493

The archive holds the input ground states and Hamiltonians, the dataset spectra and pairwise
fidelities, and the trained-circuit results behind Table I and Figs. 1–3, together with run logs and
software provenance. It contains no source code.


- **Citation:** Please cite both the associated paper and this dataset. For the dataset, cite: Sweta, A. Chougule, K. S. V. Anurag, and R. Solium, *Data and results for: Revisiting Quantum Autoencoders: How Close Do Trained Circuits Get to the Compression Limit?*, Zenodo, Version 1.0.0, 2026. https://doi.org/10.5281/zenodo.24993494.
- **License:** [CC BY 4.0](LICENSE).


## 1. Overview

| | |
|---|---|
| Systems | H₂ (4 qubits), H₄ parallel (8 qubits), Fermi-Hubbard 2×1 (4 qubits), Fermi-Hubbard 2×2 (8 qubits) |
| States | 50 ground states per system, 6 training + 44 testing |
| Scanned parameter | H₂: bond length *r*, 0.40–2.95 Å; H₄: fragment separation *d*, 0.6–4.6 bohr (H–H bond 2.0 bohr); Hubbard: hopping *t*, 0.90–1.10, U = 2 |
| Qubit mapping | Jordan–Wigner (JW) for all results; Bravyi–Kitaev (BK) copies are stored but not used in the paper |
| Circuits | Circuit A and Circuit B of Romero *et al.* (2017) |
| Optimiser | L-BFGS-B, central finite differences (step 10⁻⁸), maxiter 10⁴, ftol 10⁻¹⁵, gtol 10⁻¹², bounds [0, 4π] |
| Seeds | 20250217, 20250218, 20250219; the reported run is the seed with the largest final training C |
| Configurations | 28 (system × circuit × compression rate), 3 seeds each = 84 runs |

The paper compares 18 configurations with Romero *et al.* (Fig. 3). The other 10 are the new compression
rates marked † in Table I: H₂ 4→3, H₄ 8→3 and 8→1, and Hubbard 2×2 8→2 and 8→1, each for both circuits.
They have `"is_new": true` in `metrics.json`.

## 2. Layout

```
data/states/<system>/          inputs; <system> = h2_sto6g, h4_parallel, hubbard_2x1, hubbard_2x2
data/analysis/<system>/        ensemble spectra, pairwise-fidelity (Gram) matrices, ranks, C_max
data/analysis/summary.json     per-system summary (keys h2, h4, hubbard_2x1, hubbard_2x2)
results/benchmarks/<sys>/<C>_<no>to<nl>/   one folder per configuration
                               (<sys> = h2, h4, hubbard_2x1, hubbard_2x2; <C> = A, B)
results/tables/                Table I and the re-derivation report
results/figures/               Figs. 1–3 (PDF and PNG)
results/logs/                  per-run logs and the sweep log
provenance/                    software versions, conda environment, run configuration, sweep status
MANIFEST.sha256                SHA-256 of every file under data/, results/ and provenance/
```

## 3. Where each paper item comes from

| Paper | Files and fields |
|---|---|
| Sec. II-B grids and split | `data/states/*/states_all_50.npz` (`r_all`/`d_all`/`t_all`, `train_idx`, `test_idx`); `metadata.json` |
| Fig. 1 | `data/analysis/*/spectra.npz`; `results/figures/fig_input_ensemble_spectra.*` |
| Fig. 2 | `data/analysis/*/gram.npz`; `results/figures/fig_input_fidelity.*` |
| Eqs. (9)–(10) | `data/analysis/*/analysis.json` (`rank`, `eigenvalues`, `c_max`); Δd_l is not stored and equals 2^n_l − `rank_train` |
| Table I | `results/tables/tab_stats.tex` (identical to the paper); recomputable from `arrays.npz` or from the `metrics.json` fields below |
| Fig. 3, this work | same values as the Table I training means: F for H₂, C for the other systems |
| Fig. 3, Romero *et al.* | `metrics.json`: `paper_table1_reference` (H₂), `paper_table2_c2` (H₄, Hubbard) |

Table I fields in `metrics.json`, given as raw errors. Each Table I entry is −log₁₀ of the value.

| Table I | mean | worst | best |
|---|---|---|---|
| F | `c1_<split>_mae` | `c1_<split>_worst_mae` | `c1_<split>_best_mae` |
| C | `c2_<split>_mae` | `c2_<split>_worst_mae` | `c2_<split>_best_mae` |
| ΔE | `energy_mae_<split>` | `energy_max_<split>` | `energy_min_<split>` |

Here `<split>` is `train` or `test`. The mean error is the mean over states of 1−F, 1−C or |ΔE|. Worst is
the largest per-state error and best the smallest. Errors are floored at 10⁻¹⁶ before the logarithm.

`metrics.json` also has `neg_log10_1_minus_c1_*` and `neg_log10_1_minus_c2_*`. These are −log₁₀(1 − mean C),
not −log₁₀(mean of 1 − C). The two agree except near machine precision. For example, H₂ B 4→1 training C
gives 15.05 by this definition and 15.10 in Table I. `provenance/sweep_status.md` and the sweep log use the
same definition as these fields.

## 4. Conventions

- **Qubit order.** The basis index is Σᵢ 2ⁱ qᵢ (Qiskit little-endian). The `bitstring` column in
  `amplitudes.csv` writes q_{n−1}…q₀. In `pauli_string` the order is reversed: the leftmost character acts on q₀.
- **Registers.** The trash register is q₀…q_{k−1}, with k = `k_trash`. The latent register is the top
  n_l = `n_latent` qubits.
- **Hubbard modes.** Site-major: mode 2k is site k spin up, mode 2k+1 is site k spin down. Mode j is qubit j.
- **Phase.** Each state's largest-magnitude amplitude is real and positive.
- **Exact energies.** Molecules: `energies_fci` is the lowest eigenvalue of `H_all`. Hubbard: `energies_gs`
  is the lowest eigenvalue in the half-filled S_z = 0 sector. For 2×2 that is above the lowest eigenvalue
  of the full Fock-space matrix `H_all`.
- **Units.** Energies are in Hartree for H₂ and H₄. For Hubbard they are in the dimensionless units of
  Eq. (7), with U = 2. The files label this `t (U=2)`.
- **Energy error.** Per-state `energy_err` / `energy_error` is signed, Tr[H ρ_out] − E. The tables use its
  absolute value.
- **Rank.** Eigenvalues below 10⁻¹⁰ are not counted (`provenance/default.yaml`, `rank_threshold`).
- **Lossless.** 1 − C < 10⁻¹⁰.
- **Names.** `c1`/`C1` is the paper's reconstruction fidelity F; `c2`/`C2` is the trash fidelity C.

## 5. Files

`.npz` and `.npy` files load with `numpy.load(path, allow_pickle=False)`. `.qpy` files need Qiskit
(written with 2.5.1; also read with 2.6.2). All other files are UTF-8 text.

### 5.1 `data/states/<system>/`

| File | Contents |
|---|---|
| `states_all_50.npz` | **Main input file.** Parameter grid, `train_idx`, `test_idx`, states (50 × 2ⁿ, complex128) as `states_jw`/`states_bk` (H₄: `states_h4_jw`/`states_h4_bk`), exact energies, `gap`, `support_indices`; for molecules also `energies_hf` and `nuclear_repulsion` |
| `hamiltonians_all_50.npz` | `H_all` (50 × 2ⁿ × 2ⁿ, JW), parameter grid, exact energies |
| `metadata.json` | System definition, grids, mappings, ordering and software versions; the H₂ and H₄ files also have a `files` section |
| `states.npz` | Earlier layout of the same states. For H₄ and Hubbard 2×2 it holds only the 6 training vectors |
| `hamiltonian.npz` | H₂ and Hubbard 2×1: JW and BK matrices and Pauli terms at one reference point (H₂ r = 0.7414 Å; 2×1 t = 1.0) |
| `hamiltonians.npz` | H₄: JW and BK matrices at the 6 training points. Hubbard 2×2: JW only |
| `hamiltonian_pauli.csv` / `hamiltonians_pauli.csv` | Pauli decomposition at the same points as the file above |
| `amplitudes.csv` | Abridged long-format amplitudes: all 50 states for H₂ and 2×1, the 6 training states for H₄ and 2×2; small amplitudes are omitted. Use the `.npz` files for exact vectors |
| `states_summary.csv` | One row per state: split, parameter, energies, support size. H₄ test rows leave the support and nuclear-repulsion fields empty |

`gap` and `support_indices` are auxiliary pipeline outputs that the paper does not use. The `gap`
definition is not the same for all systems.

### 5.2 `data/analysis/<system>/`

| File | Contents |
|---|---|
| `spectra.npz` | Eigenvalues of ρ̂_ens, sorted in descending order, for the training, testing and full sets |
| `gram.npz` | F_ij = \|⟨ψᵢ\|ψⱼ⟩\|² for all 50 states (`G_all`), the training set (`G_train`) and the testing set (`G_test`) |
| `analysis.json` | For `train`/`test`/`all`: `n_states`, `rank`, `information_floor` (⌈log₂ rank⌉), `entropy_bits`, `eigenvalues`, `c_max` and `neg_log10_1_minus_c_max` for each latent size |

### 5.3 `results/benchmarks/<sys>/<C>_<no>to<nl>/`

Files for all three seeds:

| File | Contents |
|---|---|
| `runs/run_seed<seed>.json` | Initial (`theta_init`) and final (`x`) parameters, iterations, cost evaluations, wall time, history, final C and F, optimiser `message` and `success` |
| `histories.json` | The three histories in seed order |
| `arrays.npz` | `params_run{0,1,2}` and `theta_init_run{0,1,2}` for each seed. Also `params_best` and the best run's per-state `c1_*`, `c2_*`, `energy_err_*` in float64 |

Files for the best run only:

| File | Contents |
|---|---|
| `metrics.json` | Settings, best-run selection, the Table I errors (Section 3), rank and C_max bounds, `is_new`, Romero reference values and the comparison verdict |
| `per_state.csv` | Per-state C2, C1 and signed energy error. Values have 13 significant digits, so errors below about 10⁻¹² cannot be recovered from this file; use `arrays.npz` |
| `params.npy` | Trained parameters θ* (equal to `params_best`) |
| `history.json` | One entry per iteration: `nfev`, `c2_train`, `c2_test`, `c1_train`, `c1_test`, `obj` = log₁₀(1 − C_train) |
| `circuit.qpy` | Qiskit circuit with θ* bound and no free parameters: preparation of training state 0, then the encoder Û(θ*), then Û(θ*)†. The middle instruction is the encoder; its `Operator` is Û(θ*) |
| `validation.json` | Automated checks: input integrity, ansatz, dual cost, ideal encoder, trained vs. ideal, trained vs. paper. PASS means the checks passed, not that the run was lossless |

**Re-evaluating a result without the code.**
1. Take Û from the encoder instruction in `circuit.qpy`.
2. Apply it to each state in `states_all_50.npz`.
3. C is the probability that q₀…q_{k−1} are all 0.
4. ρ_out is obtained by replacing the trash register with |0…0⟩ and applying Û†. F = ⟨ψ|ρ_out|ψ⟩ and
   ΔE = Tr[H ρ_out] − E, with H taken from `H_all`.

This recipe reproduces the archived F, C and ΔE for all 28 configurations and all 50 states to within
1.1 × 10⁻¹⁴.

**Optimiser termination.** 63 of the 84 runs report `success: true`. 9 reached the 10⁴-iteration limit:
all three seeds of Hubbard 2×2 A 8→1 and 8→2, plus one seed each of H₄ A 8→1 and Hubbard 2×2 B 8→1 and
B 8→2. 12 ended with an L-BFGS-B `ABNORMAL` line-search message. The `message` field of each run file
records which.

### 5.4 `results/tables/`, `results/figures/`, `results/logs/`

- `tab_stats.tex`: Table I. The numbers are identical to the paper. The caption wording differs; the paper's
  caption is the authoritative one.
- `tab_stats_all.csv`: the same table rounded to 3 decimals. The `n_l` column carries the † marker.
- `review_report.json`: output of the pipeline's review step. It re-simulates each best-run circuit from the
  saved parameters and compares the result with `metrics.json` (28 of 28 pass). Differences of up to 0.29 in
  −log₁₀ units occur only where −log₁₀ > 13, i.e. errors of about 10⁻¹⁴.
- Figures: the three files used in the paper. They were regenerated on 2026-12-07 from these results; only
  the Fig. 3 layout changed.
- `logs/jobs/*.log`: one two-line start/done record per run (84 files).
- `logs/sweep_production_*.out`: the sweep driver log. Timestamps are local time, UTC+05:30.

## 6. Provenance

- `provenance/provenance.json`: package versions, the generating-code commit (`17b5b5c`, not public) and the
  SHA-256 of the configuration.
- `provenance/default.yaml`: the configuration used for the sweep, at that commit. Its SHA-256 equals
  `config_sha256`.
- `provenance/environment.yml`: the conda environment export.
- `provenance/sweep_status.md`: per-configuration status and wall times.

Versions: Python 3.13.5, NumPy 2.5.1, SciPy 1.18.0, Qiskit 2.5.1, Qiskit Aer 0.17.2, PySCF 2.14.0,
OpenFermion 1.8.1, OpenFermion-PySCF 0.5, Matplotlib 3.11.1, pandas 3.0.5. The production sweep ran from
2026-11-01 06:34 to 20:04 UTC on 12 workers.

## 7. Changes from the original output

- Absolute local paths in `provenance/provenance.json`, `provenance/environment.yml` and
  `results/logs/sweep_production_*.out` were replaced with `<repo_root>` and `<conda_env>`.
- `provenance/default.yaml` was taken from the generating-code commit. Later versions changed only comments.
- Development runs not used in the paper were excluded: single-seed parity reproductions, an early H₂
  validation run and a Hubbard 2×1 test run. OS metadata and process-ID files were also removed.
- No other file was modified.

Verify the download from the repository root with `shasum -a 256 -c MANIFEST.sha256` (macOS) or
`sha256sum -c MANIFEST.sha256` (Linux).

## 8. Contact

Please contact the authors at the addresses given in the paper.
