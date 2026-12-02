# ML-Based Prediction and Optimization of C-Phycoerythrin Recovery

A dry-lab machine-learning project that predicts and optimizes C-phycoerythrin (C-PE) recovery from the thermotolerant cyanobacterium *Potamosiphon* sp. UFPS003 using published experimental extraction data.

## Project overview

This project investigates how three extraction parameters influence C-PE recovery:

- **pH** — extraction buffer pH
- **Extraction time** — minutes
- **Agitation speed** — rpm

The notebook compares regression models, interprets the selected model using feature-importance methods and SHAP, searches for promising operating conditions, and provides an interactive Gradio prediction demo.

**Project type:** Dry-lab, AI-based process optimization  
**Course context:** Downstream Processing (DSP), B.Tech Biotechnology, Semester 5, UPES  
**Environment:** Google Colab / Python

## Dataset

The analysis uses **42 published experimental runs** transcribed from the research article cited below. The data are experimental measurements; no synthetic observations were generated.

Expected input file:

```text
cpe_extraction_combined_real_dataset.csv
```

The notebook expects these columns:

| Column | Description |
|---|---|
| `pH` | Extraction buffer pH |
| `Time_min` | Extraction time in minutes |
| `Speed_rpm` | Extraction/agitation speed in rpm |
| `Recovery_pct` | C-PE recovery per biomass (% w/w); primary prediction target |
| `Purity_Index` | A620/A280-type purity ratio; secondary target |
| `Biomass_Buffer_Ratio` | Biomass-to-buffer ratio, varied in Stage 1 |
| `Molarity_mM` | Buffer molarity, varied in Stage 1 |
| `Buffer_Type` | Sodium or potassium phosphate, varied in Stage 1 |
| `Source_Table` | Identifies the source experimental stage |

### Data-handling notes

Two experimental stages are pooled in the 42-row dataset:

- **Stage 2:** 20 central composite design (CCD) runs, varying pH, time, and speed.
- **Stage 1:** 22 factorial-screening runs, which also varied biomass-to-buffer ratio, buffer molarity, and buffer type.

The main model uses pH, time, and speed only. The other Stage 1 variables are therefore not represented directly, which contributes to unexplained variation between the stages.

One CCD axial-point value is recorded as a negative extraction time (`-3.63 min`), which is not physically achievable. The notebook clips this value to `0.5 min`, flags the affected row, and checks the result again with that row excluded.

## Methods and workflow

The notebook is designed to be run from top to bottom.

1. **Setup and data loading** — install required packages, load the CSV, and inspect the dataset.
2. **Data cleaning** — label the experimental stages and handle the negative-time axial point transparently.
3. **Exploratory data analysis** — examine distributions, parameter–recovery relationships, and correlations.
4. **Model training and comparison** — evaluate four regressors using 5-fold cross-validation:
   - Linear Regression
   - Quadratic Polynomial Regression with Ridge regularization (RSM-style)
   - Random Forest Regressor
   - Gradient Boosting Regressor
5. **Sensitivity checks** — assess the effect of the pooled stages and the clipped time observation; evaluate purity as a secondary target.
6. **Explainability** — inspect built-in feature importance and SHAP values for the selected model.
7. **Optimization** — search a dense grid of candidate conditions, use 30 bootstrap models to estimate prediction variability, and compare with a Stage 2 quadratic-model cross-check and the paper's reported optimum.
8. **Interactive demo** — launch a Gradio interface to explore predicted C-PE recovery at user-selected conditions.

The notebook also saves generated plots in a `figures/` directory.

## Main findings

- **Gradient Boosting** performs best among the four compared models on the pooled dataset, with an approximate cross-validated \(R^2\) of 0.56.
- The pooled-stage model identifies **pH and agitation speed** as the strongest contributors to predicted recovery; extraction time ranks lower in this particular pooled analysis.
- The model's suggested operating region is approximately **pH 6.25–6.6, 40–50 minutes, and around 1000 rpm**.
- This is broadly close to the source paper's reported condition of **pH 5.8, 50 minutes, and 1000 rpm** using potassium phosphate buffer.
- The model's highest predicted value should not be treated as a guaranteed experimental yield. Its prediction is higher than the best measured recovery in the dataset, so the proposed conditions require laboratory validation.

These findings are specific to the available dataset and the three model inputs. In particular, the pooled stages include additional Stage 1 variables that are not inputs to the main model.

## Requirements

The notebook uses:

- Python 3
- NumPy
- pandas
- Matplotlib
- seaborn
- scikit-learn
- SHAP
- Gradio

Google Colab already includes most scientific Python packages. The notebook installs SHAP and Gradio in its setup section.

## How to run

### Option 1: Google Colab

1. Upload `cpe_recovery_ml_optimization (1).ipynb` to Google Colab.
2. Upload `cpe_extraction_combined_real_dataset.csv` when the notebook prompts for it, or add it to the Colab working directory.
3. Run the notebook cells **in order**, from the setup section to the final Gradio section.
4. When the final cell runs, use the Gradio sliders to change pH, extraction time, and agitation speed.
5. Use the built-in buttons to load either the paper's reported optimum or the model's suggested optimum.

### Option 2: Local Jupyter environment

1. Place the notebook and CSV file in the same directory.
2. Install the dependencies:

   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn shap gradio
   ```

3. Open the notebook in Jupyter Notebook or JupyterLab.
4. Run all cells in order.
5. The Gradio interface will launch when the final cell is executed.

If the CSV is not in the working directory, the notebook raises a `FileNotFoundError` outside Google Colab.

## Repository structure

A suggested project folder layout is:

```text
project/
├── README.md
├── cpe_recovery_ml_optimization.ipynb
├── cpe_extraction_combined_real_dataset.csv
└── figures/
    ├── fig1_distributions.png
    ├── fig2_scatter.png
    ├── fig3_correlation.png
    ├── fig4_model_comparison.png
    ├── fig5_shap_summary.png
    ├── fig6_shap_dependence.png
    └── fig7_response_surfaces.png
```

The `figures/` directory and its plots are generated when the relevant notebook cells run.

## Limitations

- The dataset contains only 42 observations, so model estimates and the apparent optimum are subject to uncertainty.
- Stage 1 and Stage 2 differ in experimental design and in additional buffer-related variables. The main model does not include all of those variables.
- Feature importance and SHAP describe patterns learned by the model; they do **not** establish causal effects.
- Tree-based predictions are piecewise constant and may produce optimistic values when favourable splits from different observations are combined.
- The proposed operating window is a computational recommendation, not a validated extraction protocol. Confirm it with controlled laboratory experiments before drawing process-level conclusions.

## Reference

Vergel-Suarez, A. H., García-Martínez, J. B., López-Barrera, G. L., Urbina-Suarez, N. A., & Barajas-Solano, A. F. (2024). *Influence of Critical Parameters on the Extraction of Concentrated C-PE from Thermotolerant Cyanobacteria*. **BioTech, 13**(3), 21.

https://doi.org/10.3390/biotech13030021

The article is open access under the Creative Commons Attribution (CC BY 4.0) license.

---

*Prepared as the project documentation for the accompanying Jupyter notebook.*
