<h1 align="center">How to Get Rejected Before You Submit</h1>

<p align="center">
  <strong>A Ralphthon @ ICML submission (Track 2)</strong> · formerly <em>ICML SAIL with Ralph</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React%2018%20%C2%B7%20TypeScript%206%20%C2%B7%20Vite%208-C15F3C?style=flat" alt="React 18, TypeScript 6, Vite 8" />
  <img src="https://img.shields.io/badge/Tailwind%203%20%C2%B7%20Recoil%20%C2%B7%20TanStack%20Query-C15F3C?style=flat" alt="Tailwind 3, Recoil, TanStack Query" />
  <img src="https://img.shields.io/badge/adapter-FastAPI%20%C2%B7%20Python%203.12-4493F8?style=flat" alt="FastAPI adapter on Python 3.12" />
  <img src="https://img.shields.io/badge/heads-Claude%20reviewers%20%2B%20VESSL%20Qwen3--8B%20LoRA-4493F8?style=flat" alt="Claude reviewer heads and a VESSL Qwen3-8B LoRA meta-review head" />
  <img src="https://img.shields.io/badge/Ralphthon%20ICML-Track%202-08C?style=flat" alt="Ralphthon ICML hackathon, Track 2" />
</p>

<p align="center">
  <strong>SAIL simulates ICML peer review while you still have time to revise.</strong><br/>
  Give three reviewers a draft. Respond to their objections, choose which edits to make,<br/>
  and read the simulated area chair’s meta-review and decision. Then send the revision to a fresh panel<br/>
  to see whether the same questions come up again.
</p>

<h3 align="center"><a href="docs/how-to-get-rejected-before-you-submit.pdf"><ins>Paper (PDF)</ins></a> · <a href="#paper-and-results">Results</a> · <a href="#openreview-corpus">Data</a> · <a href="#getting-started">Getting started</a> · <a href="#walkthrough-one-paper-three-cycles">Walkthrough</a> · <a href="sail-spec/00-INDEX.md">Rebuild spec</a> · <a href="sail-spec/assets/review-agent.md">Frozen review agent</a></h3>

<p align="center">
  <img src="docs/screenshots/04_reviews_arrived.png" alt="Cycle 1 of a paper: three reviewer cards with 4/10, 5/10 and 4/10 ratings, structured review comments tagged MAJOR, QUESTION and MINOR, and the manuscript rendered in serif on the right" width="960" />
</p>

## Paper and results

[**How to Get Rejected Before You Submit** (PDF)](docs/how-to-get-rejected-before-you-submit.pdf) · Team SAIL · Revised December 2026

### How we simulated ICML peer review

Suppose a reviewer asks for a baseline that is already in your results table. With SAIL, you can point it out in your rebuttal or revise the draft and see whether a fresh reviewer finds it.

