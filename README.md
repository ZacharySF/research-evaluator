<!-- markdownlint-disable MD033 MD041 -->
<!-- The banner is drawn by art/ in github.com/ZacharySF/ZacharySF. -->
<p align="center">
  <picture><source media="(max-width: 600px)" srcset="docs/assets/banner-phone.svg"><img src="docs/assets/banner.svg" width="100%" alt="research-evaluator: whoever had the idea doesn't get to grade it. A map runs from an idea pool through a prior-art check to one candidate, then across to a fresh review, an auditor who checks the review, and a retrospective for the next round. Below, a dense field of green dots, hundreds of ideas, thins out as the ones that already exist are dropped, until one is left to be reviewed."></picture>
</p>

<p align="center">
  Ask an agent whether its own idea is any good, and it will say yes.<br>
  This gives the idea, and your rubric, to a reviewer that had no part in writing it and does its own search.<br>
  If it falls short, the loop works out why and tries something else.
</p>

<p align="center">
  <a href="#start"><b>Start</b></a> ·
  <a href="#how-a-round-goes">How a round goes</a> ·
  <a href="#what-the-answer-means">What the answer means</a> ·
  <a href="#a-look-around">A look around</a> ·
  <a href="#reference">Reference</a>
</p>

## What it is

A skill for coding agents, with five roles and a few small tools. You say what's being judged and how high the bar is. Then it either reviews one proposal, once, or keeps going: hundreds of ideas, a search for whether each already exists, one candidate built from what survives, and a review by someone who had nothing to do with it.

It never starts on its own. Installing it doesn't begin any research, approve anything or publish anything.

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/screenshots/setup.webp" width="100%" alt="The setup page: a topic, a goal and an audience to fill in, and beside them a summary of the bar to clear: Novelty 94, Impressiveness 94, Feasibility 80 and Evidence quality 80."><br><b>You set the bar.</b> Name what gets scored and how high it has to be. Add your own sections, or drop ours.</td>
    <td width="50%" valign="top"><img src="docs/screenshots/map.webp" width="100%" alt="Part of the research map: two areas, each with three tiles for the angles in it, marked closed, partial, active or unexplored."><br><b>It remembers.</b> Every angle that's been tried stays on the map, with the reason it was closed.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/screenshots/scores.webp" width="100%" alt="Score history: four lines over nine rounds against dashed thresholds at 94 and 80. By round 7 novelty and impressiveness clear theirs while feasibility falls to 62."><br><b>One miss is a miss.</b> Here round 7 clears novelty and impressiveness, and still fails on feasibility.</td>
    <td width="50%" valign="top"><img src="docs/screenshots/loop.webp" width="100%" alt="How the loop works: memory files, scouts, builder and evaluator in a line, then an auditor who checks the evaluator and a retrospective that updates the memory."><br><b>The reviewer is checked too.</b> An auditor goes over its evidence, and a retrospective fixes the process.</td>
  </tr>
</table>

<p align="center"><sub>The topic is made up, and so are the rounds and sources. The last three show <a href="examples/research-memory/">examples/research-memory</a>.</sub></p>

## Start

Put this folder where your agent looks for skills. If there's already a `research-evaluator` there, back it up first.

```sh
# this is Claude Code's folder; other agents have their own
git clone https://github.com/ZacharySF/research-evaluator.git ~/.claude/skills/research-evaluator
```

Then ask for one of these.

**One review:**

```text
Read the packaged agents/research-evaluator.md and apply my saved rubric.json to this proposal.
Use a fresh reviewer context with those complete instructions, independently inspect primary
sources, and return one custom-rubric JSON review. Do not implement, start a hidden loop, or
publish anything.
```

**The whole loop:**

```text
Read SKILL.md and follow its loop using my existing rubric and saved research folder: build each
new candidate from a large triaged idea pool, then independent review, audit, retrospective and a
pipeline improvement after every failed round. Preserve all original research and receipts. Use
the packaged roles in fresh contexts; do not select similarly named native roles. Keep every
configured section, hard constraint, and judging mode unchanged. Stop at my limits or when no
materially new evidence, mechanism, or viable pivot remains.
```

The loop opens a setup page in your browser first, so you can set the topic, the sections and the pass marks. That page, the idea pool, the map and the reports need Node.js 18 or newer. The roles are plain Markdown that your agent reads. Your agent also has to be able to search the web, or its reviews come back BLOCKED.

