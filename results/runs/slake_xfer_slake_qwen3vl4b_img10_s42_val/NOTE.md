## 2026-11-29 - slake_xfer_slake_qwen3vl4b_img10_s42_val
- mode transfer, dataset slake, model Qwen/Qwen3-VL-4B-Instruct
- 0 training images / 0 questions, 0 epochs, lr 0.0002, seed 42; train 0.0 min, peak 0.0 GB
- test (n=1053): overall exact 0.7369 [0.7108, 0.763], closed 0.8412, open 0.6672; relaxed overall 0.7474
- yes/no: {'n_yesno': 358, 'truth_yes': 0.508, 'acc_firstword': 0.8492, 'says_yes': 0.508, 'acc_when_yes': 0.852, 'acc_when_no': 0.847, 'plain_yes_no': 1.0}
- env: python=3.13.16;torch=2.11.0+cu130;transformers=5.19.0;peft=0.21.2;accelerate=1.15.0;qwen-vl-utils=0.0.8;datasets=5.1.0;huggingface_hub=1.33.0;pillow=10.4.0;numpy=2.1.3
