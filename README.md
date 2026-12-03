# Identifiability Limits of Blind Source Separation for PPG Motion-Artifact Removal

A self-contained simulation study and demonstration notebook investigating when and how Blind Source Separation (BSS) methods fail to recover cardiac photoplethysmography (PPG) signals under motion artifacts.

Everything in [`BSS_PPG_identifiability_demo.ipynb`](./BSS_PPG_identifiability_demo.ipynb) runs from scratch—including the synthetic PPG/ECG/accelerometer generator, separation methods (`FastICA`, `NMF`, `PCA`, and raw red-channel baseline), evaluation metrics, nine controlled recording conditions (`C0`–`C8`), three targeted identifiability experiments (**A**: source dependence, **B**: Gaussianity, **C**: mixing conditioning), and a statistical test of **Hypothesis H1**.

---

## Research Hypothesis (H1)

> **Hypothesis (H1):** When BSS identifiability assumptions are violated, reconstruction error shows a **sharp transition** rather than a gradual increase.

---

## Repository Structure

```text
.
├── BSS_PPG_identifiability_demo.ipynb   # Complete self-contained simulation & analysis notebook
├── README.md                            # Project documentation
├── requirements.txt                     # Python dependencies for local execution
└── .gitignore                           # Ignores generated CSV outputs & local environment files
```

---

## Quick Start

### Option 1: Run in Google Colab (Recommended)

1. Open [`BSS_PPG_identifiability_demo.ipynb`](./BSS_PPG_identifiability_demo.ipynb) in Google Colab (no external datasets or file uploads required).
2. Click **Runtime → Run all**.
3. By default, `N_SEEDS = 10` runs 10 independent realizations per experiment (takes a few minutes). For a faster rehearsal run, change `N_SEEDS = 3` in **Section 0 (Setup)**.

### Option 2: Run Locally

1. Create and activate a Python 3 environment, then install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

2. Launch Jupyter and run all cells in `BSS_PPG_identifiability_demo.ipynb`:

   ```bash
   jupyter notebook BSS_PPG_identifiability_demo.ipynb
   ```

---

## Methodology Overview

### 1. Synthetic Signal & Observation Model (`FS = 125.0` Hz, `DUR = 60.0` s)

Each simulated recording models `N = 7500` samples (`60 s` at a MAX30102-like `125 Hz` sampling rate) as a linear mixture of a cardiac PPG source $s_c$, a motion source $s_m$, and additive Gaussian sensor noise ($\sigma = 0.05$):

$$
X = M \begin{bmatrix} s_c \\ s_m \end{bmatrix} + \varepsilon, \qquad
M = \begin{bmatrix}
1.00 & 0.60 \\
0.80 & 0.50 \\
0.30 & 1.00
\end{bmatrix}
$$

- **Observations (3 channels):** Red PPG, Infrared (IR) PPG, and Accelerometer.
- **Cardiac PPG & ECG ground truth:** Beat times include beat-to-beat heart-rate variability (`mean_bpm + 3 * sin(2πt / 20) + N(0, 1.0)`). Each pulse combines two Gaussian waves with a calibrated physiological lag of `208 ms` after the synthetic ECG R-peak.
- **Controlled Conditions (`C0`–`C8`):**

| Condition | Activity | Motion Type | Motion Amplitude | Mean HR (bpm) | Description |
| :--- | :--- | :--- | :---: | :---: | :--- |
| `C0` | Rest | `none` | `0.0` | `70` | Clean baseline (sensor noise only) |
| `C1` | Rest | `random` | `0.3` | `70` | Low band-limited random motion (0.3–4.0 Hz) |
| `C2` | Rest | `random` | `0.7` | `70` | Moderate band-limited random motion |
| `C3` | Rest | `random` | `1.5` | `70` | Strong band-limited random motion |
| `C4` | Exercise | `cadence` | `0.5` | `120` | Low step-like periodic motion (1.6–2.2 Hz + harmonics) |
| `C5` | Exercise | `cadence` | `1.0` | `120` | Moderate step-like periodic motion |
| `C6` | Exercise | `cadence` | `2.0` | `120` | Strong step-like periodic motion |
| `C7` | Exercise | `periodic_hr` | `1.0` | `120` | Periodic motion near heart rate (`1.05 * mean_bpm / 60` Hz) |
| `C8` | Exercise | `cardiac_corr` | `1.0` | `120` | Motion locked to the cardiac cycle (`np.roll(ppg, 12)`) |

### 2. Separation Methods

- **FastICA** (`n_components=2`, `whiten="unit-variance"`, `fun="logcosh"`, `max_iter=2000`)
- **NMF** (`n_components=2`, `init="nndsvda"`, `max_iter=5000`, shifted to non-negative inputs via channel-wise min subtraction)
- **PCA** (`n_components=2`)
- **Raw red** (unprocessed channel 0 baseline, sign-aligned)

