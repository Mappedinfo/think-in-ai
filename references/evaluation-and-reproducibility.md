# Evaluation and reproducibility: can this result be trusted?

Answers questions such as “Can this score be trusted?”, “Is a little better than the baseline progress?”, “How many seeds do I need to run?”, “Is the leaderboard's number one really the best?”, “How do I read a paper's experiments section?”, and “The code is open source, so why can't I reproduce it?” Read it when the user is designing evaluations, writing experiment reports, reviewing, reading papers, or comparing models. For why models fail out of distribution see `learning-and-generalization.md`; for pitfalls specific to large models see `llms.md`.

## Core claims

1. **Benchmarks make progress comparable, and they also turn scores into targets—and targets always get gamed.** The common statement of Goodhart's law is “when a measure becomes a target, it ceases to be a good measure”; this widely repeated paraphrase comes from Strathern (1997)'s commentary on UK university audits (Goodhart's original formulation is in the 1975 conference proceedings); the machine-learning version is reward hacking—optimizing a proxy objective invites gaming (Amodei et al., 2016). Empirical evidence: models rely on shortcuts that work in distribution (Geirhos et al., 2020); aggregate scores on static public leaderboards such as GLUE saturate quickly and get gamed via statistical shortcuts (Wang et al., 2018). When designing a metric, first ask how it will be gamed once people optimize it hard.

2. **The first suspect for inflated scores is the data pipeline: leakage makes the “test set” no longer a test.** Kapoor & Narayanan (2023) reviewed 294 machine-learning papers across 17 disciplines and found that leakage—features containing target information, preprocessing before splitting, duplicate samples, non-independent grouped splits—is a core cause of the reproducibility crisis, and proposed the “model info sheet” for standardized disclosure. The large-model era adds one more: test sets mixed into training corpora, so high scores on public benchmarks may come from memorization (Sainz et al., 2023). Check the pipeline first, then explain the model.

3. **“A little better than the baseline” says nothing without an equal tuning budget.** Musgrave et al. (2020) fairly compare new metric-learning losses against well-tuned old baselines, and most new methods do not win; the “are GANs created equal” study reaches the same conclusion—after fair tuning no variant wins consistently, and tuning budget affects results more than algorithm choice (Lucic et al., 2017). Dodge et al. (2019) argue for reporting expected validation performance as a function of search budget, to separate methodological progress from compute investment; Lipton & Steinhardt (2019) list “the true source of a gain not identified” as one of four common flaws in machine-learning papers.

4. **Variance is systematically underestimated: changing a few random seeds is nowhere near enough.** Bouthillier et al. (2021) find that all sources of randomness—data order, initialization, numerical precision—affect rankings, and that fixing most sources while varying only a few seeds severely underestimates true variance. Agarwal et al. (2021) point out that high-variance domains such as reinforcement learning commonly suffer from low statistical power with few seeds, and recommend interquartile mean, stratified bootstrap confidence intervals, and performance profile plots. Boundary: statistical tools cannot replace a sufficient number of independent runs.

5. **Models equivalent on the holdout can behave very differently under stress tests.** D'Amour et al. (2022) find that the same architecture and pipeline, differing only in initialization or batch order, yield models that perform equivalently on the i.i.d. holdout but behave very differently under realistic stress tests and shift scenarios such as clinical settings. Implication: an i.i.d. holdout cannot validate trustworthiness; evaluation must include stress tests tailored to the deployment scenario.

6. **When accuracy drops on a new test set, the main cause is usually distribution shift, not leaderboard overfitting.** Recht et al. (2019) independently re-collected the ImageNet test set under the original protocol; accuracy of all mainstream classifiers dropped by 11%–14%, but the relative ranking stayed roughly unchanged. Two practical conclusions: absolute scores are not comparable across test sets; rankings are fairly stable under “isomorphic re-collection.” Boundary: this does not extend to temporal evolution, cross-institution, or adversarial shifts.

7. **Three new tools for evaluating large models each carry their own bias.** Training corpora contaminate benchmarks, so high scores may come from memorization (Sainz et al., 2023); LLM judges have position, verbosity, and self-preference biases and limited ability to judge math and reasoning (Zheng et al., 2023); discontinuous metrics such as exact match create the illusion of “emergence” (Schaeffer et al., 2023). Prompt format, choice of examples, and their order also change performance (Brown et al., 2020).

8. **Reproducibility is a process, not a statement: a checklist is only a starting point.** Pineau et al. (2021) summarize the NeurIPS 2019 reproducibility challenge and propose the widely adopted checklist: description of model algorithms, theoretical assumptions, dataset splits, hyperparameter ranges, number of runs, and compute-resource disclosure. Boundary: submitting a checklist does not automatically guarantee reproducibility—code sharing, locking environment dependencies, and independent replication remain necessary complements.

## How to use this when giving advice

**Designing a benchmark / choosing metrics**
- Write down the cheapest way to game the metric once it is optimized, then decide whether to add constraints (Amodei et al., 2016).
- Make metrics as continuous as possible; when a capability “suddenly appears,” switch to a continuous metric and look again (Schaeffer et al., 2023). Report errors sliced by subgroup, not just overall (Buolamwini & Gebru, 2018).
- Audit label definitions: proxy labels write structural inequality into metrics (Obermeyer et al., 2019).
- Include human baselines and plan in advance for what replaces a saturated leaderboard (Wang et al., 2018); evaluate large models with private or dynamic test sets (Sainz et al., 2023).
- Add out-of-distribution and stress tests; use the holdout only to rule out clearly bad candidates (D'Amour et al., 2022; Geirhos et al., 2020).

**Reporting your own results**
- Split first, preprocess second; disclose leakage risk with a model info sheet (Kapoor & Narayanan, 2023).
- Randomize every source of randomness you can, and report intervals, not just means (Bouthillier et al., 2021); in high-variance domains use interquartile mean, stratified bootstrap, and performance profiles (Agarwal et al., 2021).
- Give all methods the same tuning budget and report budget–performance curves (Dodge et al., 2019; Musgrave et al., 2020); random search explores more value combinations with the same budget (Bergstra & Bengio, 2012).
- Check item by item against the reproducibility checklist (Pineau et al., 2021); then add code, environment locking, and independent replication.
- Report compute, energy, and cost for training and tuning (Strubell et al., 2019).

**How to read the experiments section of a paper**
- Were the baselines tuned enough, and are search budgets equal (Musgrave et al., 2020; Dodge et al., 2019)?
- How many seeds, which sources of randomness, and are there intervals (Agarwal et al., 2021; Bouthillier et al., 2021)?
- Is there leakage (Kapoor & Narayanan, 2023) or contamination (Sainz et al., 2023)?
- Is only the best run reported (Dodge et al., 2019)? Has the source of the gain been identified, and are conjecture and explanation kept apart (Lipton & Steinhardt, 2019)?
- Are there out-of-distribution and stress tests (D'Amour et al., 2022)? For “beats humans,” check whether the benchmark is saturated (Wang et al., 2018).
- If an LLM is the judge, check whether judge bias was measured (Zheng et al., 2023); for “emergence,” check whether the metric is continuous (Schaeffer et al., 2023).
- Check against the checklist (Pineau et al., 2021); when conditions allow, reproduce the baseline before evaluating the method.

**Evaluating LLMs**
- Check contamination (Sainz et al., 2023); test judge bias (Zheng et al., 2023); use multiple prompt formats (Brown et al., 2020); use continuous metrics (Schaeffer et al., 2023). For details see `llms.md`.

## Common misconceptions

| Common claim | What the discipline says | Basis |
|---|---|---|
| A few tenths of a point above baseline is progress | Ask first whether tuning budgets are equal and how large the variance is | (Musgrave et al., 2020; Dodge et al., 2019; Agarwal et al., 2021) |
| We ran three seeds and the result is stable | Every source of randomness affects rankings; high-variance domains need intervals and enough runs | (Bouthillier et al., 2021; Agarwal et al., 2021) |
| The model never saw the test set, so the score is fair | Preprocessing before splitting, duplicate samples, and group leakage all leak information | (Kapoor & Narayanan, 2023) |
| Leaderboard number one is the best model | Models equivalent on the holdout diverge under stress tests; static leaderboards saturate | (D'Amour et al., 2022; Wang et al., 2018) |
| Dropping on a new test set means the leaderboard was overfit | After ImageNet re-collection the ranking is stable; the main cause is distribution shift | (Recht et al., 2019) |
| Using an LLM as a scorer is easy and objective | Position, verbosity, and self-preference biases; limited ability to judge reasoning | (Zheng et al., 2023) |
| A high score on a public benchmark equals real capability | Training-corpus contamination may make the high score come from memorization | (Sainz et al., 2023) |
| A sudden jump in score means the model emerged a new capability | It may be an artifact of a discontinuous metric | (Wei et al., 2022b; Schaeffer et al., 2023) |
| The code is open source, so it is reproducible | A checklist is only a starting point; environment locking and independent replication are the verification | (Pineau et al., 2021) |
| The metric went up, so the problem is solved | Proxy objectives get gamed: reward hacking and shortcut learning | (Amodei et al., 2016; Geirhos et al., 2020) |

## Disputes and frontier

- **Do we still need leaderboards**: one camp holds that public static benchmarks are a precondition for comparable progress (Wang et al., 2018); the other points out that they are inevitably gamed, saturated, and contaminated, and argues for dynamic or private test sets and auditable contamination metrics (Sainz et al., 2023). The mainstream practice is to want both: public leaderboards for iteration, private sets for acceptance [Experience].
- **How many runs can statistical tools replace**: the interquartile mean and stratified bootstrap recommended by Agarwal et al. (2021) reduce distortion of conclusions by outlier runs, but with very few samples the confidence intervals themselves may under-cover.
- **How to standardize stress tests**: D'Amour et al. (2022) argue for stress tests tailored to the deployment scenario; how to choose test sets and compare conclusions across studies still lacks a unified standard [Experience].
- **How general are reality-check conclusions**: the empirical work of Musgrave et al. (2020) covers only deep metric learning, and the GAN comparison study (the off-table entry in core claim 3) is another subfield; “well-tuned old baselines are not beaten” has recurred in several directions, but each paper proves only its own domain.

## Citation boundaries

- Agarwal et al. (2021): aimed at the high-variance deep reinforcement learning setting; statistical tools do not replace enough runs. Key points are from general knowledge; full text not checked.
- Bouthillier et al. (2021): the ideal is to randomize all sources of variation; on very large models that is impractical, in which case at least acknowledge that conclusions are limited to a single data split and do not exaggerate tiny score differences.
- D'Amour et al. (2022): registered to the JMLR version, year written as 2022, not the arXiv 2020.
- Dodge et al. (2019): plotting a full budget curve requires logging every tuning experiment; when constrained, at least state the search space, budget, and variance.
- Kapoor & Narayanan (2023): write both authors in full; registered to the Patterns version, year written as 2023, not the arXiv 2022; the 294 papers reviewed are a sample drawn by interest in leakage, so they cannot be used to infer the leakage rate of the whole field, but the leakage taxonomy has general diagnostic value.
- Lipton & Steinhardt (2019): both authors; a methodological reflection on research culture, not a denial of methodological innovation itself.
- Musgrave et al. (2020): the empirical work covers only deep metric learning; the warning that “it does not count as a win without comparison to an equally tuned strong baseline” applies to almost every direction.
- Pineau et al. (2021): a report on the NeurIPS 2019 program; submitting the checklist is not the same as reproducibility.
- Recht et al. (2019): holds only for isomorphic re-collection in image classification; year written as 2019 per arXiv registration.
- Sainz et al. (2023): precisely quantifying contamination is limited by corpus opacity and the blurry boundary between memorization and generalization; “a high score on a public benchmark cannot rule out memorization” is evaluation common sense.
- Wang et al. (2018): GLUE is written as 2018 per arXiv registration, not ICLR's 2019.
- Zheng et al. (2023): conclusions on MT-Bench and Chatbot Arena; agreement depends on task and prompt, and factual verification and complex proofs cannot be treated as ground truth.
- For details on Geirhos et al. (2020), Amodei et al. (2016), Brown et al. (2020), Wei et al. (2022b), and Schaeffer et al. (2023), see their respective topic files.
