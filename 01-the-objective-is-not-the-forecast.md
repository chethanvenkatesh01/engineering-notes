# The objective is not the forecast

**Engineering note 01 · Chethan Venkatesh · 29 December 2026**

A forecasting system often minimizes the distance between an estimate and an observation. A decision system has a different job: pick an action whose consequences are good under the uncertainties that actually matter. Treating those as the same is a surprisingly consequential modeling error.

## A small experiment

Consider a one-period stock decision: place an order of q units before seeing demand d. If shortage costs C_u per unit and surplus costs C_o per unit, the realized loss is

L(q,d) = C_u max(d-q,0) + C_o max(q-d,0).

This is a classical newsvendor problem. The loss is piecewise linear, and the probability at which the expected marginal loss changes sign is C_u / (C_u + C_o). In an empirical sample, a corresponding demand quantile minimizes the empirical loss. The forecast mean itself does not generally solve this decision.

The distinction is visible in a simple, independently generated experiment: 2,000 training samples, two independent test scenarios of 5,000 periods each, and three policies fixed using the training observations. Demand is a mixture of two rounded and truncated Gaussian components. One test scenario follows the training distribution; the other has more peak periods and higher average demand.

The full code, seed, test suite and raw numbers are in [Decision Science Lab](https://github.com/chethanvenkatesh01/decision-science-lab).

At shortage cost five times surplus cost, on the stationary test sample:

| Policy | Order units | Mean absolute error | Mean realized cost |
| --- | ---: | ---: | ---: |
| Rounded forecast mean | 92 | 22.73 | 69.01 |
| Empirical median | 84 | 21.70 | 81.91 |
| Cost-based quantile | 125 | 40.41 | 56.05 |

The cost-based quantile is a worse point estimate by absolute error, but a better decision under the specified loss. No advanced neural model is required to reveal that discrepancy. What changes is the objective.

## The objective still needs evidence

The conclusion is not that quantiles always win. When I change the demand distribution, the policies remain fixed. Under a 1:3 shortage-to-surplus cost ratio, the cost quantile produces a mean realized cost of 38.64 while the median produces 35.02. Optimizing a well-specified loss against the wrong distribution can select a worse action.

This illustrates why it is useful to separate at least three questions:

1. How well does the model characterize the uncertainty?
2. Does the decision objective reflect the real consequences and constraints?
3. Does the resulting policy generalize when the environment changes?

Even an optimal solution to a mathematical formulation can be wrong for the real decision if the formulation or its inputs are wrong.

## What I would test next

Before treating the policy as operationally credible, test sensitivity to unit costs, alternative demand distributions, independently sampled seeds and the dynamics of sequential inventory. In real retail settings, sales can censor unmet demand; estimating demand from observed sales alone is not enough when stock availability depends on prior decisions.

The experiment here is deliberately bounded. It is synthetic, uses a single fixed training seed, and excludes lead times, substitutions and capacity constraints. It demonstrates a failure mode in the mapping from prediction to action, not a production performance claim or a new forecasting method.

The principle is simple: evaluate a forecast as a forecast, and evaluate a decision by its consequences. Neither metric can substitute for the other.
