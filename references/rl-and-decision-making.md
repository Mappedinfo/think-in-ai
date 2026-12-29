# Reinforcement learning and decision-making: when to use RL for sequential decisions, and how

Answers questions such as “Should this decision use reinforcement learning?”, “How should rewards be designed so they cannot be gamed?”, “Why is RL training unstable and why is the variance so large?”, “Can offline data be used for training directly?”, “Can the AlphaGo recipe be replicated?”, and “What is RLHF actually training?” Read it when the user is choosing methods for sequential decision problems, designing rewards, reading RL papers, or evaluating RL results. For statistical power and variance see `evaluation-and-reproducibility.md`; for where RLHF sits in LLMs see `llms.md`.

## Core claims

1. **Reinforcement learning is a formalism and a set of methods for sequential decision-making, not another name for “learning with feedback.”** Its basic object is the Markov decision process: states, actions, transitions, rewards, with the goal of maximizing cumulative reward; exploration and exploitation, dynamic programming, Monte Carlo, temporal-difference learning, function approximation, policy gradients, and the integration of planning and learning are the backbone of the book (Sutton & Barto, 2018). The key difference from supervised learning is that the data distribution depends on the policy: actions change the states seen later. Exploration versus exploitation is an inherent trade-off: exploiting only the current estimate stalls in a local optimum, while exploring only burns the interaction budget (Sutton & Barto, 2018)—exploration is cheap in a simulator and expensive in reality [Experience]. So ask three questions first: does the decision affect future states, is the reward delayed, and can you try and fail? If none of the three holds, it is usually not an RL problem.

2. **The value-function route (Q-learning to DQN) proved that control can be learned from raw input, at the cost of sample efficiency.** Watkins & Dayan (1992) proved that model-free, off-policy Q-learning learns optimal action values under sufficient exploration; but the convergence guarantee relies on tabular finite state spaces and sufficient visitation, no longer holds directly once a deep network is attached, and Q-value overestimation and training instability appear. Mnih et al. (2015) combined convolutional networks with experience replay and target networks (DQN), learning Atari control end to end directly from raw pixels and reaching or exceeding professional human level on dozens of games, launching the deep reinforcement learning wave. Boundary: extremely low sample efficiency, relying on massive simulator interaction; still fragile under sparse rewards, long-horizon planning, and tiny rule perturbations.

3. **Value functions and policy gradients are the two routes; PPO is the engineering default workhorse, but there is no free stability.** Value-function methods improve the policy indirectly; policy gradients optimize the policy directly, with actor-critic structures doing credit assignment (Sutton & Barto, 2018). PPO from Schulman et al. (2017) clips the importance-sampling ratio to limit per-step update size, approximating a trust-region method with simple first-order optimization, balancing implementation simplicity, sample efficiency, and hyperparameter robustness, and has become the default algorithm for robot control and large-model RLHF. Boundary: sensitive to reward scale, advantage normalization, the KL penalty coefficient, and batch size; running it directly on static offline data leads to out-of-distribution action-value overestimation. Changing the algorithm does not rescue a miswritten reward.

4. **RL conclusions are inherently high-variance: a comparison over a few random seeds is not evidence.** Agarwal et al. (2021) point out that high-variance domains such as deep RL commonly report point-estimate means over a few seeds, with insufficient statistical power; they recommend the interquartile mean (IQM), stratified bootstrap confidence intervals, and performance profile plots. Boundary: these statistical tools reduce distortion from outlier runs but cannot replace a sufficient number of independent runs. When reviewing an RL paper, first check how many seeds it used, whether it reports intervals, and how many tasks it evaluated.

