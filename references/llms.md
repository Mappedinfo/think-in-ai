# Large language models: what they can do, what they cannot, and how to use them

Answers questions such as “Should we adopt an LLM?”, “Prompt, fine-tune, or add RAG?”, “Does chain-of-thought actually help?”, “Why does it confidently make things up?”, “Is the context window big enough?”, “Can I make it an agent?”, and “Can I trust LLM benchmark scores?” Read it when the user is building an LLM product, choosing a model, designing prompts and retrieval, or deciding whether to fine-tune. For architecture and training budgets see `deep-learning-and-scaling.md`; for statistical methods in evaluation see `evaluation-and-reproducibility.md`; for the RL details of RLHF see `rl-and-decision-making.md`.

## Core claims

1. **LLM capability comes mainly from pretraining; instruction tuning and RLHF mainly change behavior.** “General pretraining + downstream fine-tuning” is broadly effective on understanding tasks (Devlin et al., 2019). Ouyang et al. (2022) found that scaling pretraining alone does not make models naturally aligned with user intent; after supervised fine-tuning plus RLHF, a model two orders of magnitude smaller beat the 175-billion-parameter GPT-3 on human preference ratings. Implication: alignment governs “obedience and good manners,” not “whether it knows”; RLHF is not a way to pour knowledge into a model. Boundary: there is an alignment tax—some public benchmark scores drop; alignment is limited by annotation guidelines and the representativeness of the annotator pool.

2. **In-context learning is real, but highly sensitive to prompt format, example choice, and order.** Brown et al. (2020) showed that a 175-billion-parameter autoregressive model can perform many downstream tasks from a task description and a few examples in the prompt, without updating parameters. Boundary: change the format, examples, or order and performance changes; it still frequently errs on multi-step arithmetic, fact-checking, and real-world reasoning. So prompting is part of experimental design, not copywriting.

3. **Fluency is not reasoning: formal linguistic competence is strong, functional linguistic competence weak, and autonomous planning unreliable.** Training only on textual form cannot learn communicative meaning (Bender & Koller, 2020); the cognitive-science distinction is that formal and functional linguistic competence can dissociate (Mahowald et al., 2024); pure autoregressive models can neither autonomously generate reliable plans under complex constraints nor reliably self-verify (Kambhampati et al., 2024). To answer “does it understand?” or “can it plan for people?”: look at task performance, not fluency; if you need planning, add an external verifier.

4. **Chain-of-thought gains emerge with scale, and written reasoning is not guaranteed to be the model's actual computation.** Wei et al. (2022a) showed that adding intermediate reasoning steps to few-shot prompts markedly improves sufficiently large models on arithmetic, common sense, and symbolic reasoning, with gains appearing mainly as model size grows. Boundary: on small models it is often ineffective or worse; natural-language reasoning text and internal computation need not be causally consistent (the faithfulness problem). So chain-of-thought is a cheap first step, not a guarantee of correctness.

5. **Give both sides on “emergence”: the engineering threshold is real, the evidence for unpredictable qualitative change is insufficient.** Emergent abilities that are near-random in small models and jump after crossing a scale threshold (Wei et al., 2022b) were later shown to be largely an artifact of discontinuous metrics such as exact match; with continuous metrics, gains are usually smooth and predictable (Schaeffer et al., 2023). When switching models and seeing a score jump, change the ruler before interpreting.

6. **Hallucination is mechanistic: the training objective is “like the next sentence,” not “true.”** Ji et al. (2023) distinguish intrinsic hallucination, contradicting the source content, from extrinsic hallucination, unverifiable from the source; causes include data noise, the maximum-likelihood training objective, and decoding randomness. Implication: there is no one-click elimination, and no unified reliable automatic detection; what you can do is design verification steps according to the cost of errors, and disbelieve any claim of “hallucination eliminated.”

7. **A context window's nominal length is not its effective length: information goes at both ends.** Liu et al. (2024), on multi-document QA and key–value retrieval, found a U-shaped curve in models' use of long contexts: information at the beginning and end is used best, while key information in the middle degrades markedly, even for long-context models trained for the purpose. Attention cost also grows quadratically with length (Vaswani et al., 2017). So retrieved passages should be filtered, ranked, and placed at both ends, not piled in.

8. **RAG moves knowledge from parameters to updatable external storage, but the bottleneck is retrieval.** Lewis et al. (2020) combine parametric memory end to end with a nonparametric memory of an external dense index, improving factuality on knowledge-intensive tasks and supporting direct knowledge-base updates and provenance. Boundary: effectiveness is constrained by retrieval recall, document chunking quality, and context integration; when retrieved documents are irrelevant or conflicting, the model may still ignore evidence and keep hallucinating.

