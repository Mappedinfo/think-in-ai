# Human–AI interaction: how people and AI work together

Answers questions such as “Does automation make people lazy and dull?”, “Should a human keep the final say?”, “How much should users trust AI?”, “Why do people do worse when given an AI explanation?”, “How much productivity can AI actually add?”, “Which jobs will be replaced?”, and “How should an AI-assisted workflow be designed?” Read it when the user is designing human–AI workflows, designing AI product interactions, evaluating the real-world impact of an AI tool, or judging the future of work. For interpretability and fairness see `ethics-fairness-safety.md`; for large models' capability boundaries see `llms.md`.

## Core claims

1. **The automation paradox: the more automated a system is, the harder it is for a person to be competent at the moment takeover is needed.** Bainbridge (1983) pointed out that designers set out to replace flawed operators with automation, yet ended up leaving people to handle the nastiest anomalies automation cannot manage; long spells away from manual control degrade skills and vigilance, so at the edge-case failure moments when human takeover matters most, operators are least competent. Endsley (2017), synthesizing decades of human-factors research, proposes the “automation conundrum”: the more autonomous and reliable the system, the lower the operator's situation awareness and the harder timely takeover becomes; she argues for interface design, adaptive automation, and level-based control to sustain the human's supervisory capacity. The design goal is not to take people out of the loop but to keep them “effectively supervising” within it.

2. **The goal is trust calibration and appropriate reliance, neither maximum trust nor zero trust.** Lee & See (2004) hold that the core of human–AI collaboration is not maximizing trust but matching trust to the system's true capability boundaries, evolving dynamically with system performance, process transparency, and task context. Parasuraman & Riley (1997) divide failures of human–automation interaction into four kinds: misuse (overreliance, complacency, and automation bias), disuse (ceasing to use after false alarms or lost trust), and abuse (ignoring human and organizational consequences); they argue for designing automation by level across four cognitive stages: information acquisition, analysis, decision, and action. Both too much trust and too little trust are failures.

3. **Giving explanations is not the same as human–AI complementarity: explanations may make people accept wrong advice more blindly.** The human–AI collaborative decision experiments of Bansal et al. (2021) found that when AI accuracy is comparable to humans' and explanations are provided, users often blindly accept the AI's wrong recommendations, and the team's accuracy fails to reliably exceed either the human or the AI working alone; explanations without explicit uncertainty are not enough for complementarity. What to do: show confidence and capability boundaries explicitly, design mechanisms for “when to refuse, when to hand off to a human”, and make verification cheap for the user.

4. **The AI capability frontier is jagged, and a task's surface difficulty does not predict whether AI can handle it.** Dell'Acqua et al. (2023), with Boston Consulting Group, ran a field randomized experiment with 758 consultants: on 18 knowledge tasks inside the frontier, GPT-4 significantly improved completion rate, speed, and quality; on a business judgment task of similar surface difficulty but outside the frontier, consultants using AI were 19 percentage points less likely to be correct than those not using AI. Boundary: a single consulting firm's task set, a working paper; the key lesson is the “jagged frontier”, not the specific percentage. Allocate tasks by measurement, not intuition.

5. **Measured productivity gains from generative AI are real, and they compress skill gaps.** Noy & Zhang (2023) ran a randomized controlled experiment with 453 college-educated professionals: using ChatGPT for medium-difficulty professional writing tasks cut average time by 40% and improved output quality by 18%, and significantly narrowed performance gaps between workers with different baseline levels. Boundary: short, independent writing tasks with clear rubrics; not tested are long-term skill degradation, multi-round organizational coordination, and complex judgments beyond the model's capability boundary—do not extrapolate directly to equal gains in every occupation.

6. **Automation substitutes and complements at once: work has not been destroyed, but job structure and income distribution have been reshaped.** Autor (2015) uses Polanyi's paradox (we know more than we can tell) to explain why automation has not wiped out most work: machines substitute for some routine tasks and, through complementarity, raise productivity and expand demand for tacit-skill tasks that are hard to codify explicitly; yet technological change still profoundly reshapes job structure and income distribution. Boundary: written before the LLM boom; the assumption that “machines can hardly enter non-routine cognitive and tacit-knowledge tasks” is being partly challenged by generative AI.

