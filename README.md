# Hydraulic Valve Fault Recognition with Fewer Sensors

Pattern Recognition, Phase II. Group 13: Navya Deepika Nagireddy and Anil Kumar Pallinkonda.

## Overview
This project classifies the condition of a hydraulic valve (100%, 90%, 80% and 73% switching behaviour) from multi-sensor time series. The main question is how much performance is lost when sensors are removed. We compare temporal CNNs that use different sensor subsets with an ImageNet-pretrained ResNet18 (transfer learning).

## Links
- Kaggle notebook: https://www.kaggle.com/code/navyadeepika17/hydraullic-valve-fault-recognition
- Zenodo Doi - https://zenodo.org/records/25434245

## Dataset
UCI Condition Monitoring of Hydraulic Systems (Helwig, Pignanelli & Schütze, 2015), CC BY 4.0.
- Original source: https://archive.ics.uci.edu/dataset/447/condition+monitoring+of+hydraulic+systems
- Kaggle copy used in the notebook: https://www.kaggle.com/datasets/jjacostupa/condition-monitoring-of-hydraulic-systems
- 2,205 cycles of 60 seconds, 17 sensor channels, 4 valve classes.
- The data is not included in this repository.

## Method
- All channels are averaged down to 60 time steps per cycle, then standardised using training-set statistics.
- The split is grouped by blocks of 30 consecutive cycles to reduce leakage between train, validation and test (test set: 270 cycles).
- Models: four temporal CNNs and one ResNet18 with a fine-tuned last block.
- Seeds 42, 43 and 44. Results are the mean ± sample standard deviation over the seeds.

| Model | Sensors used | Channels |
|---|---|---|
| CNN A | All | 17 |
| CNN B | No pressure sensors (PS1 to PS6) | 11 |
| CNN C | No flow sensors (FS1, FS2) | 15 |
| CNN D | No pressure and no flow | 9 |
| ResNet18 TL | All (signal resized to a 64×64 image) | 17 |

## Results (test set, 3 seeds)
| Model | Channels | Accuracy | Macro recall | Macro F1 | Fault recall |
|---|---|---|---|---|---|
| CNN A, full | 17 | 0.998 ± 0.002 | 0.995 ± 0.004 | 0.995 ± 0.004 | 1.000 ± 0.000 |
| CNN B, no pressure | 11 | 0.981 ± 0.029 | 0.963 ± 0.057 | 0.973 ± 0.041 | 0.951 ± 0.084 |
| CNN C, no flow | 15 | 0.993 ± 0.006 | 0.993 ± 0.001 | 0.990 ± 0.006 | 1.000 ± 0.000 |
| CNN D, neither | 9 | 0.996 ± 0.004 | 0.993 ± 0.007 | 0.995 ± 0.006 | 0.993 ± 0.006 |
| ResNet18 TL | 17 | 0.985 ± 0.006 | 0.975 ± 0.010 | 0.978 ± 0.015 | 0.979 ± 0.010 |

Removing sensors changed performance very little. The CNN with only 9 channels matched the full model. The no-pressure CNN was the least stable across seeds (one seed had fault recall 0.854). The differences between models are within a few cycles out of 270.

Limitations: these results are preliminary. They come from a single grouped split and 3 seeds, and the dataset is known to be relatively easy, so near-perfect scores should not be read as proof of generalisation.

## Repository structure
