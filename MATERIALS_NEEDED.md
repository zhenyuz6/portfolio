# Optional Portfolio Documentation

The portfolio includes photographs of the assembled ECE445 PCB, its physical layout, and the PC acquisition interface. The earlier single-channel illustration and CMOS MUX voltage-validation chart have been removed.

## Language models

The current materials include:

- FCFS inference measurements comparing time to first token with output throughput.
- Reward and KL traces from 400 complete GRPO training records in `train_log.jsonl`, showing both the original step-by-step values and a trailing average.

Possible additions include:

1. **Pretraining loss curves.** Plot training and validation cross-entropy against optimizer steps or processed tokens. Identify the model and training stage, and include a legend for both curves. Original PNG/PDF charts, TensorBoard or W&B exports, and JSONL/CSV logs can all serve as source material.
2. **Attention benchmarks.** Plot throughput or peak GPU memory against sequence length. Record the hardware, batch size, sequence length, and units so that comparisons can be interpreted accurately.

## Electronic nose

The existing PC screenshot shows the application before a serial connection is established. A future screenshot could document an active acquisition session with the four sensor-response traces and a classification result.

## Research and chip-design progress

The three additional NMR laboratory images are included in a supplementary PDF page and remain available in the expandable website gallery.

Two-pulse echo validation and full ECE482 test-chip integration are documented as ongoing. Update the descriptions and waveforms when additional results have been verified.
