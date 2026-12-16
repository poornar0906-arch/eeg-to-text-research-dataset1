# EEG-to-Text Research: Reproducibility Audit and EEG Pipeline Run

This repository accompanies a research report auditing DeWave and EEG2Text and documenting a single-participant EEG execution of the Brain2Qwerty V1 pipeline.

## Headline result

The Brain2Qwerty run on SpanishBCBL participant 006 reached an **official test character error rate (CER) of 74.88%** using the checkpoint selected by validation CER. The report also gives a per-sentence mean CER of 0.744 over 26 test sentences and compares it with simple baselines.

## Scope

- **Part A — Track E audit:** reviews DeWave and EEG2Text papers and inspected repositories. Neither system was independently reproduced: DeWave's inspected checkout lacked executable model/training code, while EEG2Text could not be imported because `config.py` was missing; required data and checkpoints were also unavailable.
- **Part B — Track A execution:** documents an EEG adaptation of the upstream Brain2Qwerty V1 pipeline, pinned to commit [`5f9889621d0df391c5aab37c996683d308e6e926`](https://github.com/facebookresearch/brain2qwerty/commit/5f9889621d0df391c5aab37c996683d308e6e926). The reduced configuration was trained on participant 006 using a Colab T4; it used 30 epochs and did not include the language-model stage.

This is a one-participant, one-run experiment with 26 test sentences. It is not a reproduction of the published multi-participant result, does not demonstrate imagined-speech decoding, and cannot distinguish linguistic information from typing-related motor activity.

## Report

See [`EEG_to_Text_Report.pdf`](EEG_to_Text_Report.pdf) for methodology, results, limitations, repository audit details, citations, and the execution trace.

## Reproduction code

The report describes two adaptation patches and the notebook-created files `config/eeg_config.py` and `run_eeg.py`. Those actual source files/notebook are not included in the PDF attachment; they should be added here before this repository is presented as containing runnable reproduction code. The run also requires access to the SpanishBCBL dataset, appropriate permissions, and a compatible GPU environment. Do not commit raw EEG, participant-level prediction text, model checkpoints, or credentials.

## Key reported results

| Measure | Result |
| --- | ---: |
| Official test CER, best checkpoint | 0.7488 (74.88%) |
| Official test CER, last epoch | 0.7437 (74.37%) |
| Per-sentence mean CER, 26 sentences | 0.744 |
| Keystroke accuracy | 0.188 |
| Paired improvement over always-`e` baseline | 0.111 (95% sentence-bootstrap CI: 0.080–0.141) |

The report distinguishes official batch-averaged test CER from the separately calculated per-sentence mean CER; they are not interchangeable.

## Data and ethics

The report concerns EEG and behavioral data from SpanishBCBL. Follow the dataset's access terms and applicable ethics approval. The repository intentionally does not include EEG recordings or the participant's typed sentences/predictions.

## References

- [Brain2Qwerty upstream repository](https://github.com/facebookresearch/brain2qwerty)
- [SpanishBCBL dataset](https://huggingface.co/datasets/bcbl190626/SpanishBCBL)
- Additional paper and repository references are listed in the report.