<br>

## How a round goes

**Cast wide.** Hundreds of ideas, from separate agents that each come at the subject from a different angle. Many start from a problem that real people have written about.

**Drop what exists.** Each idea gets its own search for anything like it. If it already exists, it's out.

**Build one.** The best of what's left go into one proposal, built around a single new step. Two agents who see only that step then try to prove somebody has already done it.

**Have it reviewed.** A fresh reviewer reads your rubric and the proposal, finds its own sources, and scores every section. It sees your pass marks, but it's never told what score the builder expects.

**Check the reviewer.** An auditor re-reads the evidence and looks for stale sources and drifting standards.

**Fix the process.** After every round, a retrospective writes down what was learned. After a miss, it also changes how the next round looks for ideas. It can't lower the bar.

<br>

## What the answer means

- **PASS.** Every section reached the mark you set, with evidence behind it, and none of your hard limits was broken. If you wrote a pass rule of your own, that's the one it uses.
- **REVISE.** Something fell short. The reviewer says what, and what to look into next.
- **BLOCKED.** The reviewer couldn't get at something it needed. It leaves the scores empty and says what was missing.

Scores are one reviewer's opinion from 1 to 100, not odds. A pass doesn't mean the idea is new, patentable, publishable or going to work, and whether to publish is still up to you.

<br>

## A look around

<details>
<summary><b>The roles.</b> Five sets of instructions, kept apart on purpose.</summary>

- [Packaged evaluator](agents/research-evaluator.md): reviews every configured rubric section and all hard constraints.
- [Packaged auditor](agents/validator-auditor.md): checks evaluator evidence, currency, consistency, and rubric drift.
- [Packaged retrospective](agents/research-retro.md): maintains memory, improves the idea pipeline after failures, and selects a better next batch without changing acceptance criteria.
- [Idea lens](agents/idea-lens.md): generates a schema-checked batch of ideas through one lens, anchored on verified audience gaps.
- [Prior-art triage](agents/prior-art-triage.md): finds the closest existing work for each idea (kill/near/clear), red-teams a carried step, and backtests its own recipe.
- [Builder-loop skill](SKILL.md) · [Example brief](examples/project-brief.md) · [Empty memory templates](templates/research-memory/) · [Fictional worked atlas](examples/research-memory/).

</details>

<details>
<summary><b>Your rubric.</b> Any sections you like, judged on potential or on measured results.</summary>

Start from the [example brief](examples/project-brief.md), then configure your actual topic, goal, audience, rubric sections, constraints, and mode. Existing `rubric.json` is the source of truth; template defaults never overwrite it.

The rubric contract is:

```text
{ topic, goal, audience, judge_mode: "potential" | "measured",
  sections: [{ name, threshold, requirements, scoring_guide }],
  hard_constraints, pass_rule, notes }
```

Sections are arbitrary, not fixed gates. The fresh template illustrates **Novelty ≥94**, **Impressiveness ≥94**, **Feasibility ≥80**, and **Evidence quality ≥80**. Add or rename sections and set thresholds through the actual rubric; synchronize the atlas from that saved configuration. By default every configured section and every hard constraint must pass. Preserve an explicitly configured alternative `pass_rule`; the atlas displays it without trying to interpret arbitrary rule text. All hard constraints remain binding.

- **Potential mode:** judge the supported potential of the proposed mechanism, not only what has been built. Missing a prototype alone is not a blocker. Distinguish feasibility arguments and planned measurements from observed results.
- **Measured mode:** require the actual measurements/evidence specified by the rubric. Do not turn a plan into a measured result or silently switch to potential mode.

</details>

<details>
<summary><b>The idea pipeline.</b> From hundreds of ideas to one, and the commands that keep count.</summary>

A new candidate is never one person's idea polished over and over. Each round builds a fresh pool, and the best ideas are combined only after each has survived a prior-art check:

```mermaid
flowchart LR
  G[Verified audience gaps<br/>pipeline.mjs gaps] --> L[Idea lenses<br/>hundreds of ideas]
  L --> P[pipeline.mjs check / pool]
  B[Backtest triage recipe<br/>on killed candidates] --> T
  P --> T[Per-idea prior-art triage<br/>kill / near / clear]
  T --> S[pipeline.mjs survivors]
  S --> C[Combine around one carried step]
  C --> R[Two-vocabulary red-team]
  R --> K[Deep kill-search ≤2 finalists<br/>+ ledgers, then package]
  K --> E[Evaluate → audit → retro]
  E -->|failed| I[Improve the pipeline:<br/>sources, lenses, templates, ledgers]
  I --> G
```

