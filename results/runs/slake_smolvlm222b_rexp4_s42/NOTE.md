## 2026-11-29 - slake_smolvlm222b_rexp4_s42
- mode train, dataset slake, model HuggingFaceTB/SmolVLM2-2.2B-Instruct
- 316 training images / 510 questions, 3 epochs, lr 0.0002, seed 42; train 43.0 min, peak 4.7 GB
- test (n=1061): overall exact 0.5485 [0.5183, 0.5762], closed 0.7139, open 0.4419; relaxed overall 0.558
- yes/no: {'n_yesno': 355, 'truth_yes': 0.493, 'acc_firstword': 0.7465, 'says_yes': 0.549, 'acc_when_yes': 0.8, 'acc_when_no': 0.694, 'plain_yes_no': 1.0}
- env: python=3.13.16;torch=2.11.0+cu130;transformers=5.19.0;peft=0.21.2;accelerate=1.15.0;qwen-vl-utils=0.0.8;datasets=5.1.0;huggingface_hub=1.33.0;pillow=10.4.0;numpy=2.1.3
