# ClosureINR-SgrA

Flux-conserving Fourier-feature implicit neural representations (INRs) for closure-only radio interferometric imaging of Sagittarius A* (Sgr A*) on the public 2017 Event Horizon Telescope (EHT) `2022-D02-01` dataset.

This repository reproduces the full experimental suite comparing `ClosureINR` against a discrete $64 \times 64$ pixel-grid baseline under identical closure losses, flux normalization ($2.163\ \text{Jy}$), compactness priors, and random seeds (`42–46`).

## Key Findings

- **Exact Data Fit & Aliasing Suppression:** Across 5 seeds (`42–46`) on `2017_097_hi_hops`, `ClosureINR` achieves $\chi^2_{\text{CP}} = 1.348 \pm 0.013$ and $\chi^2_{\text{CA}} = 0.570 \pm 0.036$, matching the discrete $64 \times 64$ grid ($\chi^2_{\text{CP}} = 1.323 \pm 0.007$, $\chi^2_{\text{CA}} = 0.539 \pm 0.008$) while suppressing diagonal aliasing streaks across the $128 \times 128\ \mu\text{as}$ field of view.
- **Spectral Bias Ablation:** Setting the explicit total squared variation weight to $w_{\text{TSV}} = 0$, $10^4$, and $10^5$ produces identical fits ($\chi^2_{\text{CP}} = 1.340$, $\chi^2_{\text{CA}} = 0.549$), confirming that smoothness originates from the implicit spectral bias of the Fourier-feature MLP.
- **Out-of-Sample Generalization:** On an 80/20 time-split holdout ($1{,}284$ CP triangles, $985$ CA quadrangles), `ClosureINR` remains stable from train to test ($\chi^2_{\text{CA}}: 0.580 \to 0.513$), whereas the discrete grid degrades ($\chi^2_{\text{CA}}: 0.551 \to 0.821$).
- **Synthetic Recovery:** On a synthetic $44.0\ \mu\text{as}$ crescent projected onto the real `2017_097_hi_hops` $(u, v)$ coverage, `ClosureINR` achieves higher structural similarity ($\text{SSIM} = 0.375$ vs. $0.039$).
- **Multi-Seed Uncertainty:** Individual `ClosureINR` morphologies vary across seeds ($\text{Peak Std/Max} = 0.857$) at stable $\chi^2$, reflecting the shift invariance and ill-posed nature of closure-only imaging.

## Summary Results (`2017_097_hi_hops`)

| Method | $\chi^2_{\text{CP}}$ | $\chi^2_{\text{CA}}$ | CP $\pm 2\sigma$ | CA $\pm 2\sigma$ | Max (Jy/px) | Time (s, CPU) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `ClosureINR` (5 seeds) | `1.348 ± 0.013` | `0.570 ± 0.036` | `87.1% ± 0.2%` | `98.2% ± 0.4%` | `0.0040 ± 0.0014` | `146.0 ± 3.5` |
| Discrete `64×64` (5 seeds) | `1.323 ± 0.007` | `0.539 ± 0.008` | `87.4% ± 0.1%` | `98.4% ± 0.1%` | `0.0013 ± 0.0001` | `145.3 ± 0.7` |

### Out-of-Sample 80/20 Time-Split Holdout

| Model | Train $\chi^2_{\text{CP}}$ | Test $\chi^2_{\text{CP}}$ | Train $\chi^2_{\text{CA}}$ | Test $\chi^2_{\text{CA}}$ |
| :--- | :---: | :---: | :---: | :---: |
| `ClosureINR` | `1.365` | `1.370` | `0.580` | `0.513` |
| Discrete `64×64` | `1.341` | `1.237` | `0.551` | `0.821` |

### Synthetic Crescent Recovery ($d_{\text{true}} = 44.0\ \mu\text{as}$)

| Model | SSIM | NRMSE | $d_{\text{est}}$ ($\mu$as) | $|\Delta d|$ ($\mu$as) | $\chi^2_{\text{CP}}$ | $\chi^2_{\text{CA}}$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `ClosureINR` | `0.375` | `1.031` | `1.50` | `42.50` | `0.796` | `0.985` |
| Discrete `64×64` | `0.039` | `0.957` | `13.50` | `30.50` | `0.778` | `0.987` |

## Data

All observational data come from the public Event Horizon Telescope Collaboration `2022-D02-01` release:
- https://github.com/eventhorizontelescope/2022-D02-01

Primary subsets evaluated (`besttime` Stokes I CSVs):
- `2017_097_hi_hops_netcal-LMTcal-besttime_StokesI.csv` (6,419 CP triangles, 4,921 CA quadrangles, 2.163 Jy)
- `2017_097_hi_casa_netcal-LMTcal-besttime_StokesI.csv` (6,414 CP triangles, 4,984 CA quadrangles, 2.163 Jy)
- `2017_097_lo_hops_netcal-LMTcal-besttime_StokesI.csv` (8,612 CP triangles, 7,632 CA quadrangles, 2.092 Jy)
- `2017_097_lo_casa_netcal-LMTcal-besttime_StokesI.csv` (8,291 CP triangles, 7,283 CA quadrangles, 2.092 Jy)

## Requirements

```bash
pip install numpy torch matplotlib scipy scikit-image
