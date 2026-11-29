## 2026-11-29 - slake_rexp5_s42_loraallr32
- mode train, dataset slake, model Qwen/Qwen2.5-VL-3B-Instruct
- 322 training images / 510 questions, 3 epochs, lr 0.0002, seed 42; train 110.9 min, peak 9.3 GB
- test (n=1061): overall exact 0.6541 [0.6277, 0.6786], closed 0.7692, open 0.5798; relaxed overall 0.6635
- yes/no: {'n_yesno': 355, 'truth_yes': 0.493, 'acc_firstword': 0.8282, 'says_yes': 0.513, 'acc_when_yes': 0.846, 'acc_when_no': 0.811, 'plain_yes_no': 1.0}
- env: python=3.13.16;torch=2.11.0+cu130;transformers=5.19.0;peft=0.21.2;accelerate=1.15.0;qwen-vl-utils=0.0.8;datasets=5.1.0;huggingface_hub=1.33.0;pillow=10.4.0;numpy=2.1.3