```sh
node tools/pipeline.mjs gaps --out research/gaps/candidates.jsonl --max-posts 50 <feed-url>...   # unverified candidate gap sentences
node tools/pipeline.mjs check research/ideas/round5-LENS.jsonl                                    # schema, malformed lines, duplicate ids
node tools/pipeline.mjs pool --dir research --batch 6                                             # dedupe, drop self-rated low, write triage/batch-NN.json
node tools/pipeline.mjs survivors --dir research                                                  # triage rows → triage/survivors.md (clear, then near)
```

The commands are deterministic bookkeeping. Language-model work (ideation, triage, red-teaming, review) is done by the packaged roles. Triage novelty values are predictions for calibration, never judge scores. Gap candidates are keyword matches that must be confirmed against the source page before use.

</details>

<details>
<summary><b>The setup page and the report.</b> Where things are saved, and the shape of a review.</summary>

Invoking the loop opens the browser setup page before any chat questions. With Node.js 18+ and no folder argument it uses an isolated temporary session and writes nothing into your project:

```sh
node tools/ui.mjs setup                      # prints {"url": ..., "dir": "<temp session>"}
node tools/ui.mjs wait --dir <returned-dir>  # Save → rubric.json in that session
```

Pass `--dir research/` (plus optional `--topic`/`--audience`) only for a project folder you have authorized; an existing `rubric.json` there loads for editing. The page shows where it saves. Chat setup is a fallback after a launch failure or on request.

```sh
node tools/ui.mjs report --dir research/
```

All entry points live under [`tools/`](tools/); there is no root-level shim. Setup saves `research/rubric.json`; reviews remain `research/evaluation-roundN.json`, and report renders `research/report.html`. Keep existing rubrics and receipts rather than replacing them with a different report schema. Setup supports arbitrary sections, requirements, scoring guides, thresholds, hard constraints, and potential/measured mode.

The native custom report shape remains:

```text
{ verdict, round,
  sections: [{ name, score, threshold, passed, why, lacking }],
  prior_art: [{ title, url, overlap, what_remains_new }],
  fact_checks: [{ claim, status, evidence }],
  grill: [{ question, recommendation }],
  loopy_receipt, next_research_action, summary }
```

A `BLOCKED` report retains every configured section with `score: null` and `passed: false`; never fill unknown scores with numeric placeholders. The report and atlas are different projections of saved research, not interchangeable review schemas.

</details>

<details>
<summary><b>Memory and the atlas.</b> What each file is for, and who may change it.</summary>

Authorize a project research directory, then copy empty memory templates **without replacing existing files**:

```sh
mkdir -p /path/to/project/research
cp -Ri templates/research-memory/. /path/to/project/research/
node tools/ui.mjs atlas --dir /path/to/project/research --check --no-open
```

Before real research, populate atlas metadata from the saved rubric: goal, audience/context, **all section names and thresholds**, judging mode, and constraint context. Empty areas, angles, and rounds are valid. Defaults are examples only. Record every scored section in each scored atlas round, use null/absent scores for blocked or discarded outcomes, and keep exact angle names synchronized with column 2 of `angle-map.md`.

| File | Purpose | Maintainer |
| --- | --- | --- |
| `rubric.json` | Actual rubric, mode, constraints, and acceptance rule | User owns criteria |
| `evaluation-roundN.json` | Verbatim custom evaluator report | Builder preserves receipt |
| `playbook.md` | Standing packet, permissions, method, next batch | Retrospective |
| `angle-map.md` | Closed/partial/active/open angles, evidence, leftovers, reopening | Retrospective |
| `lessons.md`, `calibration.md` | Scoped lessons and pre-review predictions versus actual scores | Retrospective |
| `validator-audits.md` | Source rechecks and permissioned repair recommendations | Auditor |
| `atlas-data.json` | Structured projection of memory and all configured score sections | Retrospective |
| `atlas.html` | Generated offline view, not review authority | `tools/ui.mjs atlas` |
| `gaps/` | Verified audience gap statements (authors, verbatim quotes, URLs) and unverified scraped candidates | Builder |
| `ideas/*.jsonl` | Idea pools, one file per lens, appended incrementally | Idea lenses |
| `triage/` | Pool batches, per-idea kill/near/clear rows, red-team receipts, `survivors.md` | Prior-art triage; `tools/pipeline.mjs` |

