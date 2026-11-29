## 2026-11-29 - slake_rexp2_s42_loraallr32
- mode train, dataset slake, model Qwen/Qwen2.5-VL-3B-Instruct
- 310 training images / 510 questions, 3 epochs, lr 0.0002, seed 42; train 112.6 min, peak 9.3 GB
- test (n=1061): overall exact 0.6909 [0.666, 0.716], closed 0.8029, open 0.6186; relaxed overall 0.7041
- yes/no: {'n_yesno': 355, 'truth_yes': 0.493, 'acc_firstword': 0.8423, 'says_yes': 0.476, 'acc_when_yes': 0.823, 'acc_when_no': 0.861, 'plain_yes_no': 1.0}
- env: python=3.13.16;torch=2.11.0+cu130;transformers=5.19.0;peft=0.21.2;accelerate=1.15.0;qwen-vl-utils=0.0.8;datasets=5.1.0;huggingface_hub=1.33.0;pillow=10.4.0;numpy=2.1.3
