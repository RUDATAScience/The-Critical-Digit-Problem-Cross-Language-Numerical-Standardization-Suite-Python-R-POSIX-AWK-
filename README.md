# The Critical Digit Problem & Cross-Language Numerical Standardization Suite (Python / R / POSIX AWK)

Official reproducibility suite, unified multi-language execution notebook (`_audit.ipynb`), simulation CSV datasets, LaTeX tables, vector PDF plots, and SHA-256 provenance manifests for the manuscript:

> **The Critical Digit Problem and Cross-Language Standardization in Generative-AI Statistical Pipelines: Quantization Phase Transitions, Staircase Resonance, and Dyadic Midpoint Consensus Across Python, R, and POSIX AWK**  
> **Author:** Yasuko Kawahata (Faculty of Sociology, Rikkyo University)

---

## 1. Overview (English)

Generative-AI coding assistants routinely chain **Python (`NumPy`/`SciPy`)**, **R**, and **POSIX AWK (`mawk` / GNU `gawk`)** under an implicit continuum assumption. Even when referencing Mersenne Twister (`MT19937`), default software interfaces diverge across a four-tier precision hierarchy:
- **Python (`random.random`)**: 53-bit two-word synthesis (`15.95` effective decimal digits)
- **R (`runif`)**: 32-bit single-word scaling (`9.63` decimal digits in memory/CSV; `7.00` significant digits via `cat()`)
- **POSIX AWK (`print rand()`)**: 6-significant-digit formatting via `OFMT="%.6g"` (`6.00` decimal digits)

All computational experiments for both the **Main Manuscript (Stages 1–4: Exp-I to Exp-V)** and the **Supplementary Verification Suite (Sections S1–S6: Listings S0–S6)** have been consolidated into **a single self-contained 3-cell Jupyter/Colab notebook (`_audit.ipynb`)** anchored to `MASTER_SEED = 20261229`.

### Unified 3-Cell Architecture of `_audit.ipynb`

| Notebook Cell | Scope & Executed Modules | Execution Profile Switch | Output Bundle & Manifest |
| :--- | :--- | :--- | :--- |
| **Cell 1** | **Environment Audit & Auto-Installer**: Verifies/installs `Rscript` (`r-base-core`), `mawk`, and GNU `gawk -M` (GNU MPFR/GMP 165-bit binary oracle) and prints exact runtime versions. | Automatic detection | Console environment verification |
| **Cell 2** | **Main Manuscript & Appendix A Suite (Stages 1–4)**:<br>• **Stage 1 (Exp-I Track A1 & A2)**: 40-row boilerplate matrix ($N \in [30, 10^6]$) & 36-row fixed-decimal `pre_io` vs. `post_io` sweep ($d \in [1, 16]$)<br>• **Stage 2 (Exp-I Track B1–B3)**: 624-word MT19937 state sync, twin-oracle (50-digit `Decimal` & 165-bit `gawk -M`) Gold LRE benchmark, and $Q_v$ binary midpoint lattice sweep ($v \in [5, 52]$)<br>• **Stage 3 (5-Point Vectors & Exp-II–IV)**: Pre-flight canonical vectors, inverse-CDF upper-tail $+\infty$ cutoff, stable-sort rank drift, and $\mu_0 = 10^7$ Welford vs. 1-pass variance cancellation<br>• **Stage 4 (Appendix A / Exp-V)**: 16 native PRNG configurations ($N = 10^6$, $4096^2$ sparse 2D lag & sub-mantissa collision audit) + 4-runtime `PCG64` consensus | `RUN_PROFILE = "standard"` (~749 s)<br>or<br>`RUN_PROFILE = "paper_full"` | `results/` (`overleaf_assets.zip`, 24 files + `runtime_manifest.json`) |
| **Cell 3** | **Supplementary Verification Suite (Listings S0–S6)**:<br>• **Listing S0 (Sec. S1)**: Machine-precision algebraic identities & StRD $\mu_0 = 10^7$ rational variance (`Table S1`)<br>• **Listing S1 (Sec. S2)**: MCSE-controlled Wilson 95% CI audit & macroscopic $N \le 2\times 10^6$ ($10^7$ cap) sequential stopping (`Tables S2A–S2B`)<br>• **Listing S2 (Sec. S3)**: Disentangling 5 procedures (continuous KS, discrete-null KS, midrank WMW, jittered WMW, conditional exact permutation WMW; `Table S3`)<br>• **Listing S3 (Sec. S4)**: 25-fold safety-ratio $\eta \in [10, 250]$ sensitivity & 6 parent DGPs scale shifts (`Tables S4A–S4B`)<br>• **Listing S4 (Sec. S5)**: 24-point fine-grid multi-harmonic sawtooth scan ($r \in [0.10, 2.40]$) & 1-bit reverse-sigmoid KS fits (`Tables S5A–S5B`)<br>• **Listing S5 (Sec. S6)**: Disjoint split-half validation on 1990 US Census California Housing (`MedInc`, $N_{\mathrm{raw}} = 20,640$; Protocols A & B, `Tables S6A–S6B`)<br>• **Listing S6**: LaTeX booktabs exporter, 4-panel defense plot, & SHA-256 manifest | `SUPP_MODE = "quick_verify"` (~128 s)<br>or<br>`SUPP_MODE = "review_grade"` ($T = 2,000$, $\mathrm{MCSE} \le 0.01$) | `supplement_verification_bundle/` (`supplement_verification_bundle.zip`, 21 files + `supplement_manifest.json`) |

