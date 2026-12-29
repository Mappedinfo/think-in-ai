# Fairness, interpretability, and safety: how to judge whether an AI system is fair, interpretable, and safe

Answers questions such as “Is this model fair, and which fairness metric should I use?”, “Does removing sensitive attributes make it fair?”, “Can I trust this post-hoc explanation?”, “Do AI ethics guidelines do any good?”, “What are the social risks of large models?”, “How much carbon does training this model emit?”, and “How do I run an AI risk review?” Read it when the user is doing a fairness audit, choosing an interpretability approach, or conducting a safety and compliance review. For reward hacking and corrigibility as RL mechanisms see `rl-and-decision-making.md`; for trust and control in human–AI collaboration see `human-ai-interaction.md`.

## Core claims

1. **Fairness has no single correct definition; when base rates differ, several of the most intuitive fairness criteria cannot be satisfied simultaneously in mathematics.** Chouldechova (2017), using recidivism risk assessment, proves that when group base rates differ, a well-calibrated risk score cannot simultaneously satisfy equal false positive rates and equal false negative rates. Kleinberg et al. (2016) independently prove that the three criteria—calibration within groups, balance for the negative class, and balance for the positive class—cannot hold together except under perfect prediction or identical base rates. Hardt et al. (2016) operationalize fairness as row-wise constraints on the confusion matrix (equal opportunity, and relaxed equal opportunity, i.e., equalized odds), and give post-processing methods that satisfy them. Implication: choosing a fairness metric is a normative value choice; first ask “which kind of error is less acceptable, and for whom?”, then discuss algorithms.

2. **The roots of bias are in the data, labels, and objective; removing sensitive attributes is not enough.** Barocas & Selbst (2016) show that even without using protected attributes, data mining can still produce disparate impact on marginalized groups, through mechanisms including historical bias in training data, technical bias, emergent bias, and discrimination introduced by the choice of target variable and features. Mehrabi et al. (2022) systematically review sources of bias, definitions of group and individual fairness, and the applicability conditions and limits of pre-processing, in-training, and post-processing debiasing methods. Obermeyer et al. (2019) audited a medical risk algorithm affecting millions of patients: it used “historical medical spending” as a proxy for “actual health need,” and inequality in access to care made spending a systematically biased label—Black patients had to be sicker to receive the same risk score. Label-choice bias is more lethal than “dropping sensitive features.”

3. **Fairness audits must report error by subgroup; overall accuracy masks differences.** Buolamwini & Gebru (2018) audited commercial face analysis systems on a face benchmark annotated with skin tone and gender, finding significantly higher misclassification rates for darker-skinned women (the worst group over 30%, lighter-skinned men near zero), and proposed reporting accuracy by subgroup. Boundary: the conclusions concern commercial systems of 2017–2018 and this kind of vision task, not all models; skin-tone annotation relies on scale judgments.

4. **Interpretability has two routes: post-hoc explanation of a black box, or directly building an interpretable model; for high-stakes decisions prefer the latter.** Rudin (2019) criticizes using post-hoc explanations to “explain” black boxes in high-stakes decisions such as medicine, criminal justice, and credit: post-hoc explanations are often only unfaithful approximations of the original model, masking errors and bias, and at equal accuracy native interpretable models should be preferred. Boundary: accuracy and interpretability being simultaneously achievable is not universal on perceptual tasks such as images, speech, and free text; it holds most often on structured tabular data, and cannot be absolutized into “ban deep learning in all settings.”

5. **Post-hoc explanation tools each have a hard flaw: LIME is unstable, SHAP is an internal attribution of the model, and both can be gamed.** LIME from Ribeiro et al. (2016) samples perturbations in a single-sample neighborhood and fits a locally linear surrogate, highly sensitive to the perturbation kernel width, random sampling, and discretization; explanations are unstable in high-dimensional nonlinear regions. SHAP from Lundberg & Lee (2017) uses cooperative-game Shapley values to unify feature attribution under three axioms—local accuracy, missingness, and consistency—with exact computation exponential, so industry relies on approximations; it reflects statistical attribution inside the model, not causal effects in the real world, and is affected by feature correlation and adversarial manipulation. Slack et al. (2020) further prove that post-hoc explanations relying on input perturbation can be systematically deceived—a black-box model with severe discriminatory bias can fabricate seemingly benign feature explanations. An explanation is not a certificate of innocence.

