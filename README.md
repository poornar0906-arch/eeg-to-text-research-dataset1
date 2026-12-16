# ZuCo Dataset 1: EEG-to-Text

This repository contains a technical report on implementing and evaluating two EEG language-processing experiments using the [ZuCo 1.0](https://www.zuco-nlp-dataset.com/) reading dataset.

## Report

[`ZuCo_Project_Report_Final_Clean.pdf`](ZuCo_Project_Report_Final_Clean.pdf) documents the dataset preparation, preprocessing, model implementation, and recorded results for:

- **Sentence-level EEG-to-text decoding** with the BrainTranslator model and pretrained BART-large
- **Word-level EEG classification** using 840-dimensional Gaze Duration (GD) features

## Key Results

| Experiment | Recorded result |
|---|---|
| Sentence-level decoding | 616 test predictions; BLEU-1 0.100328; SacreBLEU 0.134441; WER 1.004064; CER 0.808874 |
| Word-level classification | 22 classes, 1.49% accuracy across 1,007 held-out ZAB participant examples |

## Dataset and Reproducibility

The report describes using ZuCo Task 1-SR and Task 2-NR MATLAB files, converting them to pickle format, and running the experiments in Google Colab. It also records the environment, fixes applied during execution, and paths for saved checkpoints and evaluation outputs.

The report does not include the ZuCo dataset, trained model checkpoints, or generated prediction files. Obtain the source data from the ZuCo project and comply with its terms of use.

## External Resources

- ZuCo 1.0 dataset: https://www.zuco-nlp-dataset.com/
- EEG-To-Text reference repository: https://github.com/NeuSpeech/EEG-To-Text

## License

The files in this repository are licensed under the [MIT License](LICENSE).
