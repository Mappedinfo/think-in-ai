# Learning and generalization: why models fail or succeed outside the training set

Answers questions such as “It does great on the training set, but a new batch of data breaks it”, “Should I add data or add model capacity?”, “Can I trust this score?”, and “How do I tune and select models?” Read it when the user is doing a supervised learning project, diagnosing overfitting or distribution shift, designing evaluation, or doing error analysis. For choosing architecture and scale see `deep-learning-and-scaling.md`; for statistical power and the reproducibility checklist see `evaluation-and-reproducibility.md`.

## Core claims

1. **Generalization refers to performance on new samples from a particular distribution; talking about generalization apart from “which distribution the new samples come from” is meaningless.** The PAC framework of Valiant (1984) defines “learnable” as learning an approximately correct concept from random samples with polynomial sample and computational complexity—i.i.d. is a premise, not a conclusion. Wolpert (1996) proved the No Free Lunch theorem: averaged uniformly over all possible problems, any two learning algorithms have the same expected performance outside the training set. The combined implication: **a model can generalize only over structure it has seen; “it breaks on a different dataset” is the norm, not a bug.** The first step in answering any generalization question is to write down how the deployment distribution differs from the training distribution.

2. **Without inductive bias there is no generalization; bias always comes from somewhere, and the only difference is whether you put it in the data, the architecture, or the task structure.** Geman et al. (1992), from the perspective of nonparametric regression, show that higher capacity means lower bias and higher variance; as dimensionality rises, a generic network without sufficient prior bias or massive samples necessarily falls into the curse of dimensionality. Convolution's locality, axis-aligned splits in tree models, and representations from pretraining are all biases. So “do you want a prior?” is a pseudo-question; the real question is “is this task's prior the right one?” Boundary: the classic U-shaped curve comes from the underparameterized regime, and does not cover overparameterized deep networks (see item 3).

3. **Bias–variance is the classic picture; double descent supplements it, not cancels it.** The classic picture is a U-shaped curve: as capacity increases, test error first falls then rises (Geman et al., 1992). Belkin et al. (2019) found that after capacity crosses the interpolation threshold (training error approaching zero), test error rises and then falls again. Zhang et al. (2021) give a starker fact: standard convolutional networks can perfectly fit random labels yet still maintain low test error on real labels—classical capacity measures cannot explain deep learning's generalization. Boundary: this is not an unconditional “bigger is better” conclusion; overparameterized networks still fail under heavy label noise, distribution shift, or lack of implicit bias.

4. **High in-distribution scores mask shortcuts: the model learns the cheapest solution on the training distribution, not the mechanism you wanted.** Geirhos et al. (2020) point out that whenever simple cues suffice to fit the training objective, networks systematically avoid learning robust representations—these shortcuts work on both the training set and the in-distribution test set, but fail under slight distribution shift. The key is that in-distribution test accuracy cannot distinguish shortcuts from real mechanisms; out-of-distribution stress tests and counterfactual checks are required.

5. **Degradation under distribution shift is the norm; every dataset carries its own bias.** Torralba & Efros (2011) evaluated across 12 vision datasets: each benchmark carries selection, capture, and category bias, and classifiers trained on one dataset lose substantial performance when transferred to a similar dataset. Recht et al. (2019) independently resampled the ImageNet test set under the original protocol: all mainstream classifiers dropped 11%–14% in accuracy, but relative rankings were largely unchanged—the drop comes mainly from distribution shift due to independent sampling, not leaderboard overfitting. Boundary: this is a conclusion about isomorphic resampling of image classification and cannot be extended to temporal evolution, cross-institution, or adversarial shifts.

6. **Underspecification: models that are equivalent on an in-distribution holdout can behave very differently under stress.** D'Amour et al. (2022) found that the same architecture and training procedure, differing only in random initialization or batch order, yield models with equivalent holdout performance but very different behavior under real stress tests and shift scenarios such as clinical settings. The implication is practical: **do not select models by holdout score alone; add stress tests for the deployment setting.**

7. **Data, more often than algorithms, is the bottleneck—but “data” means coverage, quality, and label definitions, not just quantity.** The common sense of Domingos (2012) still holds: generalization is the goal, features set the ceiling, and more data often beats fancier algorithms. Hoffmann et al. (2022) found that existing large models were generally undertrained; for a given compute budget, data volume should scale together with parameter count. But quantity cannot make up for wrong label definitions: the medical risk algorithm audited by Obermeyer et al. (2019) used historical medical spending as a proxy for health need, and inequality in spending access put systematic bias into the label itself. The provenance of data must be documented (Gebru et al., 2021).

8. **The first suspect for inflated scores is the data pipeline: leakage and contamination make a “test set” no longer a test.** Kapoor & Narayanan (2023) reviewed 294 machine learning papers across 17 fields and found that leakage—features containing target information, preprocessing before splitting, duplicate samples, improper grouping—is a core cause of the reproducibility crisis. The LLM era adds another: test sets mixed into the training corpus, so high scores on public benchmarks may come from memorization (Sainz et al., 2023). Check the pipeline first, then explain the model.