9. **The right form of an agent is “generation + external verification,” not “autonomous planning.”** ReAct from Yao et al. (2022) interleaves reasoning traces with tool calls and observations, letting the model dynamically fetch external facts and correct errors; LLM-Modulo from Kambhampati et al. (2024) makes the LLM a candidate generator and an external verifier the gatekeeper. Boundary: multi-turn loops amplify error accumulation, latency, and token cost; without a reliable verifier or with an unstable tool interface, they easily loop forever or take wrong actions.

## How to use this when giving advice

**When to use an LLM, when not to**
- First judge whether the task is within the model's capability: surface difficulty does not predict competence, and the capability frontier is jagged (Dell'Acqua et al., 2023).
- Knowledge-intensive, needs provenance → RAG (Lewis et al., 2020); needs external facts and multi-step interaction → tool calling (Yao et al., 2022); needs strict constraints → external verifier as gatekeeper (Kambhampati et al., 2024).
- [Experience] Do not use for: automated decisions with high error cost and no independent verification; planning that requires exact constraint satisfaction but for which you cannot write a verifier; domain knowledge the model has barely seen and for which you do no retrieval.
- The goal of human–AI collaboration is appropriate reliance, not maximum trust (Lee & See, 2004); details in `human-ai-interaction.md`.

**Prompting and in-context learning**
- Add a few examples to the task description; treat example order and format as experimental variables to test, not write-once settings (Brown et al., 2020).
- Put key information at both ends of the context; filter and rank retrieved passages before putting them in the prompt (Liu et al., 2024).
- Add chain-of-thought for multi-step reasoning, but expect gains only from sufficiently large models, and check answers with external verification (Wei et al., 2022a).

**Reducing hallucination**
- Use RAG to provide evidence for knowledge-intensive tasks and keep sources for provenance (Lewis et al., 2020); RAG reduces hallucination, it does not eliminate it.
- Design verification by error cost: high-stakes outputs must have independent fact verification, not rely on model self-checks (Kambhampati et al., 2024; Ji et al., 2023).
- Do not trust a single detector, and do not claim “hallucination eliminated” (Ji et al., 2023).

**When to fine-tune**
- [Experience] The order is: prompting with few-shot examples → RAG → fine-tuning. To update knowledge use RAG; only consider fine-tuning to stabilize behavior (output format, tone, refusal policy).
- To control behavior: start with supervised fine-tuning (SFT); if after SFT the model still systematically misses tone, safety, or preference targets, and reliable preference data exist, then add a reward model / RLHF (Ouyang et al., 2022). Mind the alignment tax and annotator bias; policies also exploit loopholes in the reward model (Christiano et al., 2017).
- Parameter-efficient fine-tuning is common practice: LoRA freezes the pretrained weights and trains only low-rank weight updates, with much lower memory and storage cost and no added inference latency (Hu et al., 2021).
- Only consider continued pretraining when domain corpora are plentiful and the general model cannot cover them at all [Experience].

**Tool use and agents**
- Use ReAct-style interleaving: think, call a tool, see the observation, think again (Yao et al., 2022); limit the number of steps and make actions rollback-able [Experience].
- Separate “generation” from “verification”: the more reliable the verifier, the more freedom the agent can have (Kambhampati et al., 2024); for open tasks where you cannot write a reliable verifier, do not build an autonomous agent [Experience].
- For side effects and reward hacking see `ethics-fairness-safety.md`.

**Pitfalls in evaluating LLMs**
- Check contamination first: public benchmarks may already be in the pretraining corpus (Sainz et al., 2023); use private or dynamic test sets where possible.
- Before using an LLM as a judge, test its biases: position, verbosity, self-preference (Zheng et al., 2023); its judgment on math and reasoning is limited.
- Do not look only at static leaderboards: a single aggregate average saturates quickly and is gamed by statistical shortcuts (Wang et al., 2018).
- When looking at scaling curves, switch to continuous metrics; “it suddenly can” may be an artifact of a discontinuous measure (Schaeffer et al., 2023).
- For statistical power, variance, and reproducibility see `evaluation-and-reproducibility.md`.

## Common misconceptions