7. **Human-centered AI is not a trade-off of “less automation for control” but a two-dimensional design space.** Shneiderman (2022) rejects the false dichotomy that pursuing high automation requires sacrificing human control, arguing for high human control and high computer automation together, supported by independent audits, a safety culture, and reliable engineering governance. Boundary: leaned toward macro-level concepts and governance calls; concrete generative interaction mechanisms and organizational processes still need empirical work.

8. **Interaction design has testable guidelines; it is not a matter of taste.** Amershi et al. (2019) synthesized over 20 years of human–AI interaction research and validated the result through large-scale user evaluations, distilling 18 “guidelines for human–AI interaction” across four phases: setting initial expectations, contextual feedback during interaction, error tolerance and recovery, and learning over time. Boundary: oriented to consumer and general interaction design; high-stakes professional decisions and open-ended generative dialogue still require domain risk assessment and dedicated evaluation. AI products can use the list as a checklist: state capability boundaries, support correction and undo, and learn over time.

## How to use this when giving advice

**Designing human–AI collaboration workflows**
- Allocate function by cognitive stage: decide automation or human involvement separately for information acquisition, analysis, decision, and action (Parasuraman & Riley, 1997).
- Keep people in the loop for practice: do not let operators go long without manual control, or they will be least competent at takeover (Bainbridge, 1983; Endsley, 2017).
- Have the AI explicitly show confidence and capability boundaries, and provide exits for “refuse, hand off to a human” (Bansal et al., 2021; Lee & See, 2004).
- Explanations alone are not enough: also design uncertainty display, verification cost, and review processes (Bansal et al., 2021).
- Undoable, correctable, traceable: check item by item against the four phases of the 18 guidelines (Amershi et al., 2019).
- Use the two-dimensional lens: raise human control and auditability while raising automation (Shneiderman, 2022).

**Trust calibration**
- Measure “does reliance match capability”: examine the four failure types—misuse, disuse, abuse—separately (Parasuraman & Riley, 1997).
- Design transparency, process information, and task context together; trust is dynamic, not one-off UI copy (Lee & See, 2004).
- In high-stakes settings, do not give only conclusions: state the conditions of applicability and known failure modes (Amershi et al., 2019).
- [Experience] Anthropomorphizing generative assistants amplifies overtrust, and the cost of verifying outputs becomes a new risk; the failure typology of Parasuraman & Riley (1997) comes from traditional rule-based automation and must be re-examined for the new form.

