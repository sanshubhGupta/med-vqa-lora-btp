## 2026-11-28 - slake_internvl32bhf_zs
- mode zeroshot, dataset slake, model OpenGVLab/InternVL3-2B-hf
- 0 training images / 0 questions, 0 epochs, lr 0.0002, seed 42; train 0.0 min, peak 0.0 GB
- test (n=1061): overall exact 0.508 [0.4794, 0.5351], closed 0.6923, open 0.3891; relaxed overall 0.5561
- yes/no: {'n_yesno': 355, 'truth_yes': 0.493, 'acc_firstword': 0.769, 'says_yes': 0.493, 'acc_when_yes': 0.766, 'acc_when_no': 0.772, 'plain_yes_no': 0.938}
- env: python=3.13.16;torch=2.11.0+cu130;transformers=5.19.0;peft=0.21.2;accelerate=1.15.0;qwen-vl-utils=0.0.8;datasets=5.1.0;huggingface_hub=1.33.0;pillow=10.4.0;numpy=2.1.3
