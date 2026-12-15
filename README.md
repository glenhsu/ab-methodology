# A/B Methodology

**English** | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md)

![A/B methodology — skill-tree path comparison (original path vs simplified path)](assets/cover.jpg)

This skill gives AI agents a measured, evidence-gated way to change their own skills, SOPs and memory structures: run a baseline, have a second model propose the change, gate the implementation with an automated validator, then let a third, independent model audit the diff item-by-item — so nothing enters the knowledge base on gut feeling, and the executor's blind spots get caught by someone who is not the executor.

## The Problem

When the same agent proposes, implements and reviews its own changes, two failure modes keep recurring:

- **Over-pruning** — conclusions survive the rewrite, but the executable knowledge around them (workarounds, pairings, state facts, boundaries) evaporates. Measured: the same validator model found 6 real omissions in one tree's rewrite and zero in another's — the difference was executor discipline, not model quality
- **Self-approval** — "feels effective" gets written back into the library with no control group, and the library slowly fills with rules nobody can prove work

[Harness²](https://arxiv.org/pdf/2610.14224) (Propose–Probe–Compose) solves this for agent harnesses. This skill ports the same discipline to any skill / SOP / memory-structure change, with a seven-step pipeline where every step produces an artifact you can point at.

## How It Works

```
A-round baseline → Propose → B-round implement → Gate → Cross-validate → Triage → Deliver & close
   (measure)       (model 2)     (executor)      (exit 0)  (model 3)     (3-way)    (honest table)
```

| Step | Who | Deliverable | Guard |
|---|---|---|---|
| 1 Baseline | executor | measured metrics (query cost, coverage, gate result) | read-only, zero risk |
| 2 Propose | model 2 | structured JSON plan | humans only do acceptance |
| 3 Implement | executor | patched files | keep source pointers; verbatim moves preferred |
| 4 Gate | validator script | exit 0 | write a small one on the spot if missing |
| 5 Cross-validate | model 3 | JSON ledger (src/where/status/ok/note) | pairwise independent of proposer & executor |
| 6 Triage | executor | fixes / rejections with reasons | exactly 3 buckets; quote spec text verbatim |
| 7 Deliver | executor | A/B table incl. honest regressions | lessons written back to nodes/skills |

## What It Measured (growing list)

- windows-disk-cleanup v2.0.0→v2.1.0: model-proposed coverage audit, 56%→99% coverage, 12GB+ newly cleanable — all verified before release
- Memory tree, discretionary-distillation variant: worst query cost -52%, but the ledger caught **6 real omissions** (workarounds, config pairings, state facts lost in "distillation")
- Memory tree, verbatim-move variant: worst query cost -55%, machine coverage assertion 1:1, ledger **64 items, zero disputes, empty lost-list**
- Cost: ~35 minutes end-to-end per run, including two LLM calls and human triage

Full evidence snapshots live in [`references/`](references/) (proposer plans, validator ledgers, both A/B reports).

## Install

Copy the skill directory into your agent's skills directory (Hermes: `~/.hermes/skills/`). Use `SKILL.md` (Chinese) or `SKILL.en.md` (English). The proposer/validator calls go through any OpenAI-compatible endpoint — swap in your own model chain; the seven rules are endpoint-agnostic.

## Principles

- **Three-way independence**: proposer ≠ executor ≠ validator — reviewing yourself is not validation
- **Baselines are measured, never estimated** — an estimated baseline poisons everything downstream
- **Conservative pruning**: deleting one executable fact costs more than keeping one extra line
- **Honest tables**: B-round regressions get listed too — all-green reports are not credible

## License

MIT © glenhsu