---

## 2. Repository Structure

```text
.
├── _audit.ipynb                                  # Unified 3-cell notebook (Main Stages 1–4 + Supp. Listings S0–S6)
├── results/                                      # Pre-generated Main Manuscript & Appendix A outputs (24 assets + manifest)
│   ├── runtime_manifest.json                     # Runtime versions, timings, twin-oracle diff (9.37e-39), & SHA-256 hashes
│   ├── table1_boilerplate_pre_io.csv / .tex      # Table 4: Track A1 40-row cross-language boilerplate audit
│   ├── table2_deadband_post_io.csv / .tex        # Table 5: Track A2 36-row fixed-decimal & post-I/O deadband sweep
│   ├── trackB1_mt624_state_sync.csv              # Table 6: Track B1 624-word MT19937 state-sync 2:1 phase drift
│   ├── table3_gold_lre.csv / .tex                # Table 7: Track B2 twin-oracle LRE & 17.0-digit 3-language consensus
│   ├── exp3_common_lattice_sweep.csv             # Table 8: Track B3 common binary midpoint lattice Q_v sweep
│   ├── canonical_5point_vectors.csv              # Table 9: Pre-flight 5-point canonical 32-bit word-pair test vectors
│   ├── table_unified_verification.csv / .tex     # Table 10: Stage 3 joint verification across Exp-I to Exp-IV
│   ├── table_exp5_rng_audit.csv / .tex           # Table A1: Exp-V 23-stream PRNG bit-depth & 4096^2 2D collision audit
│   ├── exp5_pcg64_4runtime_consensus.csv         # Table A2: 4-runtime (Python/R/mawk/gawk) 17-digit PCG64 consensus
│   └── fig1_phase_diagram.pdf ... fig_exp5_rng_generality.pdf
├── supplement_verification_bundle/               # Pre-generated Supplementary Verification outputs (Listings S0–S6)
│   ├── supplement_manifest.json                  # Supplementary SHA-256 cryptographic checksum manifest
│   ├── table_S1_algebraic_identities.csv / .tex  # Sec. S1: Exact algebraic series & certified 10^7 variance check
│   ├── table_S2A_mcse_controlled_audit.csv / .tex# Sec. S2: Binomial MCSE & 95% Wilson score confidence intervals
│   ├── table_S2B_macroscopic_stopping.csv / .tex # Sec. S2: Macroscopic N <= 2x10^6 sequential MCSE stopping audit
│   ├── table_S3_five_procedures_disentangled.csv # Sec. S3: 5-procedure KS / midrank / jitter / exact permutation split
│   ├── table_S4A_25fold_threshold_sensitivity.csv# Sec. S4: 25-fold safety-ratio eta sensitivity matrix
│   ├── table_S4B_six_dgp_context_shifts.csv      # Sec. S4: Scale-dependent -log10(sigma_X) shifts across 6 parent DGPs
│   ├── table_S5A_sawtooth_resonance_scan.csv     # Sec. S5: 24-ratio fine-grid multi-harmonic sawtooth scan
│   ├── table_S5B_sigmoid_ks_transition.csv       # Sec. S5: 1-bit reverse-sigmoid KS failure inflection fits
│   ├── table_S6A_empirical_provenance.csv        # Sec. S6: US Census disjoint anchor/evaluation split provenance
│   ├── table_S6B_realworld_protocolAB_validation.csv # Table 11 & Sec. S6: Real-world Protocols A & B validation
│   ├── table_C1_reproducibility_mapping.csv      # Table A3: End-to-end seed & replication traceability map
│   └── fig_supp_peer_review_defense.pdf / .png   # Figure A2: 4-panel supplementary verification synthesis
├── manuscript                                    # Manuscript LaTeX source & definitions reference
├── fig_mdpi_stage1_trackA_audit.png              # Figure 2: Stage 1 4-panel diagnostic summary
├── fig_mdpi_trackB1_state_sync.png               # Figure 3: Track B1 624-word MT19937 state-synchronization plot
├── fig_supp_csv_mcse_procs_realdata.pdf / .png   # Supplementary Figure S1 (MCSE, macro stopping, 5-proc, US Census)
├── fig_supp_csv_sawtooth_and_sensitivity.pdf/.png# Supplementary Figure S2 (Sawtooth, 25-fold eta, 6-DGP, sigmoid)
├── fig_supp_s1_to_s6_synthesis.png               # Combined S1–S6 visual overview
├── fig_supp_tex_results_overview.png             # Cross-table visual verification summary
├── fig_tex_tables_cross_audit.pdf                # Main manuscript tables cross-audit diagnostic PDF
├── table_S4A_sensitivity.tex                     # Standalone LaTeX table for Table S4A
├── table_S5A_sawtooth.tex                        # Standalone LaTeX table for Table S5A
├── table_S6A_provenance.tex                      # Standalone LaTeX table for Table S6A
└── README.md
```