| Common claim | What the discipline says | Basis |
|---|---|---|
| The model speaks fluently, so it understands | Form is not meaning; formal linguistic competence is not functional linguistic competence | (Bender & Koller, 2020; Mahowald et al., 2024) |
| It wrote a chain of thought, so that is the model's reasoning process | Not guaranteed faithful; on small models often ineffective or worse | (Wei et al., 2022a) |
| We did RLHF, so the model is aligned | Alignment tax; limited by the annotator pool; reward models get gamed | (Ouyang et al., 2022; Christiano et al., 2017) |
| The context window is big enough, just stuff the whole knowledge base in | Utilization is U-shaped; nominal length is not effective length | (Liu et al., 2024) |
| With RAG there is no hallucination | Bottleneck is retrieval recall and context integration; still hallucinates when conflicting documents are returned | (Lewis et al., 2020) |
| Add chain-of-thought and small models can reason too | Gains appear mainly with scale | (Wei et al., 2022a) |
| Large models can plan autonomously and check themselves | Pure autoregressive models are unreliable at both; need an external verifier | (Kambhampati et al., 2024) |
| Switch to a bigger model and the score jumps—a qualitative leap in capability | Largely possibly an artifact of discontinuous metrics | (Wei et al., 2022b; Schaeffer et al., 2023) |
| LLM judges can be treated as ground truth | Position, verbosity, self-preference biases; limited judgment on reasoning | (Zheng et al., 2023) |
| High scores on public benchmarks equal real capability | Training-corpus contamination; leaderboard saturation | (Sainz et al., 2023; Wang et al., 2018) |
| Fine-tuning can pour new knowledge into the model | [Experience] Updating knowledge via retrieval is more controllable; fine-tuning excels at changing behavior, not injecting facts | [Experience] |

## Disputes and frontier

- **Do LLMs “understand”**: Bender & Koller (2020) argue text-only training cannot learn communicative meaning; the boundary is that this does not deny the engineering value of text-only models as practical language interfaces. The distinction of Mahowald et al. (2024) is more operational: formal and functional competence can dissociate, and composite systems with tools, multimodal grounding, and search verification may narrow the gap—when citing, specify whether a pure language model or a composite system is evaluated.
- **Faithfulness of chain-of-thought** (frontier, preliminary): written reasoning need not match internal computation (Wei et al., 2022a); be cautious about using chain-of-thought as evidence of interpretability.
- **Is emergence an artifact**: present both camps, Wei et al. (2022b) and Schaeffer et al. (2023) (see core claim 5).
- **Aligned to whom**: RLHF learns the preferences of the annotator pool, limited by annotation guidelines and group representativeness (Ouyang et al., 2022); pairwise preferences also carry noise and intransitivity (Christiano et al., 2017). This is a value question; the literature can only give trade-offs.
- **Evaluation paradigms**: the trade-off between static public benchmarks and dynamic, private test sets with auditable contamination measures (Sainz et al., 2023); LLM-judge agreement with humans depends on task and prompt (Zheng et al., 2023). Methods in `evaluation-and-reproducibility.md`.

## Citation boundaries

- Brown et al. (2020): GPT-3, year written 2020 per arXiv registration; in-context learning is prompt-sensitive; still frequently errs on multi-step arithmetic, fact-checking, and real-world reasoning.
- Devlin et al. (2019): registered by the NAACL version, year written 2019, not arXiv 2018; BERT is a bidirectional encoder, suited to discriminative and extractive understanding, not open-ended generation.
- Ouyang et al. (2022): alignment tax; annotator pool representativeness; “small model beats large model” is on human preference ratings, not capability.
- Christiano et al. (2017): the starting point of RLHF, learning a reward model from pairwise preferences; policies exploit loopholes in the reward model.
- Wei et al. (2022a) is chain-of-thought; Wei et al. (2022b) is emergent abilities, with suffix, do not mix.
- Schaeffer et al. (2023): refutes “unpredictable emergence” caused by measurement, not the engineering threshold.
- Ji et al. (2023): registered by the ACM Computing Surveys version, year written 2023, not arXiv 2022; the review focuses on traditional generation tasks such as summarization, dialogue, translation, and QA, and notes the lack of a unified reliable automatic detection metric.
- Liu et al. (2024): registered by the TACL version, year written 2024, not arXiv 2023; experimental tasks are multi-document QA and key–value retrieval.
- Lewis et al. (2020): year written 2020 per arXiv registration; RAG effectiveness depends on retrieval recall and chunking quality.
- Yao et al. (2022): ReAct year written 2022 per arXiv registration, not ICLR 2023.
- Kambhampati et al. (2024): conclusions concern autonomous mode and pure-prompt self-checking; depend on the correctness and completeness of the external verifier.
- Bender & Koller (2020): a philosophical and cognitive boundary; does not deny engineering value. Mahowald et al. (2024): patterns for current autoregressive text models.
- Zheng et al. (2023): conclusions on MT-Bench and Chatbot Arena; cannot be treated as ground truth for tasks requiring strict fact verification or complex proofs.
- Sainz et al. (2023): precise quantification of contamination is limited by corpus opacity; but “high scores on public benchmarks cannot rule out memorization” is evaluation common knowledge.
- Wang et al. (2018): GLUE year written 2018 per arXiv registration, not ICLR 2019.
- Bommasani et al. (2021): year written 2021 per arXiv registration; statements about emergence have been revised by measurement-artifact research.
- Vaswani et al. (2017): quadratic growth of attention; long context and positional extrapolation need dedicated mechanisms.
- Dell'Acqua et al. (2023): task set from a single consulting firm; the lesson is “surface difficulty does not predict competence,” not specific percentages.