The [template schema guide](templates/research-memory/README.md) specifies the dynamic contract. `--check` checks schema/map consistency **before writing**, refuses missing/stale angle rows, and leaves previous HTML untouched on failure. It does not establish research truth. Rendering performs no research, agent invocation, source browsing, runtime directory scan, watching, or automatic rescore. Refresh explicitly after authorized changes.

“Best” is the highest total across comparable scored sections, **display only**, never another gate or a pass. Do not compare totals across different section sets, thresholds, rubrics, audiences, modes, or constraints as if they were a controlled improvement trend. An open angle is unsearched, not an established gap; closing one candidate does not solve a field. Scout estimates never become evaluator scores. A critical audit preserves the original receipt but invalidates reliance pending a fresh review under unchanged criteria.

Try the clearly fictional example without running research:

```sh
node tools/ui.mjs atlas --dir examples/research-memory --check --no-open
```

Its 12 angles and nine rounds include four statuses, an unscored BLOCKED round, two builder discards, and a candidate scoring above the first two thresholds but **failing Feasibility**. No fixture round passes. All source labels are fictional and intentionally have no links; no real evidence or independence is claimed.

</details>

<details>
<summary><b>The live map.</b> Watch the map fill in while the loop runs.</summary>

```sh
node tools/ui.mjs atlas --dir /path/to/project/research --live   # prints {"url": ...}; runs until stopped
```

A read-only viewer on 127.0.0.1. It opens paused (also before any checkpoint exists); turn on **Live map updates** to refresh every two seconds as the loop publishes checkpoints to `atlas-data.json` and `angle-map.md`, and turn it off to freeze the view for reference. Scroll and open sections are kept. Only valid checkpoints whose map rows match are shown; partial or mismatched writes keep the last valid map. It shows what the research has recorded, not every search in progress.

</details>

<details>
<summary><b>Keeping the roles honest.</b> What none of them may touch.</summary>

Keep the skill repository together, including `agents/`, `tools/`, and `templates/`. Back up the **original installed skill directory** and the original native `research-evaluator` definition before an explicitly authorized installation cutover. Preserve original project research folders, saved loops, `rubric.json`, and `evaluation-roundN.json` receipts; do not overwrite them with templates or synthetic examples. Backups are an installation policy, not a runtime scan or automatic discovery of other projects.

The packaged `agents/*.md` definitions are authoritative **for this skill**. Supply each complete packaged instruction body to a fresh generic subagent context, rather than selecting a similarly named global role. Other installed agents with the same names (for example project-specific `meta-evaluator`, `validator-auditor` or `research-retro` agents) may have incompatible instructions: do not overwrite them, invoke them by name as substitutes, or edit them.

The auditor has no installation/global write authority. An evaluator repair needs explicit permission and an exact project-local writable definition path; otherwise return a recommendation. The retrospective writes only authorized project memory. Neither role may change criteria, constraints, historical scores, or verdicts.

This source tree does not itself perform installation. Follow your host's skill discovery/reload instructions after a backed-up, authorized cutover. To use the prompts without native discovery, ask the assistant to read [SKILL.md](SKILL.md) and the packaged role files explicitly. Node.js is needed for the tools under `tools/`: the setup page, the idea pool, the atlas and the reports.

</details>

<details>
<summary><b>Running it without separate agents.</b> It works, but say so: that isn't an independent review.</summary>

The builder researches and revises; the evaluator challenges the proposal without building it. Without independent contexts/tools, disclose sequential mode and its limitations, not independent approval. Stagnation is not a pass, and there is no invented default round limit.

</details>

<br>

## Reference

[`SKILL.md`](SKILL.md) is the whole procedure. The [evaluator scenarios](evals/) and their results were recorded against an earlier version with two fixed gates; [their README](evals/README.md) says how to read them now.

<details>
<summary><b>Develop</b></summary>

```sh
npx --yes markdownlint-cli2@0.24.0 '**/*.md'
node --test 'tools/test/*.test.mjs'
```

These use Node.js 24. They check the tools and the Markdown. They don't check how good the research is.

</details>

[MIT](LICENSE), copyright 2026 ZacharySF.