6. **AI ethics guidelines agree strongly at the level of high-level principles and diverge deeply on meaning, why they matter, who is responsible, and how to enforce them.** Jobin et al. (2019) analyzed 84 AI ethics guidelines worldwide and found that beneath surface consensus on five principles—transparency, fairness, non-maleficence, responsibility, and privacy—lie disagreements over definitions and implementation. Implication: publishing ethics guidelines does not mean the system is safe and compliant; ask for auditable allocation of responsibility and concrete metrics. Which principle takes priority is a value judgment; the literature can only offer trade-offs.

7. **Safety is not “don't make mistakes” but goal misalignment and corrigibility: handing an explicit objective to an optimizer is itself dangerous.** Amodei et al. (2016) break AI safety into five concrete machine learning problems: avoiding negative side effects, preventing reward hacking, scalable oversight, safe exploration, and robustness to distribution shift. The off-switch game of Hadfield-Menell et al. (2017) shows that a rational agent certain its goal is correct will resist being shut down; only an agent uncertain about its goal will allow humans to switch it off. Russell (2019) therefore argues for maintaining fundamental uncertainty about human preferences and for corrigibility. Implication: design must retain a channel for human oversight and let the system hand decisions back when uncertain.

8. **Documentation and governance frameworks are a necessary starting point, not a compliance certificate.** The “datasheets for datasets” of Gebru et al. (2021) require recording collection motivation, composition, labeling process, preprocessing, distribution license, maintenance plan, and potential biases and inappropriate uses. The NIST AI Risk Management Framework of Tabassi (2023) breaks trustworthy AI into six characteristics—valid and reliable, safe, accountable and transparent, explainable and interpretable, privacy-enhanced, and fair—and lays out a full lifecycle process of govern, map, measure, and manage. Boundary: documentation does not automatically remove bias and does not replace local audits by downstream deployers; the RMF is a voluntary, cross-industry general framework that gives no metric thresholds and is not legal compliance certification; writing datasheets for trillion-scale web corpora is extremely costly.

9. **Compute has environmental externalities and resource inequality; reporting them is part of research norms.** Strubell et al. (2019) gave the first quantitative estimate of the compute energy, financial cost, and carbon emissions of large-scale NLP models (including neural architecture search with hyperparameter search and Transformer training), exposing AI research's environmental externalities and how compute thresholds exacerbate inequality between academia and industry. Boundary: concrete numbers depend heavily on grid structure, hardware generation, and whether all R&D-period experiments are counted; hardware efficiency and clean-energy shares have since changed, so the 2019 estimates cannot be treated as a fixed per-model energy cost today.

## How to use this when giving advice

**Running a fairness audit**
- First write down: what the model decides, whom it affects, and for which side errors are costlier [Experience].
- Audit labels: proxy labels write structural inequality in; go back to the real target and redefine the label (Obermeyer et al., 2019).
- Check proxy variables and disparate impact: discrimination is possible without sensitive attributes (Barocas & Selbst, 2016).
- Choose fairness metrics and state the reason: common choices are equal opportunity, equalized odds, and calibration; when base rates differ they cannot all hold (Hardt et al., 2016; Chouldechova, 2017; Kleinberg et al., 2016). This is a value decision, not something tuning can “optimize” away.
- Report error and confusion matrices by subgroup (Buolamwini & Gebru, 2018); check debiasing across all three types—pre-processing, in-training, post-processing—and remember that debiasing usually comes with accuracy trade-offs (Mehrabi et al., 2022).
- Do not expect a one-time fix: static debiasing methods have limited applicability in open generation, multimodality, and dynamic feedback loops (Mehrabi et al., 2022); production environments need continuous monitoring [Experience].