> **Note:** Blind methods use oracle component selection (`pick(S, ref)`) against the true cardiac source to resolve permutation and sign ambiguity—standard in BSS evaluation, though favourable to blind separation.

### 3. Evaluation Metrics

- **Waveform fidelity:** Pearson correlation ($r$), Normalized Mean Squared Error (`nmse`), and output SNR (`snr_out_db`).
- **BSS-Eval decomposition:** Simplified `sdr_db`, `sir_db`, and `sar_db` projected onto the two true sources.
- **Clinical heart-rate & beat metrics:** 10 s windowed heart-rate MAE (`hr_mae_bpm`) and failed windows (`hr_fail_windows`) relative to ECG R-peaks, plus beat-detection F1 (`beat_f1`, `TOL = 0.15 s` after calibrated `LAG`), extracted after a 3rd-order `[0.5, 4.0] Hz` Butterworth bandpass filter.

---

## Targeted Identifiability Experiments & H1 Test

1. **Experiment A — Source Dependence:** Sweeps target correlation $\rho \in [0, 0.99]$ via $s_{\text{motion}} = \rho \cdot s_{\text{PPG}} + \sqrt{1 - \rho^2} \cdot \text{noise}$ and tracks `FastICA` and `NMF` reconstruction error.
2. **Experiment B — Gaussianity:** Compares `FastICA` recovery on two independent **Gaussian** sources vs. a non-Gaussian **Laplace** control under the same `2 × 2` mixing matrix `[[1.0, 0.6], [0.4, 1.0]]`.
3. **Experiment C — Mixing Matrix Conditioning:** Sweeps $c \in [0, 0.99]$ for $A = \begin{bmatrix} 1 & c \\ c & 1 \end{bmatrix}$ ($\kappa(A) = \frac{1+c}{1-c}$), comparing blind `FastICA` against an oracle $A^{-1}$ baseline.
4. **Sharp-vs-Smooth Test (`step_vs_smooth`):** For each seed, compares the residual sum of squares (RSS) of the best two-level step fit against a quadratic polynomial fit (equal parameter count; ratio $< 1$ favours a step), evaluated across realizations with a one-sided binomial sign test ($\alpha = 0.05$).

---

## Key Findings (10-Seed Run)

- **Overall (`C0`–`C8`):** `NMF` achieves the highest overall accuracy (`r = 0.986`, `NMSE = 0.027`, `HR MAE ≈ 0.09 bpm`). `FastICA` averages `r = 0.944` (with mean HR error inflated by a few failed realizations), while `PCA` and `Raw red` trail behind.
- **Cardiac-locked motion (`C8`):** `FastICA` consistently degrades across every realization (`r ≈ 0.78–0.79`, mean `r = 0.786`), demonstrating a systematic failure caused by violating source independence. `NMF` remains substantially stronger (`r ≈ 0.93`, mean `0.932`).
- **Periodic motion near HR (`C7`):** Spectral proximity alone does not break ICA independence (`r = 0.998`), whereas `PCA` degrades sharply (`r = 0.719`, `HR MAE = 6.75 bpm`).
- **Experiment A (Dependence):** `FastICA` error stays flat across $\rho = 0\text{–}0.88$ with no consistent breakpoint (`6 of 10` seeds favour step, not significant). The drop at $\rho \approx 0.99$ occurs because the motion source itself carries the cardiac pulse rather than from improved separation.
- **Experiment B (Gaussianity):** Gaussian sources show erratic recovery (`|r|` ranging from `~0.73` to `1.00`), whereas Laplace sources are consistently recovered (`|r| ≈ 0.997` across every realization).
- **Experiment C (Conditioning):** Reconstruction error grows smoothly with $\kappa(A)$; the step model never wins (`0 of 10` seeds).
- **Conclusion for H1:** These simulations **do not support a sharp transition** as identifiability assumptions degrade continuously. The clearest identifiability effect is the systematic breakdown under cardiac-locked motion (`C8`).

---

## Limitations & Next Steps

- **Synthetic assumptions:** Linear, stationary, fixed mixing with Gaussian sensor noise does not capture nonlinear, time-varying optical coupling in real wearable PPG.
- **Channel count:** Assumes three observations (red PPG, IR PPG, accelerometer); single-channel PPG is underdetermined for two sources.
- **Oracle component selection:** Uses ground truth to select and sign-align the cardiac component.
- **Experiment A confound:** At high $\rho$, motion carries the pulse signal directly.
- **Future validation:** Evaluate on real public wearable PPG benchmarks such as **PPG-DaLiA**, **Wrist PPG**, and **IEEE SPC 2015**.

---

## Optional Result Exports

Running the final cell (**Section 11**) exports all intermediate and summary tables to CSV files in the working directory:

- `bss_conditions_results.csv`
- `bss_expA_results.csv`
- `bss_expB_results.csv`
- `bss_expC_results.csv`
- `bss_h1_results.csv`