---

## 3. Normative Four-Layer Standard (Rules S1–S4) & Pre-Flight Test Vectors

1. **Rule S1 (Canonical Stream & Fixed 2-Word Rate)**: Consume two unsigned 32-bit integers $(W_{2t-1}, W_{2t})$ per uniform variate across all runtimes (or inject explicit external high-entropy seeds into independent subprocesses).
2. **Rule S2 (Open-Interval 52-Bit Dyadic Midpoint Mapping)**:
   $$A_t = \lfloor W_{2t-1} / 64 \rfloor, \quad B_t = \lfloor W_{2t} / 64 \rfloor, \quad K_t = A_t \cdot 2^{26} + B_t, \quad U_t^* = \frac{2K_t + 1}{2^{53}} \in (0, 1)$$
   Executes with 0-ULP discrepancy in IEEE 754 `binary64` using standard integer arithmetic in pure POSIX AWK, R, and Python ($\mathbb{E}[U_t^*] = 0.5$, normal quantile reach $[\pm 8.209536\sigma]$).
3. **Rule S3 (Round-Trip Lossless I/O & Pre-I/O Perturbation)**: Serialize via IEEE 754 `binary64`, hex floats (`%a`), or `%.17g` (`OFMT = CONVFMT = "%.17g"` in AWK) and apply simulated shifts prior to serialization (`pre_io`).
4. **Rule S4 (Welford Aggregation & Pinned Test Branches)**: Compute streaming variance via Welford's online recurrence and pin exact/asymptotic and continuity-correction flags explicitly.

### Canonical 5-Point Pre-Flight Test Vectors (`%.17g`)

