## 2026-11-29 - slake_smolvlm222b_rexp3_s42
- mode train, dataset slake, model HuggingFaceTB/SmolVLM2-2.2B-Instruct
- 320 training images / 510 questions, 3 epochs, lr 0.0002, seed 42; train 43.0 min, peak 4.7 GB
- test (n=1061): overall exact 0.5655 [0.5358, 0.5947], closed 0.7524, open 0.445; relaxed overall 0.5683
- yes/no: {'n_yesno': 355, 'truth_yes': 0.493, 'acc_firstword': 0.7831, 'says_yes': 0.428, 'acc_when_yes': 0.714, 'acc_when_no': 0.85, 'plain_yes_no': 1.0}
- env: python=3.13.16;torch=2.11.0+cu130;transformers=5.19.0;peft=0.21.2;accelerate=1.15.0;qwen-vl-utils=0.0.8;datasets=5.1.0;huggingface_hub=1.33.0;pillow=10.4.0;numpy=2.1.3