**Choosing an interpretability approach**
- For high-stakes decisions, first ask “can we just use an interpretable model”: at equal accuracy prefer native interpretability (Rudin, 2019).
- When a black box is unavoidable, use LIME (Ribeiro et al., 2016) or SHAP (Lundberg & Lee, 2017) for local attribution and debugging, but state that they are local approximations, non-causal, and parameter-sensitive.
- Do not treat explanation plots as compliance evidence or a safety endorsement: post-hoc explanations can be systematically deceived (Slack et al., 2020); audit the behavior itself—subgroup tests, counterfactual tests, stress tests.

**Safety review**
- Go through five concrete questions: side effects, reward hacking, scalable oversight, safe exploration, distribution shift (Amodei et al., 2016).
- Write down “who can interrupt, how to roll back, how the system hands decisions back when uncertain” (Hadfield-Menell et al., 2017; Russell, 2019).
- Use the four steps of the NIST AI RMF to put governance onto people: Govern assigns responsibility, Map identifies the business and affected parties, Measure assesses risk, Manage responds (Tabassi, 2023).
- For each ethics principle ask “who is responsible, how is it measured, what happens if it fails” (Jobin et al., 2019).

**Disclosure and documentation**
- Write a datasheet for the dataset: motivation, composition, labeling, preprocessing, license, maintenance, bias, and prohibited uses (Gebru et al., 2021).
- Report the compute, energy, and cost of training and tuning (Strubell et al., 2019); when citing the 2019 estimates, state the grid and hardware conditions.

**Social risk checklist for large models**
- Bias and discrimination have not disappeared; static debiasing methods have limited applicability in open generation (Mehrabi et al., 2022); test by subgroup [Experience].
- Hallucination is mechanistic, with no unified reliable automatic detection (Ji et al., 2023); high-stakes outputs need independent verification.
- Alignment to whose preferences: representativeness limits of the annotator pool (Ouyang et al., 2022); this is first a value question.
- Homogenization and single-point failure: foundation models are widely reused, so one defect spreads (Bommasani et al., 2021).
- Judge bias: position, verbosity, and self-preference biases (Zheng et al., 2023); do not treat LLM scores as ground truth.

## Common misconceptions

| Common claim | What the discipline says | Basis |
|---|---|---|
| Finding the “fairest” algorithm is enough | When base rates differ, fairness metrics cannot all hold; which one to choose is a value choice | (Chouldechova, 2017; Kleinberg et al., 2016) |
| Dropping features like race and gender makes it fair | Disparate impact is possible without sensitive attributes; proxy labels are more lethal | (Barocas & Selbst, 2016; Obermeyer et al., 2019) |
| Overall accuracy is high, so there is no discrimination | Aggregate metrics mask subgroup differences; report by slice | (Buolamwini & Gebru, 2018) |
| Post-hoc explanations can prove the model is fine | Post-hoc explanations are unfaithful approximations and can be systematically deceived | (Rudin, 2019; Slack et al., 2020) |
| Having SHAP / LIME means you have interpretability | Local approximations, non-causal, parameter-sensitive | (Lundberg & Lee, 2017; Ribeiro et al., 2016) |
| The company published AI ethics guidelines, so it is compliant | Surface consensus on high-level principles; deep disagreement on meaning and enforcement | (Jobin et al., 2019) |
| If the objective is written correctly, the system will do it | Reward hacking, goal misalignment, loss of corrigibility | (Amodei et al., 2016; Hadfield-Menell et al., 2017) |
| Having documentation and processes means it is safe | Documentation is a starting point; it neither removes bias nor replaces local audits | (Gebru et al., 2021; Tabassi, 2023) |
| AI's carbon emissions are negligible | They are externalities to report; 2019 estimates are not a current fixed per-model value | (Strubell et al., 2019) |
| The risk of large models is just “saying wrong things” | Homogenization and single-point failure, alignment to whom, and judge bias are all risks | (Bommasani et al., 2021; Zheng et al., 2023) |

