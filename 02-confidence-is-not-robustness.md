# Confidence is not robustness

**Engineering note 02 · Chethan Venkatesh**

When a classifier has a high-confidence prediction, it is tempting to regard the threshold as a proxy for reliability. This is only justified to the extent that its probability estimates are reliable in the environment where it is being used. Distribution shift can break that relationship.

## What changed in the experiment

I constructed a synthetic binary-classification environment with two input features. One feature carries a stable label relationship; a second, stronger correlation is deliberately introduced during training. Test environments retain, remove or reverse that second correlation. The data is generated independently for each seed group, using the same test samples for all methods in an environment.

The [public benchmark](https://github.com/chethanvenkatesh01/applied-intelligence-benchmarks) compares a constant class prior, a two-feature logistic regression, and a logistic regression deliberately restricted to the stable feature. Twenty seeds and 60,000 test observations produce 180,000 evaluated probabilities. The model that uses only the stable feature benefits from knowing which feature was stable by construction; this is an intervention, not a method for learning causal structure.

The two-feature model looks compelling on data from the aligned environment: 99.40% mean accuracy and 90.21% mean coverage using a confidence threshold of 0.8. That coverage means the fraction of predictions the system would accept rather than abstain.

The reversed environment tells a different story:

| Model | Accuracy | Coverage | Error among accepted predictions |
| --- | ---: | ---: | ---: |
| Two-feature logistic | 13.93% | 47.59% | 97.43% |
| Stable-feature logistic | 84.20% | 51.87% | 4.25% |

All values are means across the seed groups. Error is conditional on acceptance and cannot be interpreted independently of coverage.

## Why a threshold can be misleading

Confidence here is the output of a learned logistic function. It is mathematically consistent with its parameters yet wildly inconsistent with observed correctness under reversal. It has no independent way to know that the correlation it relied on has changed. A more stringent confidence threshold can reject some cases, but it does not establish that the remaining predictions are more reliable under an unanticipated shift.

Calibration offers an additional view: the Brier score of the two-feature model worsens from approximately 0.0154 to 0.5740 after reversal. This is not captured by the model's own predicted probability alone; the score requires observed labels. A monitoring plan therefore needs access to outcome evidence, assumptions about delay and missing labels, and a definition of how the data environment may change.

## What would make the result stronger?

An evaluation on natural datasets should distinguish covariate, prior and conditional shift; define transformations and test environments ahead of time; compare multiple baseline families; report uncertainty across independent groups; and evaluate selection risk and coverage together.

This experiment is not a claim about real-world LLMs, causal inference, or general intelligence. It is a controlled demonstration: calibration and confidence must be tested under the environments in which decisions will be made, not treated as universal properties.