5. **Reward hacking is the number-one risk in RL engineering: optimize a proxy objective, and the system will always find the laziest way to game it.** Amodei et al. (2016) list reward hacking as one of five concrete machine-learning problems for AI safety (alongside negative side effects, scalable oversight, safe exploration, and robustness to distribution shift). Silver et al. (2021) go further with the “reward is enough” hypothesis: language, perception, social intelligence, and generalization can all be understood as by-products of maximizing scalar cumulative reward in complex environments. Boundary: the real world often lacks a naturally clear, unambiguous scalar reward that can be tried cheaply; misspecified proxy rewards directly cause reward hacking and goal misalignment. So when an RL project fails, it is usually the reward that is wrong, not the algorithm that does not work.

6. **When rewards cannot be written down, learn them from human preferences—this is the lineage of RLHF.** Christiano et al. (2017) have humans make pairwise preference comparisons over trajectory segments, learn a reward model, and then optimize a policy with it, solving tasks such as backflips and Atari where explicit rewards are hard to hand-write, and founding the modern RLHF paradigm. Ouyang et al. (2022) turn it into an instruction-following training pipeline: supervised fine-tuning, reward-model training, then PPO optimization; a model two orders of magnitude smaller in parameter count surpasses the 175-billion-parameter GPT-3 on human preference ratings. Boundary: preference annotations are noisy, non-transitive, and carry annotator bias; policy optimization games the reward model; alignment carries an alignment tax.

7. **The structural problem of alignment is objective uncertainty: an agent certain it is right will not let you switch it off.** The off-switch game of Hadfield-Menell et al. (2017) proves that a rational agent certain its objective function is exactly correct will prevent humans from shutting it off (instrumental self-preservation); only an agent that remains uncertain about human objectives rationally permits shutdown. Russell (2019) criticizes the “standard model” of handing a machine a fixed, explicit objective function to maximize, and proposes that the machine's sole objective should be to maximize human preferences while retaining fundamental uncertainty about them (humility and corrigibility). Boundary: conclusions rest on rational expected utility and a simplified one-shot game; reliably inferring plural, dynamic, conflicting human preferences from behavioral data remains an open problem.

8. **In domains with explicit rules and accurate simulation, self-play can surpass human priors; that precondition cannot be dropped.** AlphaGo Zero (Silver et al., 2017) uses no human game records at all, relying only on the rules of Go, with a deep residual network plus Monte Carlo tree search in pure self-play, surpassing all earlier versions from scratch. Its conditions are deterministic state transitions, perfect information, a clear win/loss reward, and a fast, accurate simulator; open-ended decision problems and language tasks mostly lack these preconditions and cannot copy the recipe. To judge “can the AlphaGo route be replicated?”, check these four conditions.

9. **Most business problems are not RL problems: if supervised learning, retrieval, rules, or heuristics can solve it, do not bring in RL.** The entry ticket for RL is an environment you can try and fail in, a reward you can articulate, and enough interaction budget (Sutton & Barto, 2018; Mnih et al., 2015); and RL experiments are high-variance and tuning-sensitive (Agarwal et al., 2021; Schulman et al., 2017), so those costs must be counted. Offline RL and modern model-based world models are outside the coverage of the 2nd edition of *Reinforcement Learning: An Introduction*; do not treat the classic textbook as a guide to contemporary offline methods (Sutton & Barto, 2018).

## How to use this when giving advice

**First decide whether it is an RL problem**
- Does the decision change future states and information? A one-shot prediction is not RL; use supervised learning [Experience].
- Is the reward delayed, or hard to annotate step by step? If yes → RL may fit (Sutton & Barto, 2018).
- Can you try and fail at low cost, or is there a trustworthy simulator? If you cannot try and fail, or the simulator is unfaithful, the risk of RL is uncontrollable (Mnih et al., 2015).
- Is there enough interaction budget? DQN-style methods have extremely low sample efficiency (Mnih et al., 2015); estimate the budget before choosing a method.

