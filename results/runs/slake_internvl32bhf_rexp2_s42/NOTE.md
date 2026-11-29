## 2026-11-29 - slake_internvl32bhf_rexp2_s42
- mode train, dataset slake, model OpenGVLab/InternVL3-2B-hf
- 310 training images / 510 questions, 3 epochs, lr 0.0002, seed 42; train 213.0 min, peak 9.8 GB
- test (n=1061): overall exact 0.6786 [0.6561, 0.7], closed 0.8197, open 0.5876; relaxed overall 0.6937
- yes/no: {'n_yesno': 355, 'truth_yes': 0.493, 'acc_firstword': 0.8479, 'says_yes': 0.431, 'acc_when_yes': 0.783, 'acc_when_no': 0.911, 'plain_yes_no': 1.0}
- env: python=3.13.16;torch=2.11.0+cu130;transformers=5.19.0;peft=0.21.2;accelerate=1.15.0;qwen-vl-utils=0.0.8;datasets=5.1.0;huggingface_hub=1.33.0;pillow=10.4.0;numpy=2.1.3
