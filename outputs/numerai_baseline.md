# Numerai baseline — v6.0, LightGBM on 'medium' (351 features), target target, every 4th era

Train: 209 of 835 eras; validation: 101 of 401 eras (2019-01-04 .. 2026-09-04). Columns: mean per-era numerai_corr | std | sharpe (mean/std) | t (sharpe·√n) | max drawdown (cum corr) | share of eras > 0 | n eras.

| model | target | mean | std | sharpe | t | max dd | pos | n | note |
|---|---|---|---|---|---|---|---|---|---|
| ours, raw | target | +0.0275 | 0.0202 | 1.36 | +13.7 | 0.036 | 0.89 | 101 | feature exposure max 0.25, mean 0.065 |
| ours, feature-neutralized (100%) | target | +0.0265 | 0.0224 | 1.18 | +11.9 | 0.028 | 0.93 | 101 | FNC-style |
| ours, NCORR (Numerai neutralizer) | target | +0.0307 | 0.0228 | 1.34 | +13.5 | 0.037 | 0.89 | 101 | payout metric |
| ours, raw | target_jupiter_20 | +0.0179 | 0.0212 | 0.84 | +8.5 | 0.057 | 0.82 | 101 | feature exposure max 0.25, mean 0.065 |
| ours, feature-neutralized (100%) | target_jupiter_20 | +0.0180 | 0.0205 | 0.87 | +8.8 | 0.043 | 0.82 | 101 | FNC-style |
| ours, NCORR (Numerai neutralizer) | target_jupiter_20 | +0.0205 | 0.0235 | 0.88 | +8.8 | 0.058 | 0.82 | 101 | payout metric |
| ours, raw | target_jupiter_60 | +0.0275 | 0.0202 | 1.36 | +13.7 | 0.036 | 0.89 | 101 | feature exposure max 0.25, mean 0.065 |
| ours, feature-neutralized (100%) | target_jupiter_60 | +0.0265 | 0.0224 | 1.18 | +11.9 | 0.028 | 0.93 | 101 | FNC-style |
| ours, NCORR (Numerai neutralizer) | target_jupiter_60 | +0.0307 | 0.0228 | 1.34 | +13.5 | 0.037 | 0.89 | 101 | payout metric |
| benchmark lgbm_jupiter_60 | target | +0.0359 | 0.0195 | 1.85 | +18.6 | 0.003 | 0.99 | 101 | corr with our preds 0.67 |
| benchmark lgbm_jupiter_60 | target_jupiter_20 | +0.0252 | 0.0216 | 1.17 | +11.7 | 0.019 | 0.87 | 101 | corr with our preds 0.67 |
| benchmark lgbm_jupiter_60 | target_jupiter_60 | +0.0359 | 0.0195 | 1.85 | +18.6 | 0.003 | 0.99 | 101 | corr with our preds 0.67 |
| (same-era check) ours NCORR vs this benchmark raw | target | +0.0307 | 0.0228 | 1.34 | +13.5 | 0.037 | 0.89 | 101 | eras with benchmark coverage |

Per-era corr (raw), by year of era index:

- eras 0–48: mean +0.0393, pos 0.92, n 13
- eras 52–100: mean +0.0150, pos 0.69, n 13
- eras 104–152: mean +0.0424, pos 1.00, n 13
- eras 156–204: mean +0.0280, pos 1.00, n 13
- eras 208–256: mean +0.0341, pos 1.00, n 13
- eras 260–308: mean +0.0258, pos 0.92, n 13
- eras 312–360: mean +0.0090, pos 0.62, n 13
- eras 364–400: mean +0.0266, pos 1.00, n 10