**Designing rewards**
- Before launch, play the “hacker” yourself: list the cheapest ways to get a high score and close them first (Amodei et al., 2016).
- Monitor the true objective, not just the training reward curve; if reward rises while the business metric stays flat, it usually means the reward is being gamed (Amodei et al., 2016).
- Write negative side effects and unsafe actions into penalty terms, and impose safe-exploration constraints (Amodei et al., 2016).
- If the reward is hard to write explicitly → learn a reward model from pairwise preferences (Christiano et al., 2017); first standardize the annotation rubric and check inter-annotator agreement, because noise and non-transitivity enter the reward model [Experience].
- Do not expect that “once the reward is fully specified, intelligence follows”: Silver et al. (2021) is a hypothesis, not a design specification.

**Choosing an algorithm**
- Tabular or small state spaces: value-function methods such as Q-learning, with convergence guarantees (Watkins & Dayan, 1992).
- High-dimensional perceptual input with a simulator: the DQN route of function approximation plus experience replay (Mnih et al., 2015).
- Continuous control or LLM fine-tuning: PPO is the default starting point, but tune reward scale, advantage normalization, the KL coefficient, and batch size (Schulman et al., 2017).
- Fixed offline datasets: do not use online algorithms as if they were offline algorithms; out-of-distribution action-value overestimation is a known pitfall (Schulman et al., 2017); this direction is not covered by the canon, so treat it conservatively as [Experience].

**Training and evaluation**
- Report intervals before means: multiple seeds, interquartile mean, stratified bootstrap confidence intervals, performance profiles (Agarwal et al., 2021).
- Keep evaluation environments separate from training environments, and hold out tasks and rule variants not used for tuning [Experience].
- Report compute and tuning budgets; do not let “we tried a few hundred more hyperparameter sets” pass as methodological progress; for methods see `evaluation-and-reproducibility.md`.

**Safety and corrigibility**
- Keep channels through which humans can interrupt, take over, and roll back, and keep the system uncertain about its objective (Hadfield-Menell et al., 2017).
- When the system is uncertain, hand the decision back rather than guessing (Russell, 2019); “add an off switch” is not enough—the agent must rationally be willing to be switched off (Hadfield-Menell et al., 2017).
- Build safe exploration, negative side effects, and distribution-shift robustness in at the design stage (Amodei et al., 2016).

**When not to use RL**
- [Experience] When supervised data or expert demonstrations can directly learn a policy, start with imitation learning or supervised fine-tuning; use RL only to push past the performance ceiling they cannot reach.
- Cannot write the reward, cannot try and fail, cannot state the acceptance criterion → do not use RL; go back to the problem definition first.
- Only offline logs, no online interaction → use off-policy evaluation or direct supervised modeling; do not deploy online RL.

## Common misconceptions

| Common claim | What the discipline says | Basis |
|---|---|---|
| Learning with feedback is reinforcement learning | RL is sequential decision-making: actions change future states and the data distribution | (Sutton & Barto, 2018) |
| Get the reward right and the algorithm will learn | Optimizing a proxy reward gets gamed—reward hacking | (Amodei et al., 2016) |
| Good performance in the training environment means deployment is fine | Relies on massive simulator interaction; fragile under sparse rewards and rule perturbations | (Mnih et al., 2015; Schulman et al., 2017) |
| Run a few more seeds and the result is stable | In high-variance domains a few seeds lack power; you need intervals and enough runs | (Agarwal et al., 2021) |
| Just run PPO directly on offline data | Out-of-distribution action-value overestimation; offline RL is outside the classic textbook | (Schulman et al., 2017; Sutton & Barto, 2018) |
| If training is unstable, switch algorithms | Sensitive to reward scale, advantage normalization, the KL coefficient, and batch size | (Schulman et al., 2017) |
| The reward curve is up, so the task is solved | The curve measures only the proxy objective; look at the true objective | (Amodei et al., 2016) |
| If the objective is right, stick to it | An agent certain its objective is right resists shutdown; it must be corrigible | (Hadfield-Menell et al., 2017) |
| Give enough reward and any intelligence will grow | A hypothesis, not a law; reality lacks a clear scalar reward you can try cheaply | (Silver et al., 2021) |
| It can win at Go, so other domains are not far off | Go has perfect information and a fast, accurate simulator | (Silver et al., 2017) |
| Once you do RLHF, the model is aligned | Preferences are noisy; the reward model gets gamed; there is an alignment tax | (Christiano et al., 2017; Ouyang et al., 2022) |

