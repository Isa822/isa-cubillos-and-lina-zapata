# HypoTest — Interactive Hypothesis Testing Tool

## Overview

A single-page HTML/CSS/JavaScript application that implements interactive hypothesis testing in two modes:

- **C8 — Manual Mode**: Manually set all parameters (proportion or mean), choose tail direction and α, and visualize the p-value on an animated normal curve.
- **C9 — CSV Mode**: Upload any two-group CSV file; the tool auto-detects test type (proportion vs. mean), computes the z-statistic, and displays full results on a normal curve.

---

## Files Included

| File | Description |
|------|-------------|
| `index.html` | Main application (all HTML, CSS, and JS in one file) |
| `G11_T3_L4_C8C9_example_mean_data.csv` | Example CSV with two groups of numerical scores |
| `G11_T3_L4_C8C9_example_proportion_data.csv` | Example CSV with two groups and binary (0/1) success column |
| `README.md` | This file |

---

## How to Open the Webpage

### Option A — Locally (no server needed)
1. Download all files to the same folder.
2. Double-click `index.html` to open it in any modern browser (Chrome, Firefox, Edge, Safari).
3. No installation or server required.

### Option B — GitHub Pages (deployed version)
> **Live URL**: *(paste your GitHub Pages URL here after deploying)*

---

## Testing C9 Mode — Step-by-Step

### Using the Mean Data File (`G11_T3_L4_C8C9_example_mean_data.csv`)

1. Click the **C9 — CSV Mode** tab.
2. Click the upload zone (or drag-and-drop) and select **`G11_T3_L4_C8C9_example_mean_data.csv`**.
3. The tool auto-detects two groups: `control` and `treatment`.
4. **Group Column**: `group` (auto-selected).
5. **Benchmark Group**: `control` | **Test Group**: `treatment`.
6. Set **Test Direction**: `Right-tailed` (we expect treatment scores to be higher).
7. Set **α = 0.05**.
8. Click **▶ Run Hypothesis Test**.
9. Expected result: z ≈ −10.7, p < 0.0001 → **Reject H₀** (treatment mean is significantly higher).

---

### Using the Proportion Data File (`G11_T3_L4_C8C9_example_proportion_data.csv`)

1. Click the **C9 — CSV Mode** tab.
2. Upload **`G11_T3_L4_C8C9_example_proportion_data.csv`**.
3. The tool auto-detects the `success` column as binary (0/1) → **Proportion Test**.
4. **Group Column**: `group` | **Benchmark Group**: `groupA` | **Test Group**: `groupB`.
5. Set **Test Direction**: `Two-tailed`.
6. Set **α = 0.05**.
7. Click **▶ Run Hypothesis Test**.
8. Expected result: z ≈ 3.56, p ≈ 0.0004 → **Reject H₀** (proportions differ significantly).

---

## C8 Manual Mode — Features

| Feature | Implementation |
|---------|----------------|
| Sliders + input boxes | All parameters have both |
| Test direction | Left / Right / Two-tailed selector |
| Significance level α | Slider + number input |
| Proportion mode | p₀, p̂, n → computes z = (p̂ − p₀) / √(p₀(1−p₀)/n) |
| Mean mode | μ₀, x̄, σ, n → computes z = (x̄ − μ₀) / (σ/√n) |
| Normal curve | Canvas-drawn with shaded p-value region |
| Critical values | Shown as dashed amber lines on the curve |
| z-statistic | Shown as a pink vertical line on the curve |
| Decision | Color-coded "Reject H₀" or "Fail to Reject H₀" banner |
| Conclusion | Contextual text based on decision |
| Error types | Type I and Type II error explanations |

---

## Deploying to GitHub Pages

1. Create a new GitHub repository.
2. Upload all files (`index.html`, both CSV files, `README.md`).
3. Go to **Settings → Pages**.
4. Under **Source**, select the `main` branch and `/ (root)`.
5. Click **Save**. Your site will be live at `https://<username>.github.io/<repo-name>/`.

---

## Technical Notes

- **No external dependencies** except Google Fonts (loaded via CDN).
- All statistical computations are implemented in pure JavaScript:
  - Normal CDF via the error function (erf) polynomial approximation.
  - Inverse normal via bisection search.
  - z-test for both proportions (pooled SE) and means (Welch-style unpooled SE).
- Canvas API used for all curve drawing — no charting libraries required.
"# isa-cubillos-and-lina-zapata" 
