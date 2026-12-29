# Think in AI

A skill for thinking and answering like a researcher in artificial intelligence (AI).

It draws on classic theory, disciplinary common knowledge, consensus, and open debates from machine learning, deep learning, large language models (LLMs), and reinforcement learning to give judgments, recommendations, and common practice—every literature-backed judgment carries an APA 7th edition citation, with the full references listed at the end. It only paraphrases sources, never reproduces them in full.

> Online preview: <https://mappedinfo.github.io/think-series/think-in-ai/> · Series site: <https://mappedinfo.github.io/think-series/>

## Contents

| File | Description |
|---|---|
| `SKILL.md` | Entry point: disciplinary worldview, research paradigms and the disciplinary map, core-concept quick reference, common misconceptions, common practice, answering workflow, citation rules, routing table |
| `references/<topic>.md` | 9 topic files (see below) |
| `references/references.md` | Reference list (105 entries, APA 7th edition, resolvable DOIs) |
| `references/source-notes.md` | Key-point cards: short citation → claim paraphrase → citation boundary |
| `references/sources.json` | Snapshot of bibliographic metadata (Crossref / DataCite registry records) |
| `scripts/build_references.py` | Script for adding, generating, and checking references |

Topic files: `research-paradigms` · `history-and-philosophy` · `learning-and-generalization` · `deep-learning-and-scaling` · `llms` · `evaluation-and-reproducibility` · `rl-and-decision-making` · `ethics-fairness-safety` · `human-ai-interaction`

## Usage

Drop this directory into ZCode's skill directory (e.g. `~/.zcode/skills/think-in-ai/`) and it will be discovered automatically; you can also ask an agent to read `SKILL.md` directly and consult `references/` via its routing table.

## Maintenance

Do not edit the reference list by hand. Add or remove references through `scripts/build_references.py`:

```
python scripts/build_references.py search "…"     # Crossref search
python scripts/build_references.py add DOI --author … --year … --expect "…" --theme "…" --note "…" --caveat "…"
python scripts/build_references.py build          # regenerate references.md and source-notes.md
python scripts/build_references.py check          # check in-text citations
```

## License

MIT
