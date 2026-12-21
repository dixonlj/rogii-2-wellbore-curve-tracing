![ROGII 2 Final Result](github_banner.png)

# ROGII 2: Wellbore Curve Tracing — Solo Solution Write-up

**Competition:** [ROGII 2: Wellbore Curve Tracing](https://www.kaggle.com/competitions/rogii-2-wellbore-curve-tracing)
**Team:** Liam Dixon (`LiamD1`), solo entry

| Final rank | Private score | Public score | Shakeup | Entries |
|:--:|:--:|:--:|:--:|:--:|
| **257th of 724 teams** (35.5% of the way down the board) | **0.8423** | 0.8215 | **↑ 19 places** | 15 |

The first submission scored 0.0000 because it was the unedited sample file. Most later entries were checked on local batch-12 validation before they went to Kaggle; entries #9, #10, #12 and #15 have no logged local score.

## The task

Trace every annotated curve on scanned well-log rasters and return each curve as a polyline. The metric is **curve-PQ**:

- Wells are scored in **1,600-row windows**, and a well's score is the mean over its windows.
- A predicted point counts as matching if it is within **4 px** of the annotated curve.
- Predicted and annotated curves are paired **one-to-one**, and a pair only counts if **F ≥ 0.5**.
- Splitting one curve into pieces, merging two curves into one, or adding extra curves inside the evaluation zone all cost points. Raw pixel accuracy is rarely the problem.

Batch 12 of the training set (415 wells) was held out as local validation and scored with the official `metric.py`. It was also split into halves A and B (`crc32(id) % 2`).

## Submission progression

Local scores are on batch 12. "b12" means the full 415 wells with halves A / B. Dates are submission dates in ET. "—" means no local batch-12 score was logged. Refs, dates and public/private scores come from Kaggle's submission history.

| # | Date (ET) | Ref | What changed | Local validation | Public | Private |
|--:|:--|:--|:--|:--|--:|--:|
| 1 | Nov 20 | `58645609` | Initial format baseline (unedited sample file) | — | 0.0000 | 0.0000 |
| 2 | Dec 2 | `59266032` | Official U-Net baseline, rerun | b12 0.4198 (60-well sample 0.4323) | 0.4282 | 0.4541 |
| 3 | Dec 2 | `59277331` | `e01`: more training data (b01–b11, 52.8k crops) | b12 0.4353 (A 0.4421 / B 0.4287) | 0.4495 | 0.4799 |
| 4 | Dec 4 | `59334422` | `e02`: ResNet34 U-Net + 6-channel pixel embeddings + run-graph decoder | b12 0.6432 (A 0.6403 / B 0.6461) | 0.6110 | 0.6349 |
| 5 | Dec 7 | `59480811` | `e03b`: CPU decoder retune + rank filter | b12 0.7458 (A 0.7468 / B 0.7449) | 0.7307 | 0.7434 |
| 6 | Dec 7 | `59513147` | `e05`: coordinate-descent decoder tuning (`MIN_TRACK=1500`, `NEAR_R=60`, `DX_K=0.45`) | b12 0.7525 (A 0.7545 / B 0.7505) | 0.7346 | 0.7512 |
| 7 | Dec 11 | `59733391` | `e12`: learned curve-level conservative merger (HGB) | b12 0.7594 (A 0.7615 / B 0.7573) | 0.7423 | 0.7588 |
| 8 | Dec 14 | `59874823` | `e15 + e12`: whole-well logistic router (`m=0.35`, 327 of 1,000 test wells routed to the `e15` row-slot model) | b12 0.8196 (A 0.8246 / B 0.8146) | 0.7911 | 0.8113 |
| 9 | Dec 15 | `59919107` | Persistent curve fusion v1 (on `e12 + e15`, `m=0.35`) | — | 0.7939 | 0.8129 |
| 10 | Dec 15 | `59929148` | Cross-model image fusion (`m=0.35`) | — | 0.7988 | 0.8154 |
| 11 | Dec 15 | `59934405` | PairPool two-detector selector (`e12 + e15`, ExtraTrees + HGB, threshold 0.41) | 415-well 0.8452 | 0.8162 | 0.8360 |
| 12 | Dec 16 | `59967743` | PairPool ink center r5 | — | 0.8160 | 0.8358 |
| 13 | Dec 17 | `60028943` | PairPool + guarded edits ("pair restore plus guarded cuts v1") | 415-well 0.8466 | 0.8173 | 0.8371 |
| 14 | Dec 18 | `60082912` | Row-slot specialist replacing `e15`, + guarded edits | 415-well 0.8512 | 0.8197 | 0.8405 |
| **15** | **Dec 20** | `60173581` | **Specialist + dash chains v1 (final scored entry)** | — (no local batch-12 score logged) | **0.8215** | **0.8423** |

**Entry #15 (dash chains v1).** It was submitted on Dec 20 at 10:52 AM ET and scored **+0.0018** over #14 on both the public (0.8197 → 0.8215) and private (0.8405 → 0.8423) leaderboards. No local batch-12 score was logged for it, so it can't be checked against the local keep rule.

**Method names in #9–#15:**
- **Persistent curve fusion v1 / cross-model image fusion (#9, #10):** fusion variants built on the `e12 + e15` router at `m=0.35`, going by their Kaggle submission names.
- **PairPool (#11):** a block-level selector over candidate curves from two detectors (`e12` and `e15`). A frozen ExtraTrees + HGB model scores each candidate's expected F, and candidates at 0.41 or above are admitted. "Ink center r5" (#12) is a PairPool variant.
- **Guarded edits (#13, #14):** a post-selection step that restores some rejected curves and cuts some weak ones. A guard cancels the edits on a well when too much of it would change.
- **Row-slot specialist (#14):** a later row-slot detector that replaced `e15` as the second detector.

> **Post-deadline note (not counted):** "Specialist continuity v2" (ref `60186952`) was submitted at 6:01 PM ET on Dec 20, one minute after the cutoff. It scored **0.8232 public / 0.8440 private**, a little above the final entry, but it was late and does not count.

The public leaderboard used about 30% of the test wells and the private one about 70%. Private scores were higher than public scores on every real submission.

## What actually drove the score

- **Instance embeddings (+0.155 private over `e01`, +0.181 over the baseline rerun).** The `e02` ResNet34 U-Net predicts a 6-channel embedding per pixel, so touching or crossing curves can be told apart instead of being merged into one blob. It was adapted from the public notebook `mufasasimon/rogii-u-net-pixel-embeddings-lb-0-5999`.
- **Decoder and rank-filter tuning (+0.109 private, `e02` → `e03b`).** Most of this came from understanding how curve-PQ's 1,600-row windows punish split curves: longer minimum tracks, looser joining rules, and dropping low-confidence curves (the curve filters were re-implemented from the public Aeterna project). The later coordinate-descent retune (`e05`) and the learned merger (`e12`) added smaller, consistent gains.
- **Combining genuinely different model families.** The embedding U-Net (`e12`) was strong on sparse windows. The row-slot detector (`e15`, later the specialist) was strong on dense bundles. Whole-well routing between them added **+0.0525 private**. Block-level PairPool selection plus guarded edits then added about **+0.029 private** more (router → specialist + guarded edits, #8 → #14).
- **Validation discipline.** Every candidate had to beat the current best on full batch 12 **and** on both halves A and B to be kept. Label-shuffle leak checks were run on the main combinations. Here a "kept milestone" means a submitted entry that beat the previous best on local validation and became the new best. Every kept milestone improved both the public and the private leaderboard. Entry #12 (ink center r5) was the one small step back (−0.0002 on both). Batch 12 was reused for every keep decision from Dec 2 to Dec 20, so it is not a fresh unseen holdout and the later local scores are somewhat optimistic. For example, #8 scored 0.8196 locally but 0.7911 on the public leaderboard.

## What didn't work (rejected on local validation)

- **Horizontal flip TTA (`e08`):** full b12 went up slightly, but half A went down, so the halves disagreed.
- **Probability blending with the baseline U-Net (`e07`):** did not beat `e05`, and the halves disagreed.
- **Piece-level endpoint linker (`e10`):** far below `e05` (half B −0.069).
- **Sideways zoom inference:** 0.736 (y-scale 1.5) and 0.707 (x-scale 2.0) vs 0.760 for normal-scale `e15`, on the 315 covered wells.
- **Bundle-focused `e15` fine-tune:** 0.7680 vs 0.8196 for the router, losing on full, A and B.
- **Greedy marginal-PQ selector recalibration:** −0.000758 on the 38 development wells. The estimated target count `T_hat` was inflated by weak candidates, which pushed the admission threshold below 0.41 and let in junk curves.

## What remained

The ceiling was mostly **upstream detector recall**, not selection. On the 38 development wells, 503 of 968 misses (52%) were `no_raw`: neither detector produced a qualifying proposal for that curve. The late continuity experiments suggest a little more was left in post-processing, but the bigger gains would have needed better proposals from the detectors themselves.

## Notes

- Model training and inference ran mostly on free Kaggle T4 GPUs. Part of the `e12` merger run (the Colab checkpoint later resumed on Kaggle) ran on a free Colab T4. Decoder tuning, merging and routing checks ran on CPU. Where entries #9–#15 ran is not recorded in the local logs.
- **Credits:** the `e02` embedding model was adapted from the public Kaggle notebook `mufasasimon/rogii-u-net-pixel-embeddings-lb-0-5999` (no licence stated), and the curve filters were re-implemented from `Aeterna-Data-AI-ML-Research/ROGII-Wellbore-curves-recognition` (Apache-2.0).
- This write-up contains no competition data, scans, or well IDs.
