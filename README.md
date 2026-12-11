# Forecasting HIV Viral Load and CD4 Trajectories 

Statistical, mixed-effects, Bayesian and deep-learning models forecast each patient's next viral load and CD4 count in the cohort. Every model is compared with a naive last-value baseline, using one biomarker at a time (single-channel, SC) or both together (multichannel, MC).


## Models compared
All paths are relative to `notebooks/`. `rna/` holds the viral-load notebooks and `cd4/` the CD4 ones.

| Model | Channels | Notebook folder |
|---|---|---|
| ARIMA(1,1,0) | single | `02_single_channel/{rna,cd4}/arima_*_fixed` |
| Hierarchical Bayesian AR(1) (ARIMA + MCMC, PyMC/NUTS) | single | `02_single_channel/{rna,cd4}/arima_mcmc_*_fixed` |
| Non-linear mixed effects (decay / growth curves), rolling | single | `02_single_channel/{rna,cd4}/nlme_rolling_*` |
| LSTM | single | `02_single_channel/{rna,cd4}/lstm_*_fixed` |
| LSTM + Monte Carlo dropout | single | `02_single_channel/{rna,cd4}/mc_dropout_lstm_*_fixed` |
| Lasso / Ridge / Elastic Net on 14 engineered features | single | `04_single_channel_baseline` |
| Multivariate LSTM | multi | `03_multichannel/multichannel/LSTM_multivariate` |
| VARMAX | multi | `03_multichannel/multichannel/varmax` |
| Hierarchical Bayesian multivariate NLME (PyMC, LKJ prior) | multi | `03_multichannel/multichannel/nlme_multivariate` |

Every model is scored with one-step-ahead RMSE and MAE, and compared with a naive last-value forecast (ŷₜ₊₁ = yₜ) on exactly the same windows and folds.

## Repository layout
```
notebooks/
  01_preprocessing/
    01_counts.ipynb              exploratory analysis of the visit counts per patient
    02_merge.ipynb               CD4 log-transform, VL–CD4 merge and subsequent cleaning
    03_pca.ipynb                 PCA of the merged dataset
  02_single_channel/
    rna/                         viral load
      arima_rna_fixed/
      arima_mcmc_rna_fixed/
      lstm_rna_fixed/
      mc_dropout_lstm_rna_fixed/
      nlme_rolling_rna/
      nlme_rna_fixed/            additional variant: leave-last-visit-out NLME (one forecast per patient)
    cd4/                         CD4 count
      arima_cd4_fixed/
      arima_mcmc_cd4_fixed/
      lstm_cd4_fixed/
      mc_dropout_lstm_cd4_fixed/
      nlme_rolling_cd4/
      nlme_cd4_fixed/            additional variant: leave-last-visit-out NLME (one forecast per patient)
  03_multichannel/multichannel/
    LSTM_multivariate/
    varmax/
    nlme_multivariate/           hierarchical Bayesian NLME (PyMC)
  04_single_channel_baseline/    Lasso / Ridge / Elastic Net, for viral load and CD4
```
When run, each model notebook writes its fold-level and summary metrics, and its plots, into its own folder.

## Reproducing
1. Run the notebooks in notebooks/01_preprocessing in order.
2. Run any model notebook.


## Setup
```bash
pip install -r requirements.txt
jupyter lab
```


