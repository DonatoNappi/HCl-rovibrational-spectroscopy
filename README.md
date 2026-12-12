# Statistical Analysis of the Ro-Vibrational Spectrum of HCl / DCl

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![iminuit](https://img.shields.io/badge/Fitting-iminuit-green.svg)](https://scikit-hep.org/iminuit/)
[![License: MIT](https://img.shields.io/badge/License-MIT-lightgrey.svg)](LICENSE)

Statistical data analysis of experimental FT-IR spectroscopy measurements for an isotopic mixture of **HCl / DCl** ($\mathrm{H}^{35}\mathrm{Cl}$, $\mathrm{H}^{37}\mathrm{Cl}$, $\mathrm{D}^{35}\mathrm{Cl}$, $\mathrm{D}^{37}\mathrm{Cl}$), developed for the *Statistical Analysis of Experimental Data* course at the **University of Naples Federico II**.

---

## Project Overview

Starting from the experimental infrared absorption peaks of the fundamental ($n = 0 \rightarrow 1$) and first-overtone ($n = 0 \rightarrow 2$) vibrational bands, the notebook performs:

1. **Band Identification & Exploratory Analysis:** Separation of the four ro-vibrational bands (P- and R-branches) and chlorine isotopic doublets ($^{35}\mathrm{Cl}$ / $^{37}\mathrm{Cl}$).
2. **Global Least-Squares Fitting (`iminuit`):** Simultaneous 5-parameter fit of the anharmonic oscillator / non-rigid rotor model across both vibrational harmonics for all four isotopologues.
3. **Uncertainty Rescaling & Residual Diagnostics:** Enforcement of $\chi^2_\nu = 1$ to estimate the effective peak-centroid precision ($\sigma_{\mathrm{eff}} \approx 0.076\text{–}0.095\ \mathrm{cm}^{-1}$ vs. $0.5\ \mathrm{cm}^{-1}$ nominal spectrometer resolution), validated via Shapiro–Wilk normality tests ($p \in [0.22, 0.85]$) and Normal Q-Q plots.
4. **Full Jacobian Covariance Propagation ($\Sigma_{\mathrm{out}} = J\,\Sigma_{\mathrm{in}}\,J^T$):** Accounts for strong off-diagonal parameter correlations ($\rho(A_1, A_2) \approx +0.95$, which increases $\sigma(\tilde{\nu}_e)$ by ~33% compared to diagonal-only propagation).
5. **NIST Literature Benchmarking:** Quantitative comparison of spectroscopic constants ($\tilde{\nu}_e, \chi_e, \tilde{B}_e, \tilde{\alpha}_e, \tilde{D}_e, r_e$) against **NIST Chemistry WebBook** (Huber & Herzberg) reference values.

---

## Key Results

Derived parameters from the global fit ($\chi^2_\nu = 1$, full covariance propagation):

| Isotopologue | $\tilde{\nu}_e$ ($\mathrm{cm}^{-1}$) | $\chi_e$ | $\tilde{B}_e$ ($\mathrm{cm}^{-1}$) | $k_e$ ($\mathrm{N/m}$) | $D_e$ ($10^{-19}\ \mathrm{J}$) | $r_e$ ($\text{Å}$) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **D³⁵Cl** | $2144.38 \pm 0.05$ | $0.012488 \pm 0.000007$ | $5.447 \pm 0.001$ | $515.98 \pm 0.02$ | $8.526 \pm 0.005$ | $1.2747 \pm 0.0002$ |
| **D³⁷Cl** | $2141.19 \pm 0.06$ | $0.012468 \pm 0.000009$ | $5.430 \pm 0.002$ | $515.88 \pm 0.03$ | $8.527 \pm 0.006$ | $1.2749 \pm 0.0002$ |
| **H³⁵Cl** | $2989.37 \pm 0.06$ | $0.017351 \pm 0.000007$ | $10.590 \pm 0.002$ | $515.46 \pm 0.02$ | $8.553 \pm 0.003$ | $1.2751 \pm 0.0001$ |
| **H³⁷Cl** | $2987.07 \pm 0.07$ | $0.017333 \pm 0.000008$ | $10.569 \pm 0.003$ | $515.29 \pm 0.02$ | $8.556 \pm 0.004$ | $1.2756 \pm 0.0002$ |

- **NIST Agreement:** $\tilde{B}_e$ and $\tilde{D}_e$ agree with NIST reference values within **$1.1\text{–}1.4\sigma$** ($0.03\%$ relative difference); $\tilde{\nu}_e$ and $r_e$ match NIST within **$0.01\text{–}0.05\%$**.
- **Born–Oppenheimer Invariance:** The bond force constant $k_e$ ($515.3\text{–}516.0\ \mathrm{N/m}$) and equilibrium bond length $r_e$ ($\approx 1.275\ \text{Å}$) agree to within **$0.1\%$** across all four isotopologues.

---

## Visual Summary

### Global Ro-Vibrational Fit ($n = 0 \to 1$ & $n = 0 \to 2$)
![Global Ro-Vibrational Fit](images/fit_curves.png)

### Parameter Correlation Matrix
![Parameter Correlation Matrix](images/correlation_matrix.png)

### Rescaled Residuals & Normality Diagnostics
![Rescaled Residuals](images/residuals_rescaled.png)
![Residuals Normality Check](images/residuals_normality.png)

---

## Repository Structure

```text
.
├── hcl_rovibrational_analysis.ipynb   # Full notebook: theory, iminuit fits, covariance propagation & NIST benchmark
├── data/
│   ├── hcl_peaks.csv                  # Extracted experimental peak wavenumbers & absorbances
│   └── hcl_ftir_spectra.pdf           # Original laboratory FT-IR spectra
├── images/                            # Cropped FT-IR bands, fit curves, correlation heatmaps & residual diagnostics
├── requirements.txt                   # Python dependencies
├── .gitignore
├── LICENSE
└── README.md
```

---

## Getting Started

```bash
git clone https://github.com/DonatoNappi/hcl-rovibrational-spectroscopy.git
cd hcl-rovibrational-spectroscopy
pip install -r requirements.txt
jupyter notebook hcl_rovibrational_analysis.ipynb
```

---

## Author

**Donato Nappi** — B.Sc. in Physics, M.Sc. Student in Data Science (*University of Naples Federico II*)
[GitHub](https://github.com/DonatoNappi) · [LinkedIn](https://www.linkedin.com/in/donato-nappi-30a352341)