| Vector $t$ | Input Pair $(W_{2t-1}, W_{2t})$ | Compliant Output (`Python` / `R` / `mawk` / `gawk` Gold) | Unstandardized `mawk` (`%.6g`) |
| :---: | :--- | :--- | :--- |
| 1 | `(0, 0)` | `1.1102230246251565e-16` | `1.11022e-16` |
| 2 | `(1073741824, 0)` | `0.25000000000000011` | `0.25` |
| 3 | `(2147483648, 0)` | `0.50000000000000011` | `0.5` |
| 4 | `(3221225472, 2147483648)` | `0.75000000745058071` | `0.75` *(2nd word lost)* |
| 5 | `(4294967295, 4294967295)` | `0.99999999999999989` | `1` *(rounds to boundary 1)* |

---

## 4. Quick Reproduction Guide (Google Colab & Local Linux)

### Verified Software Environment (`runtime_manifest.json`)
- **Python**: `3.13.18` (`numpy 2.4.6`, `scipy 1.16.3`, `pandas 2.2.3`, `matplotlib 3.10.0`, `scikit-learn`)
- **R**: `R version 4.6.2 (2026-10-29)`
- **POSIX AWK**: `mawk 1.3.4 20240123` and `GNU Awk 5.2.1` (linked with `GNU MPFR 4.2.1`, `GNU MP 6.3.0`)
- **Deterministic Seed Anchor**: `MASTER_SEED = 20261229` and supplementary hierarchy $S(m, g, t) = 20261229 + 10^6 m + 10^4 g + t$

### Running `_audit.ipynb`
1. **Google Colab (Zero Setup)**: Open `_audit.ipynb` in Google Colab and run **Cells 1 → 2 → 3** sequentially.
   - Cell 1 automatically installs `r-base-core`, `mawk`, and `gawk` via `apt-get` if absent.
   - Cell 2 generates `overleaf_assets.zip` (~749 s in `"standard"` mode).
   - Cell 3 generates `supplement_verification_bundle.zip` (~128 s in `"quick_verify"` mode; total ~877 s).
2. **Local Ubuntu / Debian Execution**:
   ```bash
   sudo apt-get update && sudo apt-get install -y r-base-core mawk gawk
   pip install numpy scipy pandas matplotlib scikit-learn jupyter nbconvert
   jupyter nbconvert --to notebook --execute _audit.ipynb --output _audit_executed.ipynb
   ```

---

## 5. 日本語概要（Japanese Overview）

本リポジトリは、論文「生成AI統計パイプラインにおける臨界桁数問題と言語横断標準化（Python・R・POSIX AWK）」の全計算実験および補足監査コードを**単一の統合Jupyter/Colabノートブック `_audit.ipynb`（全3セル完結）**として公開するものです。

- **単一ファイル統合構成（`_audit.ipynb`）**：これまで分割されていた本論実験（Stages 1–4：Exp-I〜Exp-V）と補足検証スイート（Sections S1–S6：Listings S0–S6）を1冊のノートブックに統合しました。Google Colab上で上から順に3つのセルを実行するだけで、`R`・`mawk`・多倍長 `GNU gawk -M`（MPFR 165ビットオラクル）の導入確認から、全CSV実測値・LaTeX表・Type-42ベクターPDF図・SHA-256ハッシュマニフェスト（`runtime_manifest.json` および `supplement_manifest.json`）の再生成まで一括で完了します。
- **事前生成済み検証資産**：`results/` フォルダに本論および付録A（Exp-V）の全出力資産、`supplement_verification_bundle/` フォルダに補足検証（S1〜S6）および米国国勢調査California Housing実データ厳密二分割検証（Protocols A & B）の全出力資産を収録しています。

---

## 6. Citation

```bibtex
@misc{Kawahata2026CriticalDigitSuite,
  author       = {Kawahata, Yasuko},
  title        = {The Critical Digit Problem and Cross-Language Numerical Standardization Suite (Python / R / POSIX AWK)},
  year         = {2026},
  publisher    = {GitHub},
  howpublished = {\url{[https://github.com/RUDATAScience/The-Critical-Digit-Problem-Cross-Language-Numerical-Standardization-Suite](https://github.com/RUDATAScience/The-Critical-Digit-Problem-Cross-Language-Numerical-Standardization-Suite)}}
}
```
