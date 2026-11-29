## 2026-11-29 - slake_rexp3_s42_loraallr32
- mode train, dataset slake, model Qwen/Qwen2.5-VL-3B-Instruct
- 320 training images / 510 questions, 3 epochs, lr 0.0002, seed 42; train 112.9 min, peak 9.3 GB
- test (n=1061): overall exact 0.6249 [0.5998, 0.6496], closed 0.7644, open 0.5349; relaxed overall 0.6607
- yes/no: {'n_yesno': 355, 'truth_yes': 0.493, 'acc_firstword': 0.8085, 'says_yes': 0.442, 'acc_when_yes': 0.754, 'acc_when_no': 0.861, 'plain_yes_no': 1.0}
- env: python=3.13.16;torch=2.11.0+cu130;transformers=5.19.0;peft=0.21.2;accelerate=1.15.0;qwen-vl-utils=0.0.8;datasets=5.1.0;huggingface_hub=1.33.0;pillow=10.4.0;numpy=2.1.3