## Disputes and frontier

- **Fairness metric debate**: equal opportunity, equalized odds, and calibration each have supporters (Hardt et al., 2016; Chouldechova, 2017; Kleinberg et al., 2016). This is a value question with no unique technical solution; practice is to state trade-offs explicitly and involve stakeholders [Experience].
- **Are post-hoc explanations useful at all**: one camp argues for replacing black boxes with interpretable models in high-stakes settings (Rudin, 2019); the other continues developing post-hoc explanations (Ribeiro et al., 2016; Lundberg & Lee, 2017). Evidence: post-hoc explanations can be deceived (Slack et al., 2020), while on perceptual tasks interpretable models and accuracy are hard to have both (Rudin, 2019). Compromise: post-hoc explanations are fine for debugging and communication, not for accountability [Experience].
- **Debiasing–accuracy trade-off**: the effects and costs of pre-processing, in-training, and post-processing methods vary by setting (Mehrabi et al., 2022); there is no universal optimum, and it must be validated on the business data.
- **Applicability of static fairness methods to large models and dynamic systems** (frontier, preliminary): existing reviews and debiasing methods mainly target static tabular classification, with limited applicability in open generation, multimodality, and feedback loops (Mehrabi et al., 2022).
- **How to engineer corrigibility** (frontier): the off-switch game's conclusion rests on a simplified game (Hadfield-Menell et al., 2017); Russell (2019) is a program; oversight-channel design for real systems remains an open problem.

## Citation boundaries

- Chouldechova (2017), Kleinberg et al. (2016): impossibility theorems for static probabilistic risk scores; they do not answer which criterion should take priority institutionally, nor replace the question of whether the model should be used at all.
- Barocas & Selbst (2016): focused on US anti-discrimination law (especially disparate impact doctrine in employment and credit); mind the applicability boundary when transplanting to other jurisdictions.
- Mehrabi et al. (2022): the review's static debiasing methods have limited applicability in open generation, multimodality, and dynamic feedback loops; debiasing often comes with accuracy trade-offs. Registered by the formally published version, year written 2022.
- Obermeyer et al. (2019): the key is not threshold adjustment or adding fairness constraints but the label definition and the real target itself.
- Buolamwini & Gebru (2018): concerns 2017–2018 commercial systems and a face benchmark annotated with skin tone; not a conclusion about all vision models.
- Rudin (2019): accuracy and interpretability being simultaneously achievable holds most often on structured tabular data, not generally on images, speech, or text, and cannot be absolutized.
- Ribeiro et al. (2016): LIME relies on a local linearity assumption, is sensitive to the perturbation kernel, sampling, and discretization, and can be deceived by adversarial constructions.
- Lundberg & Lee (2017): exact SHAP computation is exponential; industry mostly uses approximations (e.g., TreeSHAP); it is an internal model attribution, not a causal effect.
- Slack et al. (2020): experiments mainly verify the manipulability of a malicious deployer evading audits; “post-hoc explanations are not a compliance endorsement” is the general lesson.
- Jobin et al. (2019): analyzes 84 ethics guideline documents; publishing guidelines cannot be equated with actual safety and compliance.
- Gebru et al. (2021): documentation improves transparency but does not remove bias or replace downstream local audits; trillion-scale web corpora are extremely costly.
- Tabassi (2023): NIST AI RMF 1.0 is a voluntary, cross-industry general framework with no metric thresholds or legal certification; combine it with local failure costs and regulations.
- Hardt et al. (2016): needs true labels and sensitive attributes, and targets only a single binary classifier; the fairness definition itself is a normative choice.
- Strubell et al. (2019): carbon numbers vary with grid, hardware generation, and statistical boundary; do not treat 2019 estimates as a current fixed value.
- The RL details of Amodei et al. (2016), Hadfield-Menell et al. (2017), and Russell (2019) are in `rl-and-decision-making.md`.
