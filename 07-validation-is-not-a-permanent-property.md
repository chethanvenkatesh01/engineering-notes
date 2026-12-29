# Validation is not a permanent property

*Engineering note · Time, overlap and the limits of a calibrated estimate*

A model may pass a properly separated validation exercise and still fail in a later regime. That is not necessarily leakage or a mistake in the original experiment: validation estimates performance under a specified distribution and information set. Neither is guaranteed to remain fixed. A strong evaluation should reveal what changes, not merely rank models once.

## Forecasts: a useful baseline can become the winner

The [forecasting research study](https://github.com/chethanvenkatesh01/forecasting-research-lab/blob/main/FORECAST_SELECTION_STUDY.md) uses seven official U.S. Census monthly retail sales categories (1994–2024). Classical damped Holt and direct ridge models selected hyperparameters on 2010–2013 targets, with 2014 excluded as tuning/evaluation targets. From 2015 onward, each forecast is trained on the observed prefix, with a common target period and four horizons. The design explicitly tests that perturbing future observations cannot change an earlier prediction. No future target tunes the model. The study generated 20,160 forecasts and 15,372 mature-residual-based nominal 90% intervals.

| Period | Direct ridge macro MAE / last-value MAE | Direct ridge interval coverage |
| --- | ---: | ---: |
| 2015–2019 | 0.852 | 88.4% |
| 2020–2021 | 1.050 | 67.1% |
| 2022–2024 | 1.228 | 99.6% |

The ratios equally weight category/horizon cells; below one is better than last-value. In the first period ridge is descriptively better, but in the two later periods it loses to the baseline. Nominal 90% intervals were too narrow relative to observed outcomes during the shock; all six methods undercovered (56.7–67.7%). Later, every method overcovered (99.0–99.7%). Higher coverage is not automatically better: very wide intervals can be useless, so the study reports a width-and-miss interval score as well.

This is revised, seasonally adjusted *nominal revenue*, not a real-time-vintage dataset or a measure of units. Related categories and overlapping horizons are not independent. Those limitations constrain what the experiment can establish, even with a computationally clean split.

## Causal estimates: better overlap diagnostics do not guarantee better inference

A separate [causal simulation](https://github.com/chethanvenkatesh01/decision-science-lab/blob/main/CAUSAL_STUDY.md) gives the investigator known population effects, measured and hidden confounding, and control over overlap. Across 640 datasets and 2,880 specifications, simple cross-fitted AIPW (augmented inverse-probability weighting) substantially reduced errors in the deliberately favorable measured-confounding case. At sample size 2,000, using all observed covariates, AIPW RMSE was 0.135 while the raw treatment-control difference had RMSE 1.694.

That success is conditional. Under weak overlap, AIPW RMSE was 0.586 and nominal 95% Wald coverage only 68.75%. Increasing propensity clipping improved effective sample sizes but worsened RMSE and coverage in this design. With hidden confounding, the complete observed-covariate specification had mean bias +2.997, and 0 of 80 intervals contained the true population effect. Cross-fitting does not establish identification, and a more stable-looking set of weights does not establish accuracy.

The study also computes a separate population policy regret using known treatment effects, not observed individual outcomes. When the outcome specification omitted one measured feature, AIPW recovered an average effect reasonably well (RMSE 0.164), while the learned heterogeneous policy incurred regret 0.561 in the simulation's arbitrary units. It is possible to estimate an average accurately and still choose poorly.

## Evaluate the contract, not just the headline

These are distinct experiments, not an integrated deployed system. Together they illustrate three review questions worth asking:

1. What is the test distribution and what information was available to the fit or decision at that moment? An archived revised dataset is not a historical information set.
2. What failures become visible when a relevant assumption is deliberately broken? Report shifted performance with an honest denominator rather than the most favorable regime alone.
3. Is the target actually the decision? A point estimate, interval calibration, identification claim and policy utility are different quantities; none can be inferred solely from the others.

For reproducibility, both labs publish the fixed computational design, source or generation method, complete machine-readable aggregates, focused tests and replay commands. Results are descriptive measurements of bounded questions, not production or universal guarantees. Validation is an ongoing empirical obligation, not a permanent credential attached to a model.
