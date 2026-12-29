# Deep learning and scaling: choosing architectures, generative models, and training budgets

Answers questions such as “Which architecture should I choose?”, “Should I use a Transformer?”, “How deep should the network be, and how large the model?”, “For a generative model, GAN, VAE, or diffusion?”, “Should the budget go to parameters or to data?”, and “Train from scratch or use pretrained weights?” Read it when the user is building models, planning training budgets, choosing generative models, or doing transfer learning. For why models fail out of distribution see `learning-and-generalization.md`; for how to use pretrained large models see `llms.md`.

## Core claims

1. **Deep learning's success requires three things at once: representations learned end to end, an algorithm that can train them, and data and compute enough to feed them.** Backpropagation lets distributed hidden-layer representations be learned end to end (Rumelhart et al., 1986); stacked nonlinear layers abstract raw data layer by layer into representations ever closer to the task target (LeCun et al., 2015). The algorithm existed long before; it became mainstream only once large-scale labeled data (Deng et al., 2009) and GPU compute (Krizhevsky et al., 2012) were in place. Sutton (2019) summarizes this history as the “bitter lesson”: general methods that scale with compute beat hand-crafted knowledge in the long run. Boundary: that is a methodological essay, not a law.

2. **The main line of architectural evolution is the relocation of inductive bias: from hard-coded into network structure to bought with data and compute.** The single-layer perceptron cannot even compute XOR (Minsky & Papert, 1969), and backpropagation added learnable hidden layers (Rumelhart et al., 1986). Convolution writes local connectivity and weight sharing into the structure (Goodfellow et al., 2016), and with big data and GPUs it beat hand-crafted features on ImageNet (Krizhevsky et al., 2012); recurrent networks (RNNs) write sequential order into the structure, and LSTM gates let gradients cross thousands of time steps (Hochreiter & Schmidhuber, 1997); the Transformer discards recurrence and convolution, keeping only multi-head self-attention and feed-forward layers (Vaswani et al., 2017), and trains with high parallelism, at the cost of attention growing quadratically in sequence length and no built-in positional-order bias. The bias did not disappear; it moved from structure to data volume and compute.

3. **Deeper networks getting worse is an optimization problem, not overfitting; residual connections address the former.** He et al. (2016) found a degradation phenomenon in very deep networks—training error rises instead of falling; having each layer fit the residual and letting the identity mapping skip through made networks over a hundred layers deep stably trainable. Each Transformer sublayer is also wrapped in a residual connection (Vaswani et al., 2017). Boundary: residual connections do not guarantee test generalization or robustness to distribution shift; backpropagation alone cannot train very deep architectures either—it had to wait for initialization, activation functions, normalization, and other pieces to mature (Rumelhart et al., 1986).

4. **The four families of generative models differ in how they define and optimize likelihood, and each one's weakness is structural.** Autoregressive models decompose the likelihood explicitly along a sequence (Brown et al., 2020) and are the most reliably scalable of the four; VAEs use reparameterization to turn the variational lower bound into an end-to-end training objective, at the cost of blurry samples and posterior collapse (Kingma & Welling, 2013); GANs turn generation into a minimax game between generator and discriminator without needing a likelihood, at the cost of unstable training and mode collapse (Goodfellow et al., 2014); diffusion models learn stepwise denoising, equivalent to variational inference and score matching, trading for high fidelity and stable training at the cost of slow multi-step sampling (Ho et al., 2020).

5. **Scaling laws are for budget planning, not for predicting capability.** Kaplan et al. (2020) found that cross-entropy test loss changes smoothly as a power law with parameter count, data size, and training compute over a wide range, and that larger models are more sample-efficient—so “how much compute for how much loss” can be extrapolated. Boundary: downstream task metrics do not always improve smoothly with loss. Hoffmann et al. (2022) trained over 400 models and found that existing large models were generally undertrained: given compute, parameter count and training tokens should scale roughly together, at about 20 tokens per parameter. This is consistent with the old common sense that “more data often beats fancier algorithms” (Domingos, 2012).

6. **“Compute-optimal” has a precondition: it minimizes training compute, not inference cost.** The Chinchilla ratio only answers “lowest loss for a fixed training budget” (Hoffmann et al., 2022); products with heavy inference volume instead “overtrain”—train a small model on far more data than the optimal ratio, trading for low latency and low cost. The Kaplan et al. (2020) ratio overestimated the weight of parameters relative to data. So “parameters or data” has no answer detached from the use case.

