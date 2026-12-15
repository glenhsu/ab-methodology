---
name: ab-methodology
description: A/B methodology: measured before/after comparison + independent third-model cross-validation for skill/SOP/memory changes — guards against single-executor over-pruning.
version: 1.0.0
author: glenhsu
license: MIT
metadata:
  hermes:
    tags: [methodology, quality-gate, ab-testing, cross-validation]
    related_skills: [memory-tree, verification-before-completion, hermes-tool-quirks]
---

# A/B Methodology (Harness² process)

Changing important assets (skills / SOPs / memory nodes / workflows) never runs on feel: measure a baseline before, have another model propose, gate the implementation with an automated validator, then dispatch an **independent third party for item-by-item reconciliation** — data before anything enters the library.

## When to Use

- Before/after verification of major changes (splits, refactors, slimming) to important skills / SOPs / memory nodes
- When the owner asks "did this actually help" — answer with an A/B measurement, not impressions
- Verifying that a new tool / new process is *actually* better
- One-off small fixes, or subjective changes that can't be quantified → **don't** (cost > benefit)

## Process (seven steps, each with a deliverable)

1. **A-round baseline**: define measurable metrics (query read cost / coverage / line count / precision / pass count), run against the current state and record — read-only, zero risk. Use an existing validator when there is one (e.g. `git -C ~/memory-tree show origin/main:scripts/check_memory_tree.py`)
2. **Propose**: package current data + full file texts + spec requirements into a prompt, hand to a model, get a structured JSON plan back. Humans only do acceptance
3. **B-round implementation**: land it per plan + executor judgment (may go more aggressive than the proposal); every step patch/write_file, keep source-of-truth pointers
4. **Gate (validator)**: run the automated checks, exit 0 or it didn't pass. No validator for this asset? Write a small one on the spot (broken links / orphans / thresholds / duplicates)
5. **Cross-validation (third-party ledger)**: the **independent third party** = not the proposer, not the executor (reviewing yourself = invalid). Output a JSON ledger reconciling item by item (src / where / status: keep|distilled|deleted / ok / note)
6. **Review & classify**: manually re-check every ok=false, classifying into exactly three buckets: **real problem → fix** / **reasonable trade-off → reject, no fix (record the reason)** / **verifier misjudgment → reject (record the misjudgment pattern; next time the ledger prompt quotes the spec text verbatim)**
7. **Deliver + close the loop**: A/B comparison table (honest — list small regressions too) + remaining decision points reported to the owner; new lessons written back to nodes / skills

## Verbatim-move + coverage assertion (strongly recommended)

When a change moves content between files, don't retype or summarize — move text verbatim, then assert coverage mechanically: every content line of the old file appears exactly once across the new file set (Counter equality; missing = block). This single check is the difference between a zero-dispute ledger and six real omissions: measured same-day — the tree implemented with verbatim moves + coverage assertion got a 64-item ledger with zero disputes and an empty lost-list, while a sibling tree implemented with discretionary distillation drew 13 disputes and 6 real omissions from the same validator model. For unchanged files, verify by hash and audit only the diff (halves the ledger prompt).

## Proposer model call spec

> The concrete endpoint below is **our local infra** (a local throttling proxy on port 8899). Swap in your own OpenAI-compatible endpoint and model chain; the rules themselves are general.

- Model names **must carry the org prefix**: `z-ai/glm-5.3-flash`, `moonshotai/kimi-k3.1-pro`, `minimaxai/minimax-m3.1-flash` (bare names 404)
- **Thinking models must have reasoning capped**: `"reasoning_effort": "low"` — without it the budget goes entirely to reasoning, content comes back empty with finish=length (measured: 232s wasted → 20.8s delivered on glm; same on minimax)
- glm params: max_tokens 12000+, temp 0.5–0.6; when the prompt contains quote characters **write it to a file and read it back**, never inline an f-string (recurring SyntaxError)
- Fallback chain: Gemini API → kimi-k3.1-pro (502/503 overload — back off 45–60s and retry) → minimax-m3.1-flash
- Never print key values after reading them

## Cross-validation spec

- The ledger prompt must include: full before-texts + all after-files + **the spec text verbatim** (prevents verifier misjudgment — memory-tree example: quoting "index section (only when child files exist)" kills all "missing index section" false positives)
- Require a JSON ledger, item-by-item, with a stated reason for every deleted entry
- **Verifiers misjudge**: a FAIL verdict is not wholesale acceptance — triage item-by-item into the three buckets before touching anything (memory-tree example: 13 disputed → 6 real / 7 reasonable / 1 misjudgment + 5 false positives)

## Measured record (evidence, back-traceable)

- 【2026-12-15】First run, windows-disk-cleanup v2.0.0→v2.1.0: glm single-shot proposal, coverage 56%→99%, >1GB black boxes 4→0, 12GB+ newly cleanable — all verified into the release
- 【2026-12-15】Second run, memory tree A: mem-env.md 7755B→609B (-92%), worst query 11409B→5409B (-52%), validator 5 FAIL→PASS; cross-validation (kimi, 39 items) caught 6 real omissions — **a single executor over-distills; third-party reconciliation is a necessary gate**
- 【2026-12-15】Third run, memory tree B (verbatim-move variant): 4 families split 19→28 files, worst query -55%, machine coverage assertion 1:1; cross-validation (kimi, 64 items) — **zero disputes, empty lost-list**. Same validator model, opposite outcome: the executor's method, not the model, decides ledger quality
- 【measured】Cost: ~35 minutes end-to-end (2 LLM calls + validator + human triage) — worth spending on important changes

## Pitfalls

- An executor re-checking its own work = cross-validation is void — proposer, executor, validator must be pairwise independent
- A baseline that isn't measured (estimates instead) = everything after is wasted — coverage / cost / line counts are always run on the spot
- Without third-party gating, distillation drifts conservative (deleting one executable fact costs more than keeping one extra line)
- Honest tables: list B-round regressions too (memory-tree example: +103B iron-rule cost on one query) — all-green reports are not credible