- **Reviewer training.** We fine-tuned a model to write ICML-style reviews. Our [initial reviewer dataset](sail-spec/ops/81-vessl-serving.md#L107-L114) paired accepted papers from **ICML 2025 and ICLR 2024–2025** with human reviews. A [second run](sail-spec/training/85-gpu-plan.md#L27-L34) added 3,500 pairs from rejected papers and removed years from the prompts. Both candidates missed our deployment criteria (paper §2 and Appendix B).
- **Live reviewers.** [Three Claude agents](serve/sail_adapter.py#L597-L650) read the draft in parallel. The [ICML reviewer prompt](serve/sail_adapter.py#L310-L329) assigns each a focus on novelty, experimental rigor or clarity. Each uses SAIL’s own 1–10 rating scale.
- **Area chair.** We trained three rank-32 Qwen3-8B LoRA adapters to work with existing reviews. The v1 judge reads reviews alone, v2 can also read the discussion, and v2.1 generates a length-conditioned meta-review. The project’s review–meta-review pairs came from ICLR and UAI.

### What the judge got right

**Why evaluate on ICLR?** All 9,598 ICML papers in our export were accepted. To test whether the judge could distinguish acceptances from rejections, we used archived human reviews and **3,767 ICLR 2023 decisions**. The table measures agreement with those decisions. We could not verify whether the [training files](#how-we-checked-the-split) included any of these papers.

| Method | All 3,767 | Borderline 1,840 | Other 1,927 |
| --- | ---: | ---: | ---: |
| Mean rating ≥ 5.5 | 84.7% | 69.7% | 99.0% |
| Tuned mean rating ≥ 6.0 | 89.6% | 79.7% | 99.0% |
| SAIL v1, reviews only | **89.8%** | **80.1%** | 99.0% |
| SAIL v2.1, with discussion | 89.1% | 78.8% | 98.9% |

On borderline papers (mean rating 5–6.5 inclusive), v1 gained 191 correct decisions over the 5.5 rule. Moving the cutoff to 6.0 gained 185. For each of five folds, we chose the cutoff on the other four. Every fold selected 6.0. Across all papers, v1 matched **3,381** decisions, the tuned rule **3,375**, and v2.1 **3,356**. ROC AUC was 0.965 for both scorers and 0.963 for the continuous mean rating. Training and inputs differ between versions, so the accuracy gap cannot isolate the effect of discussion (paper §9, Table 5).

### What happens when every rating ties?

In a separate experiment, we trained two TF–IDF logistic classifiers on earlier ICLR years. Among 1,770 borderline papers in 2023, we formed **16,132 accepted–rejected pairs**. Both papers in each pair had the same complete set of ratings, including repeated scores. Ranking the accepted paper higher earned one point, with half credit for ties.

| Input or rule | Concordance |
| --- | ---: |
| Title and abstract | 57.74% |
| Presence of an HTTP(S) URL in the abstract | 56.82% |
| Title and abstract with URLs removed at test time | 52.75% |
| Review prose alone | 52.21% |

Review prose led in unrestricted comparisons each year. Matching ratings reversed the ordering in four of five years. The URL check was exploratory. We cannot date the links, so the results do not show that adding a link improves acceptance chances (paper §§5–7).

### OpenReview corpus

We collected **47,209 submissions** and **677,118 review-thread notes** through the [OpenReview](https://openreview.net/) API on 9 July 2026. The export covers ICLR 2018–2026, ICML 2025–2026, NeurIPS 2023–2025 and UAI 2024. In the project export `icml_ac_feedback.csv`, we counted distinct `forum_id` values for submissions and distinct `note_id` values for notes. Each note has one `note_type` (paper §4).

| Note type | Distinct notes |
| --- | ---: |
| Discussion comments (`comment`) | 318,029 |
| Official reviews (`official_review`) | 182,328 |
| Author rebuttals (`rebuttal`) | 118,232 |
| Decisions (`decision`) | 33,456 |
| Meta-reviews (`meta_review`) | 25,073 |
| **Total** | **677,118** |

The July report separately described **24,673 ICLR and UAI review–meta-review pairs**. One pair can combine several reviews with a single meta-review. Neither the raw note count nor the pair count establishes how many examples a specific checkpoint saw. The raw export is excluded from this repository.

### How we checked the split

- **Source table.** The `suggested_split` field in `train_pairs.csv` proposes a partition by venue and year. For ICLR it assigns 2026 to test, 2025 to validation and earlier years to training. This rule labels all 3,792 ICLR 2023 submissions as `train`, including the 3,767 papers with saved predictions.
- **Archived judges.** The training script reads `train.jsonl`. The v1 evaluation example uses `test_2023.jsonl`. We lack the final list of training IDs for each checkpoint. The proposed labels and separate filenames can establish neither overlap nor a clean holdout (paper §9).
- **Text classifiers.** For each evaluation year from 2019 through 2023, we fit vocabularies and classifiers using only earlier ICLR records. We excluded training rows matching a test forum ID, normalized title or nonempty normalized abstract. For 2023 this left 9,742 training papers and 3,792 evaluation papers (paper §4, Table 1).

---

## Features

<table>
<tr>
<td width="50%" valign="middle">

### Reviews first, score last

On submission, three reviewers each return a summary and a rating on SAIL’s 1–10 scale. Live mode adds a full review with soundness, presentation, contribution and confidence ratings. The selection score appears only when the area chair writes the meta-review.

</td>
<td width="50%">
  <img src="docs/screenshots/03_agent_working_live.png" alt="The submit form with a pasted manuscript and a live card streaming Reviewer 1 is reading the manuscript (novelty focus)" width="100%" />
</td>
</tr>
<tr>
<td width="50%" valign="middle">

### A rebuttal thread, not a chat log

Comments are structured issues (`major`, `minor`, `question`) with a section label and the reviewer who raised them. Reply to one and that reviewer follows up. The author's message and each reviewer's answer stay in one thread the Area Chair reads in full at finalize.

</td>
<td width="50%">
  <img src="docs/screenshots/06_rebuttal.png" alt="The author's rebuttal message in the thread followed by Reviewer 1 and Reviewer 2 follow-ups" width="100%" />
</td>
</tr>
<tr>
<td width="50%" valign="middle">

### Hunk-level AI revision

`Draft revision` asks the agent for before/after hunks, each with a rationale and the comment it addresses. Allow or deny hunk by hunk; hover one to see it in the manuscript. Your decisions are logged into the thread as rebuttal text, so the AC sees what you accepted and what you refused.

</td>
<td width="50%">
  <img src="docs/screenshots/07_revision_hunks.png" alt="AI revision draft with three before/after hunks, each with Allow and Deny buttons and a rationale naming the reviewer comment it addresses" width="100%" />
</td>
</tr>
<tr>
<td width="50%" valign="middle">

### The revised draft rides on your next message

`Apply decisions` rewrites the manuscript with the allowed hunks. The manuscript pane switches to *Revised draft*, the applied hunks are marked, and the revision note is pre-filled in the composer as an attachment to your next message. Direct manuscript edits from the pencil icon are supported too.

</td>
<td width="50%">
  <img src="docs/screenshots/08_hunks_applied.png" alt="All three hunks marked ALLOWED, the manuscript pane labelled REVISED DRAFT, and the composer holding the attached revised draft note" width="100%" />
</td>
</tr>
<tr>
<td width="50%" valign="middle">

### Finalize: meta-review, score, decision, and why not higher

Only now does the AC meta-review appear, and with it the selection score against the `select ≥ 88` threshold, a predicted tier, a feature attribution panel (hover a row to highlight the evidence sentences in the manuscript), and a deficiency report that names the feature that held the score back and what to do about it next cycle.

</td>
<td width="50%">
  <img src="docs/screenshots/09_meta_review.png" alt="Cycle 1 finalized: selection score 63/100, predicted tier poster, four feature attributions, and a Why not higher panel pointing at ablation completeness with a path to 78 (spotlight)" width="100%" />
</td>
</tr>
<tr>
<td width="50%" valign="middle">

### Resubmit and the cycle starts fresh

A rejected paper can be resubmitted as cycle 2 with the revised draft as its manuscript. New reviewers, an empty thread, previous cycles read-only and pinned as chips (`C1 63`, `C2 79`, `C3 91`) in the header. Accepted papers can still resubmit to push for the best-paper band.

</td>
<td width="50%">
  <img src="docs/screenshots/12_accepted.png" alt="Cycle 3 accepted with a 91/100 score, tier oral, positive attributions on every feature, and the path to 95 (notable-top-5%)" width="100%" />
</td>
</tr>
<tr>
<td width="50%" valign="middle">

### Analysis grounded in 47,209 real submissions

The Analysis tab draws the score bottleneck (backbone activations → scalar score → review, synthesis and decision heads) and places every cycle of your paper on a histogram of ICLR, ICML, NeurIPS and UAI submissions from 2018–2026, with measured tier medians: reject 25, poster 43, spotlight 59, oral 71.8, notable-top-5% 86.7.

</td>
<td width="50%">
  <img src="docs/screenshots/13_analysis_top.png" alt="The analysis page: a three-head bottleneck readout with the score 91 at block 8, and the corpus histogram with the paper's C1, C2 and C3 scores plotted along the tier lines" width="100%" />
</td>
</tr>
<tr>
<td width="50%" valign="middle">

### Paper-tone light and dark themes

The UI is a pixel-faithful web port of the MIT-licensed Open Science Desktop: serif manuscript rendering, warm paper surfaces in light mode, graphite in dark mode, `⌘B` to collapse the sidebar, and a submission history with status dots and the latest score.

</td>
<td width="50%">
  <img src="docs/screenshots/16_dark_review.png" alt="The same review loop in dark mode: cycle 2 finalized at 79/100 with the attribution and deficiency panels" width="100%" />
</td>
</tr>
</table>

**Also included**

- **`serve/sail_adapter.py`**: the single-file FastAPI backend (contract v2, cycle model). With `ANTHROPIC_API_KEY` it runs three parallel Claude reviewer agents, a reviewer-reply agent, a VESSL-served Qwen3-8B LoRA meta-review and score head, a Claude attribution head and a Claude revision agent. Without a key every head degrades independently to a deterministic fallback, so the whole loop still runs end to end.
- **A complete mock mode in the browser**: leave `VITE_RALPH_API_URL` unset and the loop runs deterministically (cycle scores 63 → 79 → 91 → 96), streams step events, and persists every paper including uploaded PDF blobs to IndexedDB.
- **`sail-spec/`**: a self-contained rebuild specification with verbatim source for every front-end module, the backend contract, GCE and VESSL runbooks, the GPU training plan, golden transcripts from a live run, and the hackathon Track 2 protocol.
- **Terminal review skill**: `sail-spec/assets/review_paper.py` runs one paper through the same backend path as the web app and renders the official Track 2 review template; `hackathon_score.py` ranks a folder of papers; `agent_review_submit.py` is the Track 1 submission harness.
- **Data-driven recency calibration**: a 1,872-term topic-maturity table measured from the corpus (2018–20 versus 2024–26 submission shares) flags dead-topic inflation. No agent judgment is used for this, only measured frequencies.

---

## Walkthrough: one paper, three cycles

The screenshots below are the mock loop as captured on 12 July 2026. Values are deterministic in mock mode; live mode returns different numbers with the same structure.

<table>
<tr>
<td width="50%">
  <img src="docs/screenshots/01_submit_page.png" alt="The empty submit page: Get selected, faster. Title, manuscript textarea, Attach PDF, and a previous submission listed below" width="100%" />
  <p><sub><strong>1 · Submit.</strong> Title plus pasted text, or a PDF. Previous submissions sit underneath with their cycle, status and latest score.</sub></p>
</td>
<td width="50%">
  <img src="docs/screenshots/02_submit_filled.png" alt="The submit form filled with the title Uncertainty-Aware Curricula for Long-Horizon Agent Training and its abstract" width="100%" />
  <p><sub><strong>2 · A real abstract.</strong> Placeholder text gets rating 1 and zero hunks by design; a short but genuine abstract is reviewable.</sub></p>
</td>
</tr>
<tr>
<td width="50%">
  <img src="docs/screenshots/03_agent_working_live.png" alt="Reviewers reading the paper with live step events" width="100%" />
  <p><sub><strong>3 · Three reviewers read.</strong> Step events stream while the reviewers work; in live mode the adapter also streams the model's summarized thinking.</sub></p>
</td>
<td width="50%">
  <img src="docs/screenshots/05_review_detail.png" alt="Cycle 1 review comments: MAJOR on method, QUESTION, MAJOR on experiments and related work, MINOR on figures and writing" width="100%" />
  <p><sub><strong>4 · Structured comments.</strong> Each issue carries severity, section and reviewer. Hit Reply on one to answer that reviewer directly.</sub></p>
</td>
</tr>
<tr>
<td width="50%">
  <img src="docs/screenshots/06_rebuttal.png" alt="Author rebuttal and reviewer follow-ups" width="100%" />
  <p><sub><strong>5 · Rebut.</strong> The author promises a head-only ablation and multi-seed tables; both reviewers acknowledge and say they will weigh it in their justification.</sub></p>
</td>
<td width="50%">
  <img src="docs/screenshots/07_revision_hunks.png" alt="AI revision hunks with allow and deny" width="100%" />
  <p><sub><strong>6 · Draft a revision.</strong> Hunks scope the claims and tie them to the reviewers' rigor concerns. Allow or deny each one.</sub></p>
</td>
</tr>
<tr>
<td width="50%">
  <img src="docs/screenshots/08_hunks_applied.png" alt="Hunks applied and revised draft attached" width="100%" />
  <p><sub><strong>7 · Apply.</strong> The revised draft replaces the manuscript pane and attaches to the next message; the allow/deny log becomes rebuttal text.</sub></p>
</td>
<td width="50%">
  <img src="docs/screenshots/09_meta_review.png" alt="Meta-review with score 63, poster tier, attribution and deficiency panels, and a Resubmit as cycle 2 button" width="100%" />
  <p><sub><strong>8 · Finalize.</strong> Meta-review, 63/100, tier poster, four attributions, and the path to 78 (spotlight) via ablation completeness. Rejected this cycle.</sub></p>
</td>
</tr>
<tr>
<td width="50%">
  <img src="docs/screenshots/11_cycle2_fresh_reviews.png" alt="Cycle 2 with fresh reviews, C1 63 pinned in the header and the manuscript pane showing C2" width="100%" />
  <p><sub><strong>9 · Cycle 2.</strong> Fresh reviews on the revised manuscript, an empty thread, and cycle 1 pinned read-only as <code>C1 63</code>.</sub></p>
</td>
<td width="50%">
  <img src="docs/screenshots/12_accepted.png" alt="Cycle 3 accepted at 91 with tier oral" width="100%" />
  <p><sub><strong>10 · Accepted.</strong> By cycle 3 the second demo paper clears the 88 threshold at 91 (oral). The deficiency panel now points at the 95 best-paper band.</sub></p>
</td>
</tr>
<tr>
<td width="50%">
  <img src="docs/screenshots/13_analysis_top.png" alt="Analysis view with the bottleneck diagram and corpus histogram" width="100%" />
  <p><sub><strong>11 · Analysis.</strong> Where the paper sits among 47,209 real submissions, cycle by cycle, with the three heads that read the scalar score.</sub></p>
</td>
<td width="50%">
  <img src="docs/screenshots/15_settings.png" alt="Settings: Review API URL with Connect, model selector, pipeline stages S1 to S6, and the data card showing browser (mock data)" width="100%" />
  <p><sub><strong>12 · Settings.</strong> Point the workbench at an adapter, pick the reviewer model, and see the pipeline stages. Data stays local-first.</sub></p>
</td>
</tr>
<tr>
<td width="50%">
  <img src="docs/screenshots/16_dark_review.png" alt="Dark mode review loop" width="100%" />
  <p><sub><strong>13 · Dark mode, review.</strong></sub></p>
</td>
<td width="50%">
  <img src="docs/screenshots/17_dark_analysis.png" alt="Dark mode analysis view" width="100%" />
  <p><sub><strong>14 · Dark mode, analysis.</strong></sub></p>
</td>
</tr>
</table>

---

## How it works

```text
Browser (Vite + React 18, Recoil UI state, TanStack Query server state)
   │  src/api/reviewLoop.ts — the single type contract, shared by mock and live
   ├── VITE_RALPH_API_URL unset ──▶ mock loop in the same file ──▶ IndexedDB (papers + PDF blobs)
   └── VITE_RALPH_API_URL set ────▶ serve/sail_adapter.py (FastAPI, :8100 locally)
                                       ├─ review head ........ 3 parallel Claude reviewers, then ICML-length expansion
                                       ├─ reply head ......... Claude, grounded in that reviewer's own review + thread
                                       ├─ score head ......... VESSL Qwen3-8B (frozen backbone + regression head)  /score
                                       ├─ meta-review head ... VESSL Qwen3-8B LoRA v21                             /meta-review
                                       ├─ attribution head ... Claude, verbatim evidence sentences
                                       ├─ revision agent ..... Claude, grounded hunks only
                                       ├─ recency table ...... topic_maturity.json (1,872 terms, corpus-measured)
                                       └─ state .............. SAIL_STATE_PATH (sail_state.json)
```

1. **Submit** (`POST /api/loop/papers`, multipart `title` + `text` or PDF `file`). PDFs are text-extracted server-side with PyMuPDF. Cycle 1 opens with three reviews; the UI polls the job at `/api/loop/jobs/{id}` every 700 ms and renders the step events.
2. **Discuss.** `reply` adds an author message, optionally targeted at one comment, and returns reviewer follow-ups. `revision-draft` and `revision-apply` produce and apply hunks; `manuscript` accepts direct edits without posting to the thread.
3. **Finalize.** The AC meta-review is written from the reviews plus the whole discussion. The score comes from the trained `/score` head by default, or, with `SAIL_SCORE_HEAD=0`, from the calibrated `p_accept` path (`round(100 · p^0.25)`, anchored to the visible ratings). Decision (`accept` when `score ≥ 88`), tier, attributions and the deficiency report come back together.
4. **Resubmit** starts cycle N+1 on the revised manuscript with fresh reviews and an empty thread. Status moves between `in_discussion` and `decided`.

<details>
<summary><strong>HTTP contract (v2-cycles)</strong></summary>

| Method and path | Role |
| --- | --- |
| `POST /api/loop/papers` (multipart `title`, `text?`, `file?`) | Submit; generates three reviews. `?mode=async` returns `{jobId}`. |
| `GET /api/loop/papers`, `GET /api/loop/papers/{id}` | List, or one paper's full state. |
| `DELETE /api/loop/papers/{id}` | Delete a submission. |
| `POST …/{id}/reply` `{text, replyTo?}` | Author rebuttal message; targeted reviewer follows up. |
| `POST …/{id}/revision-draft` | AI drafts before/after hunks with rationales. |
| `POST …/{id}/revision-apply` `{decisions: {hunkId: bool}}` | Applies allowed hunks into `draftManuscript` and posts the log as rebuttal text. |
| `POST …/{id}/manuscript` `{text, note?}` | Direct manuscript edit (no thread message). |
| `DELETE …/{id}/draft` | Discard the pending draft. |
| `POST …/{id}/finalize` | AC meta-review + score + decision + deficiency (+ `decisionPost`). |
| `POST …/{id}/resubmit` | Fresh cycle from the revised manuscript. |
| `POST …/{id}/jobs` `{op, payload}` → `GET /api/loop/jobs/{jobId}` | Async job start and polling (`reply`, `revision-draft`, `finalize`, `resubmit`). |
| `GET /healthz` | `{status, papers, live, vessl, contract: "v2-cycles"}`. |

Invariants that hold in both modes: score, decision and deficiency exist only after finalize; reviewers are `Reviewer 1..3`; a placeholder manuscript yields zero hunks; resubmitted cycles never quote the previous thread.

</details>

<details>
<summary><strong>Why the review agent is built this way (measured, not vibed)</strong></summary>

The frozen Track 2 artifact, [`review-agent.md`](sail-spec/assets/review-agent.md), records the evidence behind each design decision. These are the team's own measurements; nothing in this repo re-verifies them.

| Design decision | Evidence behind it |
| --- | --- |
| A trained score head ranks; reviews carry the signal | Leave-one-out: removing one review moves the decision margin by ±12, editing the abstract moves it by ±0.4. |
| Corpus-measured recency calibration, agent judgment excluded | Under identical neutral reviews the topic prior measured `p_accept` 0.99 (normalization) versus 0.003 (LLM agents); GAN share fell from 6.1% to 0.19% in-corpus. |
| Confidence is handled by the harness, not trusted raw | A rating of 6 flipped from 0.001 to 0.924 when reviewer confidence dropped, as the head regressed to its 82%-accept prior. |
| Keep Claude reviewers in the live loop | The initial reviewer had 0.08 rejection recall in the Track 2 diagnostic. In the later 50-paper test, the revised reviewer scored 0.478 AUC and gave only 2 of 150 ratings at or below 3 (paper Appendix B). |
| Rank by continuous `pred`, not the clamped 1–99 score | Two-paper live dry run: strong 0.3675 versus weak 0.0940, a 4× separation on 4-page inputs. |
| Hard grounding rules | A one-line placeholder previously produced a fabricated 99-score review; the rules eliminate it. |

The [archived decision results](#what-the-judge-got-right) evaluate the judge. The separate ranking head originally reported Spearman correlation of 0.872 and a median award percentile of 98.7. A later 3,789-row snapshot gave 0.831, with checkpoint identity unresolved (paper Appendix B). The head was calibrated on main-conference submissions and can score short workshop papers low.

</details>

<details>
<summary><strong>Adapter environment</strong></summary>

| Variable | Default | What it does |
| --- | --- | --- |
| `ANTHROPIC_API_KEY` | unset | Turns on the live heads (`LIVE=True`). Without it all heads use deterministic fallbacks. |
| `SAIL_CLAUDE_MODEL` | `claude-opus-4-8` | Model for reviewer, reply, attribution and revision agents. |
| `VESSL_META_URL`, `VESSL_META_MODEL` | VESSL endpoint, `v2` | Meta-review and score serving. |
| `SAIL_SCORE_HEAD` | `1` | `0` reverts to the `p_accept^0.25` calibration path. |
| `SAIL_VENUE` | `icml` | Reviewer bar: `icml` (main conference) or `workshop` (4-page events; marked unvalidated). |
| `SAIL_FIELD_CONTEXT`, `TOPIC_MATURITY_PATH` | `1`, `/opt/sail/topic_maturity.json` | Recency correction from `build_topic_maturity.py`. |
| `SAIL_STATE_PATH` | `sail_state.json` | Persistent loop state. |
| `WEB_DIST` | `/opt/sail/web` | Built SPA served by the same process in deployment. |

</details>

<details>
<summary><strong>The GPU training plan (sail-spec/training/85)</strong></summary>

The [GPU plan](sail-spec/training/85-gpu-plan.md) identified 8,506 rejected ICLR papers as a potential source of reviewer training examples. The [July run](sail-spec/training/85-gpu-plan.md#L27-L34) used 3,500 rejected-paper pairs and removed years from the prompts in the same experiment. The experiment cannot distinguish their individual effects.

We tested the reviewer on 25 accepted and 25 rejected manuscripts, with three ratings per paper. AUC moved from 0.482 to 0.478 and the share of ratings at or below 3 moved from 1/150 to 2/150. Both runs missed the minimum AUC of 0.65 and the 10% low-rating requirement. We kept the live Claude reviewers. The plan also describes proposed reweighting and score calibration experiments.

</details>

---

## The hackathon protocol (Track 2)

Built for the **Ralphthon ICML** hackathon (event kit: `github.com/team-attention/ralphthon-icml`), 11–12 July 2026, by danro, juneyoon and yc9954. Track 2 has two deliverables: a reusable review agent frozen as `review-agent.md` (4-page hard limit) and ICML-format structured reviews of the Track 1 papers written with it. Judging is on approach quality and on judge-versus-agent review similarity, including score correlation over the paper set.

The official review template the agent renders:

```text
## Paper and Evidence Identity   agent name/version, review-agent.md hash, paper hash, evidence bundle
## Summary
## Strengths
## Weaknesses
## Questions for the Authors
## Scores                        Soundness / Presentation / Contribution / Overall / Confidence, one evidence-backed rationale each
## Ethics and Limitations
## Evidence Trace                every central claim mapped to a section, table or figure, or flagged [UNVERIFIABLE]
```

Two risks were measured before the event and both are handled in the scripts. Range compression on similar 4-page papers is why `hackathon_score.py` ranks by the continuous `pred` rather than the clamped score. The self-review checklist is injected as an `Authors` discussion turn; a sensitivity test on 12 July 2026 showed `pred` is byte-identical with or without it and the meta head shifts uniformly (Δmargin −0.25 on both test papers), so it is included by default. A two-paper live dry run confirmed direction: strong `pred` 0.3675 / mean rating 4.0 versus weak 0.0940 / 1.67.

```bash
# papers/<name>.md, optional papers/<name>.selfreview.md
python3 sail-spec/assets/hackathon_score.py papers/ --base http://<VM_IP>:8100
#   → scores.csv (paper, mean_rating, head_score, pred, rank)
python3 sail-spec/assets/hackathon_score.py --spearman scores.csv human.csv   # once judge scores are public
```

---

## Tech stack

<p>
  <kbd>React&nbsp;18</kbd> &nbsp; <kbd>TypeScript&nbsp;6</kbd> &nbsp; <kbd>Vite&nbsp;8</kbd> &nbsp; <kbd>Tailwind&nbsp;3</kbd> &nbsp; <kbd>Recoil</kbd> &nbsp; <kbd>TanStack&nbsp;Query&nbsp;5</kbd> &nbsp; <kbd>react-router&nbsp;7</kbd> &nbsp; <kbd>Radix&nbsp;UI</kbd> &nbsp; <kbd>react-markdown</kbd> &nbsp; <kbd>IndexedDB</kbd> &nbsp; <kbd>oxlint</kbd> &nbsp;
  <kbd>FastAPI</kbd> &nbsp; <kbd>Python&nbsp;3.12</kbd> &nbsp; <kbd>PyMuPDF</kbd> &nbsp; <kbd>Anthropic&nbsp;SDK</kbd> &nbsp; <kbd>VESSL&nbsp;serving</kbd> &nbsp; <kbd>Qwen3-8B&nbsp;LoRA</kbd> &nbsp; <kbd>GCE&nbsp;+&nbsp;GCS</kbd>
</p>

---

## Getting started

**Prerequisites**

- Node.js 20+ and npm for the web app.
- Python 3.10+ (the Dockerfile uses 3.12) for the adapter; an Anthropic API key and a reachable VESSL endpoint for live mode.

```bash
git clone https://github.com/yc9954/Ralphthon-ICML-SAIL.git
cd Ralphthon-ICML-SAIL
npm install
npm run dev                 # http://localhost:5199 — mock mode, no backend needed
```

To connect the adapter instead of the mock:

```bash
# backend
cd serve && pip install -r requirements.txt
ANTHROPIC_API_KEY=... uvicorn sail_adapter:app --port 8100     # omit the key for fallback heads

# frontend
echo 'VITE_RALPH_API_URL=http://localhost:8100' > .env.local   # 8000 is avoided: it collides with a local Sophy
npm run dev
```

| Process | Port | Notes |
| --- | --- | --- |
| Vite dev server | `5199` | set in `vite.config.ts` |
| `sail_adapter.py` (uvicorn) | `8100` locally, `8080` in the Docker image | `PORT` env in the container |

**Terminal review of one paper** (same pipeline as the web app, official Track 2 template):

```bash
python3 sail-spec/assets/review_paper.py papers/foo.md --base http://localhost:8100 [--selfreview papers/foo.selfreview.md] [--keep]
```

---

## Building and testing

```bash
npm run build     # tsc -b && vite build → dist/
npm run lint      # oxlint
npm run preview
```

There is no automated test suite. The acceptance gates are manual checklists in `sail-spec/golden/flows.md`: §A is the eight-step mock flow (submit, comment reply, hunks, direct edit, finalize, resubmit, reload persistence, delete), §B is the six-call live sequence (`healthz`, submit, reply, revision-draft, revision-apply, finalize, resubmit) checked against the JSON transcripts in `sail-spec/golden/`, whose fields and invariants, not values, are the reference.

---

## Screens

| Route | What it does |
| --- | --- |
| `/review` | Submit a title plus pasted text or a PDF; lists previous submissions with cycle, status and latest score. |
| `/review/:paperId` | The loop: reviews, rebuttal thread with per-comment replies, revision hunks, finalize and resubmit, with the manuscript pane on the right (serif text render or PDF embed, 360–960 px resizable, change highlights, pencil to edit). |
| `/review/:paperId/analysis` | Bottleneck diagram and the real-corpus distribution with the paper's cycle trajectory. |
| `/settings` | Review API URL and connect, model selector, pipeline stages, local-first data card, and remote compute and Modal cards (desktop-app placeholders). |

---

## Repository structure

| Path | What lives there |
| --- | --- |
| `src/api/reviewLoop.ts` | The domain contract (types, `SELECT_THRESHOLD`, `loopApi`) and the deterministic mock. |
| `src/api/reviewLoopQueries.ts`, `loopStorage.ts` | TanStack Query hooks; IndexedDB persistence for mock mode. |
| `src/app/` | `router.tsx`, `layout/AppShell.tsx`, `providers/ThemeProvider.tsx`, `routes/` (`ReviewLoopPage`, `AnalysisPage`, `SettingsPage`, `NotFound`). |
| `src/components/` | `review/ManuscriptPane`, `analysis/` (`BottleneckDiagram`, `CorpusDistribution`, `ReviewTabs`), `sidebar/`, `settings/`, `ui/`. |
| `src/data/corpusDistribution.ts` | The 47,209-paper histogram (50 bins) and tier medians. |
| `serve/` | `sail_adapter.py`, `requirements.txt`, `Dockerfile`. |
| `sail-spec/` | `00-INDEX.md` (map and ten common principles), `CLAUDE.md` (session entry point), `STATE.md` (living checklist), `GOAL.md` (mission prompts), numbered units for foundation, design tokens, contracts, API, data, state, UI, wiring, backend, ops (GCE, VESSL), training (GPU plan), harness, hackathon Track 2, `golden/` transcripts, `assets/` (`review_paper.py`, `hackathon_score.py`, `agent_review_submit.py`, `build_topic_maturity.py`, `topic_maturity.json`, `startup.sh`, `review-agent.md`). |
| `docs/how-to-get-rejected-before-you-submit.pdf` | Final paper (Team SAIL, revised December 2026). |
| `docs/screenshots/` | The captures used on this page, taken from the mock loop on 12 July 2026. |
| `LICENSES/open-science-MIT.txt` | License of the upstream Open Science Desktop UI that this port follows. |
| `.env.example` | `VITE_RALPH_API_URL`. |

---

## Project status

**Working today.** The full cycle loop in mock mode with IndexedDB persistence; the same loop against the adapter (fallback heads without a key, live heads with one); PDF and text submission; hunk-level revision; the analysis view on real corpus data; the terminal review script, verified on a real paper per the commit log; the Track 2 scoring script with its self-review sensitivity check.

**Depends on infrastructure you may not have.** Live mode needs an Anthropic key and the VESSL-served meta-review and score models. The GCE deployment in `sail-spec/ops/80` and the GPU plan in `training/85` assume the team's GCP project, VESSL org and a private `vendor/ac-competition-kit` that is git-ignored. `sail-spec/SECRETS.local.md` is not in the repo. Every metric quoted above is the team's own measurement.

**Known gaps.** No automated tests. In live mode PDFs are returned as extracted text (`manuscript.kind: "text"`); the inline PDF embed only works with a PDF URL in mock mode. `SAIL_VENUE=workshop` is marked unvalidated after an A/B run on stub inputs regressed. The `.gstack/` folder holds local browse-session files and is not part of the product. The screenshots show the mock loop; the sidebar's `Ralph-7B` model label is mock copy.

**Credits.** The UI is a pixel-faithful web port of the MIT-licensed [Open Science Desktop](https://github.com/ai4s-research/open-science) (design tokens, layout constants, interaction patterns); see `LICENSES/open-science-MIT.txt`. Reviewer, reply, attribution and revision heads run on Claude; the meta-review and score heads are Qwen3-8B LoRA models served on VESSL.

---

## License

No LICENSE file is committed for this repository's own code, so default copyright applies: all rights reserved. The ported UI remains under the upstream [MIT license](LICENSES/open-science-MIT.txt).