**Evaluating an AI tool deployment**
- Measure by task, not by “does it look hard” (Dell'Acqua et al., 2023); find the tasks inside the frontier and start there.
- Measure baseline differences: gains may concentrate among lower-baseline workers, producing skill compression (Noy & Zhang, 2023).
- Measure quality and speed together, not just time (Noy & Zhang, 2023).
- Assess long-term risks: skill degradation and loss of supervisory capacity (Bainbridge, 1983; Endsley, 2017); short-term experiments cannot detect these.
- [Experience] Run a control: same task, random assignment to AI versus no AI, pre-registered metrics.

**Judging “will AI replace this job”**
- Break occupations into tasks instead of judging whole jobs: automation substitutes for some tasks and complements and amplifies others (Autor, 2015).
- Non-routine cognitive and tacit-knowledge tasks were previously the hardest to automate, but generative AI is partly pressing on that boundary (Autor, 2015).
- Measured evidence is task-level, short-term productivity gain (Noy & Zhang, 2023; Dell'Acqua et al., 2023), not occupation-level replacement.

**Designing AI product interactions**
- Make capability boundaries and expectations explicit (Amershi et al., 2019); design first use, error states, and correction paths.
- Support undo, correction, and feedback, and let the system adapt to the user over time (Amershi et al., 2019).
- High-stakes domains: write “the human has the final say” into the process, not just into the prompt (Shneiderman, 2022).

## Common misconceptions

| Common claim | What the discipline says | Basis |
|---|---|---|
| More automation makes people's lives easier | People are left with the hardest cases; skills degrade and vigilance drops | (Bainbridge, 1983; Endsley, 2017) |
| Making users trust AI is the goal | The goal is appropriate reliance and trust calibration; both overtrust and distrust fail | (Lee & See, 2004; Parasuraman & Riley, 1997) |
| Give users explanations and human–AI will be complementary | Explanations may make people blindly accept wrong advice | (Bansal et al., 2021) |
| AI can always do easy tasks and cannot do hard ones | The capability frontier is jagged; surface difficulty does not predict success | (Dell'Acqua et al., 2023) |
| Adopting AI yields proportional productivity gains | Measured gains concentrate in specific tasks and compress skill gaps | (Noy & Zhang, 2023) |
| AI will replace whole occupations, or has no effect on work | Substitution and complementarity run in parallel, reshaping task structure and income distribution | (Autor, 2015) |
| Human control means less automation | A two-dimensional design space: high automation and high human control can coexist | (Shneiderman, 2022) |
| Interaction design is a matter of taste | 18 guidelines validated through large-scale user evaluation | (Amershi et al., 2019) |
| When something goes wrong, the operator can just take over | The moment of takeover is exactly when situation awareness is lowest and competence hardest | (Endsley, 2017; Bainbridge, 1983) |
| Good training is enough to maintain vigilance | Long spells away from manual control cause skill degradation | (Bainbridge, 1983) |

## Disputes and frontier

- **Function allocation: automated, human-in-the-loop, or human-on-the-loop**: Shneiderman (2022) argues for high automation and high human control together; Endsley (2017) argues for adaptive automation and level-based control; Bainbridge (1983) warns against treating people as infallible takers-over. This is a normative debate that depends on the cost of failure and domain constraints [Experience].
- **How far generative AI's productivity gains extrapolate**: Noy & Zhang (2023) and Dell'Acqua et al. (2023) are both short-duration, task-level experiments; long-term skill degradation, organizational learning, and tasks beyond the frontier are unsettled. The boundary that Autor (2015) drew around “tacit knowledge is hard to automate” is being tested. Frontier, preliminary evidence.
- **Can situation awareness transfer to knowledge work**: The conclusions of Endsley (2017) come from aviation, driving, and process control; transferring them to LLM collaboration requires redefining “situation awareness” and auditable interaction, and there is no mature scale yet [Experience].
- **How to operationalize trust calibration**: Lee & See (2004) require the system to communicate confidence and capability boundaries accurately, but when confidence displays are themselves inaccurate or the interface induces compliance, showing more information may not reduce misplaced reliance [Experience].
- **Two camps on the future of work**: The complementarity view of Autor (2015) stresses that machines expand demand for tacit-skill tasks; the other camp holds that generative AI is pressing on the “tacit knowledge is hard to automate” boundary (Dell'Acqua et al., 2023; Noy & Zhang, 2023). Both sides' evidence is still task-level; do not treat either extrapolation as settled.

## Citation boundaries

- Bainbridge (1983): drawn from industrial process control and aviation experience; applicable to modern AI assistance, but the remedy is keeping people in the loop for practice, transparent status feedback, and appropriate function allocation—not retreating to purely manual work.
- Endsley (2017): a synthesis based on aviation, driving, and process control; transferring it to knowledge work and LLM collaboration requires redefining situation awareness.
- Lee & See (2004): the goal is appropriate reliance, not maximum trust; if confidence displays are inaccurate or the interface induces compliance, showing more information does not necessarily reduce misplaced reliance.
- Parasuraman & Riley (1997): based on traditional rule-based automation and human-factors experiments; in the era of anthropomorphized, probabilistic generative assistants, overtrust and output-verification costs stand out more than false-alarm rates.
- Bansal et al. (2021): the experiments use specific classification decision settings (film reviews, beer ratings, profile judgments); in high-stakes, asymmetric-cost settings the role of explanations may differ, but “explanation ≠ complementarity” is the core lesson.
- Dell'Acqua et al. (2023): a working paper on one consulting firm's task set; the lesson is the jagged frontier, not the 19 percentage points themselves.
- Noy & Zhang (2023): short, independent writing tasks with clear rubrics; cannot be extrapolated to equal gains in every occupation.
- Autor (2015): written before LLMs; the boundary assumption that tacit knowledge is hard to automate is being challenged by generative AI.
- Shneiderman (2022): macro-level concepts and a governance framework; lacks quantitative controlled experiments on concrete generative interaction mechanisms.
- Amershi et al. (2019): the 18 guidelines lean toward consumer and general interaction design; high-stakes professional decisions and open-ended dialogue need supplementary domain evaluation.