9. **When comparing methods, advantages often come from tuning budget rather than the method itself.** Dodge et al. (2019) argue for reporting expected validation performance as a function of search budget, to separate methodological progress from compute investment; Musgrave et al. (2020) compared metric-learning “new losses” fairly against well-tuned old baselines and found most new methods do not win; Bouthillier et al. (2021) found that all random sources—data order, initialization—affect rankings, and changing only a few seeds severely underestimates variance.

## How to use this when giving advice

**First version for a new task: baseline, learning curve, one untouched test set**
- Write a one-sentence purpose statement: on what distribution the model will predict, and how the deployment distribution differs from the training distribution [Experience]; it determines how to split and evaluate (D'Amour et al., 2022).
- Take the simplest baseline: for tabular data, a regularized linear model or random forest (Hastie et al., 2009; Breiman, 2001a); for class imbalance, check the majority-class baseline first [Experience]. Random forests are a long-standing strong baseline for structured tabular data, but barely extrapolate.
- Plot a learning curve (validation error versus number of training samples): if still falling, add data; if flat, change features or model [Experience] (Domingos, 2012).
- Split first, then preprocess; standardization, feature selection, and tuning happen only inside training folds (Kapoor & Narayanan, 2023).
- Touch the test set once; use a validation set or cross-validation for model selection (Hastie et al., 2009).

**Diagnosing overfitting / underfitting**
- High training error is underfitting (add capacity, features, training time); low training, high validation is overfitting (add data, regularization, early stopping, simplify)—for the classic prescription see Hastie et al. (2009) and Goodfellow et al. (2016).
- Do not use double descent as an excuse for “blindly scaling up”: the drop after the interpolation threshold depends on architecture, implicit regularization, and noise level (Belkin et al., 2019).
- Good in-distribution scores do not mean the mechanism has been learned: add a set of out-of-distribution or counterfactual stress tests (Geirhos et al., 2020; D'Amour et al., 2022).
- Do error analysis: report error by subgroup and by data slice, not only overall (Buolamwini & Gebru, 2018).

**Suspecting inflated scores**
- Check leakage: do features contain target information, was preprocessing done before splitting, are there duplicates or group leakage (Kapoor & Narayanan, 2023).
- Check contamination: when evaluating LLMs, could the benchmark have entered the pretraining corpus (Sainz et al., 2023).
- Re-test on a fresh batch of samples and see how much drops and whether the ranking changes (Recht et al., 2019); change data order and initialization, not just seeds (Bouthillier et al., 2021).
- Ask whether baselines were tuned enough and whether search budgets are equal (Musgrave et al., 2020; Dodge et al., 2019).

**Hyperparameter search**
- Give all methods equal search budget; report search space size, number of trials, and variance across runs (Dodge et al., 2019).
- Random search first, then refine in good regions; grid search wastes budget on irrelevant dimensions in high dimensions, while random search explores more distinct value combinations with the same budget (Bergstra & Bengio, 2012).
- [Experience] Tune learning rate first, then regularization strength; record each change, so that at the end you can plot a budget–performance curve.

**Degrading after deployment: distribution shift**
- Treat it as the norm: first measure the gap between training and deployment distributions, then see on which slices the model degrades (Torralba & Efros, 2011; Recht et al., 2019).
- Select models with stress tests; use the holdout only to rule out obvious failures (D'Amour et al., 2022).
- [Experience] Monitor the input distribution and error by slice. When the deployment environment is intervened upon, a pure prediction model may fail; predictive accuracy is not causal robustness (Breiman, 2001b).

**Data work and ablations**
- Audit label definitions: proxy labels carry systematic bias; debiasing must go back to the label itself (Obermeyer et al., 2019).
- Write a datasheet for the dataset: motivation, composition, collection and labeling process, known biases, inappropriate uses (Gebru et al., 2021).
- Ablate one change at a time, with equal tuning budget for each configuration [Experience]; gains in a paper must trace to their source, not remain conjecture (Lipton & Steinhardt, 2019).

## Common misconceptions

| Common claim | What the discipline says | Basis |
|---|---|---|
| In-distribution test score is high, so the model is fine | In-distribution scores cannot separate shortcuts from real mechanisms; also look at stress tests | (Geirhos et al., 2020; D'Amour et al., 2022) |
| Bigger models overfit more easily | Beyond the classic U-curve there is double descent; but overparameterization is not an unconditional talisman | (Belkin et al., 2019; Geman et al., 1992) |
| Fitting random labels shows deep networks are “irrational” | It shows classical capacity measures cannot explain their generalization, not that they cannot fail | (Zhang et al., 2021) |
| There is always a best algorithm; just pick it | No free lunch: without a problem prior there is no universally optimal algorithm | (Wolpert, 1996) |
| Dropping points on a different dataset means the model learned poorly | Every dataset carries bias; cross-dataset degradation is the norm | (Torralba & Efros, 2011; Recht et al., 2019) |
| Losing points on a new test set means the leaderboard is overfit | ImageNet resampling leaves rankings largely unchanged; the main cause is distribution shift | (Recht et al., 2019) |
| Enough data is enough; how labels are defined is a business matter | Proxy labels write inequality into the model; quantity cannot make up for definition errors | (Obermeyer et al., 2019; Domingos, 2012) |
| Standardizing all data before splitting makes no difference | That is leakage; performance generally drops once fixed | (Kapoor & Narayanan, 2023) |
| Our method is a bit higher than the baseline, so it is better | First check whether tuning budgets are equal and how large the variance is | (Dodge et al., 2019; Musgrave et al., 2020; Bouthillier et al., 2021) |
| Ran a few random seeds and the result is stable | All random sources—initialization, data order—affect rankings | (Bouthillier et al., 2021) |
| Random forests are outdated; time to switch to deep learning | On tabular data they remain a long-standing strong baseline; but barely extrapolate | (Breiman, 2001a) |
| Accurate predictions mean the model captured the mechanism | The algorithmic modeling culture centers on prediction; predictive power is not causal or out-of-distribution robustness | (Breiman, 2001b) |

## Disputes and frontier

- **Why overparameterization generalizes** (frontier, preliminary): Zhang et al. (2021) show explicit regularization and classical capacity bounds are not a complete explanation; Belkin et al. (2019) link the drop after the interpolation threshold to implicit regularization (e.g., SGD dynamics). The mechanism is unsettled; do not cite any single paper as saying “it is solved.”
- **How classical bias–variance relates to double descent**: Belkin et al. (2019) fit both into one curve; but the classic U-shaped conclusion comes from underparameterized nonparametric estimation (Geman et al., 1992), which never covered beyond the interpolation point. The citation trap is using double descent to refute bias–variance, or the classic U-curve to refute overparameterization.
- **Prediction or mechanism** (two cultures): Breiman (2001b) distinguishes the data modeling culture from the algorithmic modeling culture and argues that on complex high-dimensional problems algorithmic models are more predictive; the boundary is that when the deployment environment involves interventions or shift, pure predictive black boxes can still fail. Whether you want prediction or explanation depends on the consequences of the decision.
- **Data or parameters**: Hoffmann et al. (2022) revised the allocation conclusion of Kaplan et al. (2020)—existing large models were undertrained and should add data; but that is optimal for training compute, not inference cost. Details in `deep-learning-and-scaling.md`.
- **How to standardize stress tests**: D'Amour et al. (2022) argue for stress tests tailored to the deployment setting; how to choose test sets and compare conclusions still has no unified standard [Experience].

## Citation boundaries

- Wolpert (1996): averages uniformly over all possible problems; does not mean all algorithms perform the same on real tasks.
- Valiant (1984): assumes i.i.d.; worst-case bounds are too loose to explain overparameterized networks.
- Geman et al. (1992): the U-curve is based on the underparameterized regime and cannot directly explain double descent.
- Belkin et al. (2019): the drop after the interpolation threshold depends on architecture, implicit regularization, and noise; cannot be extended to “bigger generalizes better.”
- Zhang et al. (2021): registered by the Communications of the ACM version, year written 2021; does not mean deep networks “never overfit.”
- Geirhos et al. (2020): in-distribution accuracy cannot distinguish shortcuts; identifying shortcuts requires out-of-distribution and counterfactual checks.
- Recht et al. (2019): holds only for isomorphic resampling of image classification; does not guarantee ranking stability under temporal evolution, cross-institution, or adversarial shift.
- Torralba & Efros (2011): experiments used hand-crafted features and early classifiers; the regularity remains widespread in modern models.
- Domingos (2012): aimed at traditional supervised learning; rules of thumb such as “too many models must overfit” should be used dialectically alongside modern generalization research.
- Breiman (2001a): weak extrapolation; usually inferior to deep networks on raw signals such as images, text, and speech. Breiman (2001b): with suffix, this is the “two cultures” paper; do not mix it up with random forests; predictive accuracy is not causal identification.
- Hastie et al. (2009): written before the rise of deep learning; focus is classical statistical learning.
- D'Amour et al. (2022): registered by the JMLR version, year written 2022, not arXiv 2020; key points from common knowledge, full text not verified.
- Dodge et al. (2019): plotting a full budget curve requires recording all tuning experiments; when constrained, at least state search space, budget, and variance.
- Kapoor & Narayanan (2023): the 294 reviewed papers are a sample drawn by the leakage problem, so one cannot infer the leakage rate of all papers from it.
- Obermeyer et al. (2019): an audit of a single commercial medical algorithm; the conclusion is about label choice, not all models.
- Gebru et al. (2021): registered by the Communications of the ACM version, year written 2021; documentation does not automatically remove bias.
- Hoffmann et al. (2022): optimality is for training compute, not inference cost.
