# Replication Package

Replication materials for *"Exchange Rate Responses of CNY and VND to Federal Reserve Communication and Actions."*

This folder is organized to match the three links cited in the manuscript's Appendix A (GitHub source code, Database on Google Drive, Output files on Google Drive). Suggested split when uploading:

| Appendix A link | Upload this folder |
|---|---|
| GitHub — source code | `code/` |
| Google Drive — database | `data/` |
| Google Drive — output files | `output/` |

If you'd rather keep everything in one Drive folder, that's fine too — just share this whole `Replication_Package/` folder and update the Appendix A links to point to the single shared folder.

## Folder structure

```
Replication_Package/
├── README.md
├── code/
│   └── replication_notebook.ipynb     <- single notebook: data cleaning → estimation → tables → Figure 1
├── data/
│   ├── raw/                           <- original source files (unchanged)
│   │   ├── Thử 3.xlsx
│   │   ├── FOMC_Dữ_liệu_tổng_hợp_09_05_2026.xlsx
│   │   └── % Thay doi ty gia USD_no_percent.csv
│   └── processed/                     <- cleaned data produced by the notebook
│       ├── daily_panel_clean.csv      <- daily merged dataset (FX % change, Regime, Comm1-7, Maintain, DXY)
│       ├── fed_funds_rate.csv         <- Fed Funds Effective Rate level series
│       └── panel_long.csv             <- long-format China/Vietnam panel used in estimation
└── output/
    ├── tables/
    │   └── Panel_OLS_FE_Results.xlsx  <- Tables 1, 1B, 2, 2B, 3, 4, 5
    └── figures/
        └── figure1_fedfunds_fx_regimes.png  <- redrawn Figure 1
```

## How to run

1. Open `code/replication_notebook.ipynb` in Jupyter.
2. Run all cells in order. The notebook reads files from `../data/raw/`, writes cleaned data to `../data/processed/`, and writes results to `../output/tables/` and `../output/figures/`.
3. Requires: `pandas`, `numpy`, `statsmodels`, `linearmodels`, `matplotlib`, `openpyxl`.

## What's in the notebook

1. **Load & clean raw data** — reads `Thử 3.xlsx`, maps the Vietnamese sub-header row to short variable names, fixes comma-decimal numbers, builds `data/processed/daily_panel_clean.csv`. Also pulls the literal Fed Funds Effective Rate level series from `FOMC_Dữ_liệu_tổng_hợp_09_05_2026.xlsx` (needed only for Figure 1).
2. **Build the panel** — stacks China and Vietnam into one long panel and constructs the `Maintain × Comm_k` interaction terms.
3. **Estimation** — Panel OLS with entity fixed effects (clustered SE) and Pooled OLS with a country dummy (Newey-West/HAC SE), for both the no-regime and with-regime specifications (Tables 1, 1B, 2, 2B).
4. **Sliding-window robustness** — re-estimates the with-regime model over event windows from `[-3,15]` to `[-5,21]` around FOMC dates (Table 3).
5. **Optimal lag selection** — AIC/BIC-based lag choice (1–5 lags) for each window (Table 4).
6. **Panel FE vs. Pooled+Dummy comparison** — side-by-side coefficients for the key variables (Table 5).
7. **Figure 1** — redrawn with `matplotlib`: Fed Funds Effective Rate (left axis, black line) and USD/CNY, USD/VND daily % change (right axis) shaded by monetary-policy regime. The five regimes are recovered directly from the data by Fed Funds rate level:

   | Regime code | Fed Funds rate range | Label |
   |---|---|---|
   | 1 | 0.04%–0.25% | Zero Lower Bound |
   | 2 | 0.33%–1.10% | Accommodative |
   | 3 | 1.54%–2.45% | Normal |
   | 4 | 3.08%–4.33% | Restrictive |
   | 5 | 4.57%–5.33% | Tight |

## Note on the previous figure / images

The manuscript's old Appendix images included six screenshots with leftover Vietnamese draft text (brainstorming notes, not meant for the final submission). A check of the document's internal XML confirmed only one image (the Fed Funds/FX chart) is actually displayed anywhere in the manuscript — the other 25 embedded images, including those six, are leftover/unreferenced files with no visual presence in the document. They have been removed from the manuscript package; Figure 1 above is its clean, code-generated replacement.