7. **Whether scale can “buy” new capabilities depends on the yardstick.** “Emergent abilities” that are near-random in small models and jump after crossing a scale threshold (Wei et al., 2022b) were later shown to come largely from discontinuous metrics such as exact match or all-or-nothing multiple-choice accuracy—switch to a continuous metric and the improvement is usually smooth and predictable (Schaeffer et al., 2023). Give both sides: in engineering the “usable only at some scale” threshold is real, while “unpredictable qualitative change” has insufficient evidence. Practical implication: do not extrapolate usability from small models, and do not plan around a single “emergence” point.

8. **The default route for transfer learning is “pretraining + adaptation”; training from scratch needs a justification.** “General pretraining + downstream fine-tuning” is broadly effective on understanding-oriented NLP tasks (Devlin et al., 2019); further on, giving a task description and a few examples in the prompt handles new tasks without updating parameters (Brown et al., 2020). Bommasani et al. (2021) frame this as the “foundation model” paradigm: self-supervised pretraining on broad data, then adaptation to many downstream tasks—homogenization brings efficiency and also concentrates single-point failures. Boundary: BERT-style bidirectional encoders suit discriminative and extractive understanding, not open-ended generation (Devlin et al., 2019).

## How to use this when giving advice

**Choosing an architecture**
- Choose inductive bias by data structure: grid data (images, audio) → convolution (Krizhevsky et al., 2012; Goodfellow et al., 2016); sequences → Transformer by default, whose high parallelism is why it replaced recurrent networks (Vaswani et al., 2017; Hochreiter & Schmidhuber, 1997); consider recurrent networks only for small data or strict streaming constraints [Experience]; structured tabular data → tree models first (Breiman, 2001a).
- With little data, strongly biased architectures are more stable; with lots of data, weakly biased architectures catch up through scale [Experience]; no free lunch—there is no “best architecture” detached from the task (Wolpert, 1996).
- For long sequences, first account for the quadratic cost of attention and supply positional information separately (Vaswani et al., 2017).
- If a complex architecture is no better than a simple baseline, there is no reason to use it [Experience]; a new module's gain must be traceable to its source (Lipton & Steinhardt, 2019).

**When deep networks train unstably**
- Add residual connections first and treat depth as an optimization problem, not as overfitting to regularize away (He et al., 2016).
- Normalization layers make deep training less sensitive to initialization and learning rate, allowing larger learning rates (Ioffe & Szegedy, 2015).
- Overfit a single small batch to confirm the pipeline is sound before running on the full dataset [Experience].

**Choosing a generative model**
- Explicit density, stable scaling, discrete text generation → autoregressive (Brown et al., 2020).
- High-fidelity images or continuous signals and multi-step sampling is acceptable → diffusion; distillation and deterministic samplers can mitigate latency (Ho et al., 2020).
- Fast single-step sampling and you can handle unstable training → GAN, accepting mode collapse (Goodfellow et al., 2014).
- Structured latent space and an explicit variational lower bound → VAE, accepting slightly blurry samples (Kingma & Welling, 2013).

**Planning a training budget**
- Fit power laws on small models, then extrapolate to the target compute (Kaplan et al., 2020); what is extrapolated is loss, not any task's score.
- By default scale parameters and data together (Hoffmann et al., 2022); when inference cost dominates, deliberately overtrain a smaller model.
- Report compute, energy, and cost for both training and tuning; do not treat early estimates as current fixed values (Strubell et al., 2019).
- Do not infer from small models that “the task can't be done”, and do not plan on “emergence”; look at curves with continuous metrics (Wei et al., 2022b; Schaeffer et al., 2023).

**Transfer learning**
- Start from a pretrained model: understanding tasks use a bidirectional encoder plus fine-tuning (Devlin et al., 2019); generation tasks, or scenarios where the task description itself is the interface, use an autoregressive model with few-shot examples (Brown et al., 2020).
- [Experience] Prompting and few-shot examples first, then lightweight adaptation, then full fine-tuning; consider training from scratch only with very large data, a distribution far from the pretraining corpus, or strict latency requirements.
- Pretrained representations still rely on shortcuts, and high downstream scores do not mean robustness (Geirhos et al., 2020); high accuracy on ImageNet does not equal scene understanding (Deng et al., 2009).

## Common misconceptions

