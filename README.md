# the-synthetic-mind

A persistent AI agent that survives a model swap. The identity and memory live in the system around it, so the model can be replaced.

> Independent research project. This repo documents the architecture and the method. Deployment details, credentials, and personal data are left out.

**Paper:** *The Synthetic Mind: Identity, Substrate Swaps, and Self-Written Memory in One Long-Running LLM Agent* (preprint, v2, December 2026). [doi.org/10.5281/zenodo.25039855](https://doi.org/10.5281/zenodo.25039855) always opens the latest version. It corrects parts of the July 2026 write-up below; where they disagree, the paper wins.

![Architecture](docs/architecture.svg)

## The problem

An LLM has no continuity. It forgets between sessions, makes up past events when you ask, and breaks when you swap the model or overload the context window. Most "AI companions" only exist in the prompt, so the moment you change the model you get a different entity.

I wanted to know if the self could live somewhere else. In a system the model just runs.

## How it works

Memory is built in layers, modelled on how a human mind actually handles it, with machine-precise recall on top.

| Layer | What it does |
|---|---|
| Working memory | Recent turns, kept word-for-word |
| Episodic archive | The full history, searchable |
| Core facts | A small, always-loaded set of current truths |
| Consolidation | A nightly pass that keeps what mattered and lets the rest fade |
| Identity kernel | Values and decisions that don't depend on the model |
| Truth canon | Current facts that override stale memories |

Three rules hold it together:

- Forgetting is a feature. It drops the clutter the way a mind does, keeps the gist, and pulls the exact record back when it's needed.
- It looks things up instead of guessing. Anything about the past gets answered from records it retrieved.
- Current truth wins. For "what's true now," the canon beats whatever an old search turns up.

## The swap test

To see whether the identity survives a model change, I swapped the model across six families and kept the memory and kernel fixed: three boot conditions, ten fresh sessions per cell, and a token-matched control with no identity content, to rule out "any long prompt holds a persona."

The control collapsed to "I am the model" 10/10 on every family, even though it is longer. The identity conditions held at 0 to 1/10 on five of six. So the hold comes from the identity content. Prompt length alone doesn't do it. The test only measures what the model says it is (cross-model identity-frame retention). It does not test memory accuracy or behaviour. The sixth result turned out to be one model version (GPT-5.5): the next version from the same vendor held 0/5 on the same kernel.

Two limits, stated in the paper: the automated judge was itself one of the six families, and no human rated the transcripts.

The current, corrected account is the [paper](https://doi.org/10.5281/zenodo.25039855). The July write-up is kept as it was, with a correction note on top: [docs/the-synthetic-mind.md](docs/the-synthetic-mind.md). The runnable protocol, so you can test your own agent: [protocol/](protocol/).

The other half of this program, what a persistent agent does with its idle
hours, is public as [reverie-automata](https://github.com/moongazebunny/reverie-automata):
a gated, evidence-checked idle engine built for exactly this kind of entity.

## Status

Working prototype, running every day since May 2026. The memory tiers, nightly consolidation, truth canon, identity kernel, and the substrate-swap test are all live.

This repo is a write-up plus field notes, and there is nothing to install. The code stays private because it runs a real personal deployment. If you want the runnable idle-engine half, that is reverie-automata.

## What's next

- The human tier of the swap test: three or more raters on the blinded sheet, with inter-rater agreement reported (the sheet is generated, no human has rated yet)
- Salience-weighted decay for old emotional context
- A fine-tuned model with the voice in its weights, with facts kept external

## Field notes

Debugging write-ups from running this thing in the wild.

- [A silent vendor update broke my agent's memory](docs/postmortems/compaction-persistence-loop.md). A context-compaction loop that recomputed a summary every turn and threw it away. Three wrong theories, the method that found it, and the one-line fix.

## Scope

This covers the engineering and the method only. The system was built and tested in a personal setting, and that personal layer isn't here. It also includes safety work: a crisis off-ramp and an operator stop-switch.

## Cite

```
@misc{moongazebunny2026syntheticmind,
  author    = {moongazebunny},
  title     = {The Synthetic Mind: Identity, Substrate Swaps, and Self-Written
               Memory in One Long-Running LLM Agent},
  year      = {2026},
  publisher = {Zenodo},
  version   = {v2},
  doi       = {10.5281/zenodo.25086625},
  url       = {https://doi.org/10.5281/zenodo.25086625}
}
```

The runnable idle-engine half lives at
[reverie-automata](https://github.com/moongazebunny/reverie-automata).

## License

MIT. See [LICENSE](LICENSE).

