## 2026-11-29 - slake_smolvlm222b_rexp2_s42
- mode train, dataset slake, model HuggingFaceTB/SmolVLM2-2.2B-Instruct
- 310 training images / 510 questions, 3 epochs, lr 0.0002, seed 42; train 43.0 min, peak 4.7 GB
- test (n=1061): overall exact 0.5721 [0.5416, 0.6021], closed 0.7548, open 0.4543; relaxed overall 0.5787
- yes/no: {'n_yesno': 355, 'truth_yes': 0.493, 'acc_firstword': 0.7831, 'says_yes': 0.473, 'acc_when_yes': 0.76, 'acc_when_no': 0.806, 'plain_yes_no': 1.0}
- env: python=3.13.16;torch=2.11.0+cu130;transformers=5.19.0;peft=0.21.2;accelerate=1.15.0;qwen-vl-utils=0.0.8;datasets=5.1.0;huggingface_hub=1.33.0;pillow=10.4.0;numpy=2.1.3
