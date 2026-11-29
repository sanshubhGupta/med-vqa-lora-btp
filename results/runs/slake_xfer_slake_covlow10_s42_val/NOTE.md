## 2026-11-29 - slake_xfer_slake_covlow10_s42_val
- mode transfer, dataset slake, model Qwen/Qwen2.5-VL-3B-Instruct
- 0 training images / 0 questions, 0 epochs, lr 0.0002, seed 42; train 0.0 min, peak 0.0 GB
- test (n=1053): overall exact 0.6515 [0.6187, 0.6853], closed 0.7607, open 0.5784; relaxed overall 0.6553
- yes/no: {'n_yesno': 358, 'truth_yes': 0.508, 'acc_firstword': 0.7933, 'says_yes': 0.497, 'acc_when_yes': 0.786, 'acc_when_no': 0.801, 'plain_yes_no': 1.0}
- env: python=3.13.16;torch=2.11.0+cu130;transformers=5.19.0;peft=0.21.2;accelerate=1.15.0;qwen-vl-utils=0.0.8;datasets=5.1.0;huggingface_hub=1.33.0;pillow=10.4.0;numpy=2.1.3
