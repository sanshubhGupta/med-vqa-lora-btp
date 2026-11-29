# Pre-registration addendum, version 3 (29 Nov 2026, after P1, P2 and P4; before Q1 to Q4)

## What happened in round P (reported as is)

- P1, P2 and P4 finished every job. Their pre-registered analyses (E1 to E4 on test, validation and both; V1 to V4; F1 to F3 for SmolVLM2; H1 and H2 on runs 1 to 3; S1; J1) were computed on 29 Nov, before this file.
- P3 (InternVL3) stopped at Kaggle's 12-hour session limit. InternVL3 training took about 3.5 h per run, far longer than estimated. Only zero-shot, rexp1 and rexp2 finished. rexp3 to rexp5, the 45-image run and the blank-image checks did not run. F1 to F4 for InternVL3 are therefore not tested yet; the two-run estimate is reported as exploratory only.
- The blank-image predictions (section 4 of version 2) exist but had not been analysed when this file was written.

## Round Q (planned now)

- Q2 adds rank-32 runs rexp4 and rexp5, so the adapter-capacity comparison (section 5 of version 2) can use the full Latin square. Version 2 pre-registered H1 and H2 on runs 1 to 3; both the 3-run and the 5-run results will be reported, with the 3-run result as the pre-registered one.
- Q3 and Q4 (optional, compute permitting) add InternVL3 rexp3 to rexp5. If all five finish, F1 to F3 are tested as pre-registered; if not, the partial result stays exploratory.
- Q1 adds three descriptive baselines with no hypotheses: a no-image fine-tuned model (the same 45-image subset and recipe with every image replaced by grey, in training and evaluation), zero-shot Qwen2.5-VL-7B, and zero-shot MedGemma-4B.