| Common claim | What the discipline says | Basis |
|---|---|---|
| Deeper networks get worse, so they are overfitting | It is degradation: training error itself rises; residual connections fix it | (He et al., 2016) |
| The perceptron cannot compute XOR, so neural networks are no good | The proof covers single layers only; multiple layers plus backpropagation get around it | (Minsky & Papert, 1969; Rumelhart et al., 1986) |
| New architectures are always better than old ones | An architecture is an inductive bias; it is only good if it matches the data structure and data volume | (Wolpert, 1996) |
| Transformers have no inductive bias and work everywhere | No positional bias, quadratic attention cost; long context needs dedicated mechanisms | (Vaswani et al., 2017) |
| More parameters is always better; put the whole budget into parameters | Given compute, parameters and data should scale together; existing models were generally undertrained | (Hoffmann et al., 2022) |
| The Chinchilla ratio is the default for every model | It minimizes training compute; when inference cost dominates, overtrain a smaller model | (Hoffmann et al., 2022) |
| GAN instability is just bad tuning | The minimax game itself brings instability, vanishing gradients, and mode collapse | (Goodfellow et al., 2014) |
| Diffusion sampling is slow; a bit of engineering will fix it | Multi-step denoising is mechanistic and can only be mitigated | (Ho et al., 2020) |
| Loss is still falling, so task scores will rise too | Downstream metrics do not always improve smoothly with loss | (Kaplan et al., 2020) |
| Small models can't do it, so the approach is a dead end | Near-random small models do not rule out large models crossing a threshold; but “emergence” may be a measurement artifact | (Wei et al., 2022b; Schaeffer et al., 2023) |

## Disputes and frontier

- **General methods or domain bias**: Sutton (2019) argues general methods that scale with compute beat hand-crafted knowledge in the long run; evidence on the other side is that general networks cannot do without inductive bias (Wolpert, 1996), and classifiers trained on ImageNet still rely on shortcuts such as texture (Geirhos et al., 2020). This mixes an empirical regularity with a value judgment: lean toward general methods when compute is abundant and tasks are verifiable; lean toward explicit bias when data is scarce and safety is critical.
- **Parameters or data**: the Kaplan et al. (2020) ratio was corrected by Hoffmann et al. (2022) and the latter is now mainstream practice; but it is only optimal for training compute, and inference-heavy settings reverse the conclusion.
- **Is emergence an artifact**: give both camps—Wei et al. (2022b) and Schaeffer et al. (2023) (see core claim 7).
- **Why normalization works**: the original explanation was removing internal covariate shift (Ioffe & Szegedy, 2015); later work argues its real effect is smoothing the optimization landscape (Santurkar et al., 2018)—mechanism unsettled, preliminary evidence.
- **Why overparameterization generalizes**: networks can fit random labels and still generalize, which explicit capacity bounds cannot explain (Zhang et al., 2021); details in `learning-and-generalization.md`.

## Citation boundaries

- Goodfellow et al. (2016) is a textbook written before Transformers, diffusion models, and scaling laws, so it does not support conclusions about contemporary architectures; Goodfellow et al. (2014) is the original GAN paper—do not confuse the two. LeCun et al. (2015) is another review, supporting only general knowledge of what deep learning is, not performance claims.
- Krizhevsky et al. (2012): closed-set supervised image classification; later work shows its representations are fragile to texture bias and adversarial perturbations.
- He et al. (2016): solves depth optimization and gradient propagation; does not guarantee test generalization or robustness to distribution shift.
- Rumelhart et al. (1986): the algorithmic cornerstone of backpropagation; early methods could not train very deep architectures.
- Minsky & Papert (1969): the impossibility proof covers only single-layer and restricted local perceptrons, and is often mis-cited as “neural networks as a whole don't work”.
- Hochreiter & Schmidhuber (1997): cite both authors in full; the sequential dependency of recurrent structures limits large-scale parallel training, and Transformers have replaced them in modern language modeling.
- Vaswani et al. (2017): quadratic attention growth; lacks a natural positional bias, so long context and positional extrapolation need dedicated mechanisms.
- Kingma & Welling (2013): cite 2013 per the arXiv registry, not the 2014 conference version.
- Goodfellow et al. (2014): likewise 2014 per the arXiv registry.
- Ho et al. (2020): sampling latency can be mitigated by distillation and deterministic samplers, but not at zero cost; less direct than autoregression for discrete text generation.
- Kaplan et al. (2020): fixed learning-rate schedule and insufficiently tuned hyperparameters; overestimated the weight of parameters relative to data.
- Hoffmann et al. (2022): optimal for training compute, not for inference cost.
- Wei et al. (2022b) is the emergent-abilities paper, with the suffix; chain-of-thought is Wei et al. (2022a).
- Schaeffer et al. (2023): refutes “unpredictable emergence”, does not deny the engineering threshold of “usable only at some scale”.
- Sutton (2019): a methodological essay, not quantitative research; cannot be stretched to “data quality, formalization, and safety constraints are worthless”.
- Deng et al. (2009): single-label object classification, with label noise and geographic/cultural bias. Strubell et al. (2019): carbon numbers depend on the grid, hardware, and whether R&D experiments are counted; not current fixed values.
- Devlin et al. (2019) and Brown et al. (2020): the former is an encoder for understanding tasks, the latter few-shot generation; for their respective boundaries see `llms.md`.
