# A feasible answer is not an optimal answer

*Engineering note · Optimization, evidence, and failure semantics*

An optimizer's most consequential output may be its status, not its objective. A search that has not found an answer is not necessarily a demonstration that no answer exists. An inexpensive answer may satisfy every constraint while being far from optimal. And a fractional relaxation may establish a useful lower bound without providing an implementable solution.

Those distinctions become particularly important when heuristics are evaluated against an exact solver. Reporting only the cost of successful runs silently changes which problems are counted. This can reward the method that succeeds on the easiest subset.

## A controlled experiment

Consider the classical capacitated generalized assignment problem. Each task must be assigned to one compatible resource, consuming an integer amount of that resource's capacity and incurring an integer cost. Each resource has a finite capacity. The objective is to minimize total cost without violating a capacity or eligibility constraint.

In the [constraint-optimization-lab experiment](https://github.com/chethanvenkatesh01/constraint-optimization-lab/blob/main/GAP_PROTOCOL.md), 144 deterministic synthetic instances span three sizes (10, 24 and 48 tasks), four scenario families and 12 seeds per family/size cell. Three families contain a planted feasible solution; the fourth has insufficient aggregate capacity. Two deterministic heuristics (cheapest feasible resource; scarcity/regret), an integer optimizer through SciPy/HiGHS, and an LP relaxation all see identical inputs.

Every returned integer assignment is independently checked against task membership, eligibility, capacity and objective. Independent enumeration and exact dynamic programming agree with the solver on all 48 small instances. The larger integer optimality claims rely on solver optimal termination with a matching finite solver-reported bound and a validated primal witness; they are not independent dual proofs. All 36 capacity-deficit cases additionally have an arithmetic certificate.

| Synthetic scenario | Cheapest completion | Scarcity/regret completion | Integer solver optimal |
| --- | ---: | ---: | ---: |
| Loose dense | 36/36 | 36/36 | 36/36 |
| Tight dense | 21/36 | 29/36 | 36/36 |
| Tight sparse | 5/36 | 30/36 | 36/36 |
| Capacity deficit | 0/36 | 0/36 | 0/36 |

The last row is categorically different: all 36 cases are provably infeasible; the heuristic failures are merely dead ends. 108 integer optima were certified on this solver run. The individual witness and bound records make the result auditable, rather than requiring trust in an aggregate table.

## The ranking that changes when the denominator changes

On tight-sparse cases, the cheapest baseline's mean relative cost gap is just 1.69%; scarcity/regret's is 3.23%. A table of only those two figures could suggest using cheapest.

But cheapest completes five cases while scarcity/regret completes thirty. Their conditional means summarize different subsets. On the four cases completed by both, their costs are identical. In tight-dense cases, both complete nineteen problems; scarcity/regret has lower cost on eighteen of those nineteen. Completion rate and paired cost comparisons tell a story that conditional objective quality alone cannot.

This suggests a reporting contract for decision systems:

- Separate valid feasible, verified optimal, infeasible and unknown outcomes; retain heuristic dead ends as unknown, not proof.
- Independently validate returned decision witnesses. Preserve relevant solver bounds and explicitly distinguish a lower bound from a usable action.
- Report completion and conditional quality together, then also compare methods on shared valid cases. Never assign a fictitious cost gap to a failed solution.
- Record inputs, evaluation settings and source versions; retain machine-readable per-instance results and executable replay checks.

The underlying asymmetry is not unique to optimization. In a separate [simulation of causal estimation](https://github.com/chethanvenkatesh01/decision-science-lab/blob/main/CAUSAL_STUDY.md), AIPW under measured confounding remained reasonably accurate for an average treatment effect when an outcome covariate was omitted, yet the corresponding heterogeneous policy had regret 0.561 (in the simulation's units). Identifying an average does not establish the quality of the policy that acts on individual conditional estimates. In a separate [public-data forecasting study](https://github.com/chethanvenkatesh01/forecasting-research-lab/blob/main/FORECAST_SELECTION_STUDY.md), direct ridge beat last-value by 14.8% in macro MAE in 2015–2019, then was 5.0% and 22.8% worse in the next two periods. The same reported advantage should not be assumed outside the measured period. In each problem the decision-relevant validation target is more specific than the attractive headline metric.

## Boundaries and reproducibility

These assignment instances are deliberately synthetic, not industrial workloads or a comprehensive external optimization benchmark. Scenarios share seeds; neither the paired descriptive outcomes nor the single-host solver timings establish statistical superiority or broad production scaling. The causal and forecast results are from distinct experiments, not outcomes of an integrated deployed system. The forecast observations are revised historical data, not exact real-time vintages.

The reproducible optimization lab includes `GAP_PROTOCOL.md`, generated instance fingerprints, all 576 method-instance records, and 19 regression tests. `python verify_gap_results.py` checks published evidence; with the pinned optional open-source solver installed, `python verify_gap_results.py --rerun` repeats the benchmark and checks semantic outcomes. The benchmark exercised SciPy 1.17.0 and NumPy 2.3.5. The formal model uses the public [SciPy MILP API](https://docs.scipy.org/doc/scipy-1.17.0/reference/generated/scipy.optimize.milp.html) and [HiGHS](https://github.com/ERGO-Code/HiGHS) solver; generated examples and implementations are independent research demonstrations.

A useful optimization system must not only propose an answer. It must communicate what was checked, which claim the evidence supports, and what remains unknown.