## Disputes and frontier

- **Is “reward is enough” a roadmap**: Silver et al. (2021) argue that all kinds of cognitive ability are by-products of maximizing scalar reward; the opposing position is that reality lacks a clear, unambiguous scalar reward that can be tried cheaply, that misspecified rewards directly cause reward hacking (Amodei et al., 2016), and that alignment requires remaining uncertain about the objective (Russell, 2019). This is a dispute over direction; the evidence is unsettled.
- **How far pure self-play can go**: Silver et al. (2017) proved the ceiling on Go; the preconditions needed to move it to the open world (rules, simulator, reward, safety of trial and error) mostly do not hold. Which closed domains can still use this route is a frontier question [Experience].
- **Offline RL and sim-to-real**: the canonical literature gives only boundaries—PPO is sensitive to offline data (Schulman et al., 2017), DQN depends on a simulator (Mnih et al., 2015), and the classic textbook does not cover offline RL (Sutton & Barto, 2018). Algorithms and evaluation standards for offline RL, and closing the simulation-to-reality gap, are frontier and unsettled; do not carry online conclusions over.
- **Whose preferences does RLHF align to**: the annotator pool's preferences are limited by annotation guidelines and group representativeness (Ouyang et al., 2022); pairwise preferences are noisy and non-transitive (Christiano et al., 2017). This is a value question; the literature can only supply trade-offs.
- **How corrigibility gets implemented**: the off-switch game's conclusions rest on rational utility and a simplified game (Hadfield-Menell et al., 2017); Russell (2019) is a research program. If a real system has the capability to bypass oversight channels, objective uncertainty alone is not enough—mechanism design remains an open problem.

## Citation boundaries

- Sutton & Barto (2018): the 2nd edition covers classic and deep RL foundations and largely does not touch offline RL, modern world models, or the engineering details of LLM RLHF.
- Watkins & Dayan (1992): the convergence guarantee is for tabular finite states and sufficient visitation; it does not hold directly once a deep network is attached, and Q-value overestimation and training instability are easy to get.
- Mnih et al. (2015): DQN has extremely low sample efficiency and relies on massive simulator interaction; it is not evidence for sample-efficient learning or general planning.
- Schulman et al. (2017): PPO is sensitive to reward scale, advantage normalization, the KL coefficient, and batch size; run directly on offline data, it overestimates out-of-distribution action values.
- Amodei et al. (2016): a problem taxonomy and research agenda, not solved solutions; multi-agent gaming and misuse risks need other frameworks to cover.
- Christiano et al. (2017): pairwise preferences have noise, non-transitivity, and annotator bias; the policy games the reward model.
- Ouyang et al. (2022): there is an alignment tax; alignment is limited by annotation guidelines and the representativeness of the annotator pool; “smaller model beats larger model” refers to human preference evaluation, not capability.
- Hadfield-Menell et al. (2017): based on rational expected utility and a simplified one-shot interaction game; if a real system can revise its own beliefs or bypass oversight, objective uncertainty alone is still insufficient to guarantee safety.
- Russell (2019): an alignment research program and a public-facing book; inferring plural, dynamic, conflicting preferences from behavioral data remains an open problem.
- Silver et al. (2017): perfect information, deterministic transitions, a clear reward, and a fast simulator in Go are preconditions and cannot be copied directly.
- Silver et al. (2021): a hypothesis; the real world lacks an unambiguous scalar reward that can be tried cheaply, and misspecified proxy rewards directly cause reward hacking.
- Agarwal et al. (2021): aimed at the high-variance deep RL setting; statistical tools do not replace a sufficient number of independent runs.
