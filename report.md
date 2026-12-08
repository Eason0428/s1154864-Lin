# Final Project Report

## Siamese Networks for CIFAR-10 Pair Verification

**Course:** Pattern Recognition (EEB532 template adapted)  
**Student:** [Add your name]  
**Instructor / section:** [Add details]  
**Date:** [Add submission date]

## Abstract

This project studies whether a Siamese convolutional network can verify if two small images depict the same CIFAR-10 class. Two images pass through a shared encoder and are compared in embedding space with a contrastive objective. Experiments vary input normalization, optimizer and learning rate, batch size, and contrastive margin. Using final-epoch test pair accuracy, the original baseline notebook records 74.72%, while the best-history run records 79.28%, a difference of 4.56 percentage points. The corresponding within-run peaks are 75.91% and 79.28%. Results are limited by short runs and configuration selection using the test set.

## Overview and research questions

Image classification assigns one label to an image. Pair verification predicts whether two images share a class, which is useful when category comparisons are needed. This project asks: (1) How do training progress and pair predictions evolve across epochs? (2) Which tested training settings improve pair accuracy? (3) What kinds of pairs remain difficult?

## Data and method

The experiments use CIFAR-10, with 32 × 32 color images in ten classes. Pair labels are binary: positive pairs contain images from the same class, and negative pairs contain images from different classes. A shared convolutional encoder maps each image to an embedding. Euclidean distance between embeddings feeds a margin-based contrastive loss that pulls positive pairs closer and pushes negative pairs apart up to the selected margin.

The original baseline configuration uses no input normalization, Adadelta (configured as `adadelta_lr1`), batch size 64, gamma 0.7, 14 epochs, and seed 1. Ablations change one parameter group at a time. The original notebook, `baseline_history.json`, best-history file, and final-merged history are separate run records. The report's main baseline comparison uses the final result in the original notebook.

## Experimental setup

| Group | Compared settings | Fixed settings |
|---|---|---|
| Normalization | none, [0,1] scaling, CIFAR-10 standardization, [-1,1] | Adadelta, batch 64, gamma 0.7 |
| Optimizer | Adadelta, Adam 1e-3, Adam 3e-4, AdamW, SGD | no normalization, batch 64, gamma 0.7 |
| Batch size | 32, 64, 128 | no normalization, Adadelta, gamma 0.7 |
| Margin gamma | 0.7, 0.85, 0.95, 1.0 | no normalization, Adam 3e-4, batch 64 |

The comparisons use the supplied experiment results and run histories. Exact package versions and hardware were not recorded in the provided artifacts.

## Results

### Final accuracy and training progression

The table compares final (14th-epoch) test pair accuracy as the main result. Peak values are shown in a separate column and are not used to calculate the final-accuracy difference.

| Run | Final test accuracy, epoch 14 | Peak test accuracy | Peak epoch |
|---|---:|---:|---:|
| Original notebook baseline | **74.72%** | 75.91% | 11 |
| Updated best-history run | **79.28%** | 79.28% | 14 |
| Separate `baseline_history.json` run | 74.72% | 75.23% | 13 |
| Separate best-run history | 79.20% | 79.21% | 11 |
| Separate final-merged run | 79.04% | 79.28% | 11 |

The main end-of-run comparison is 79.28% − 74.72% = **+4.56 percentage points**. The original notebook baseline's 75.91% is its peak at epoch 11; 74.72% is its final epoch. The separate `baseline_history.json` run has different values and is retained as a distinct run. Training losses decrease overall while evaluation metrics fluctuate, so peak and final results should remain clearly labeled.

![Baseline training curves](results/figures/baseline_training_curve.png)

![Best run training curves](results/figures/best_training_curve.png)

### Ablation findings

In the normalization group, CIFAR-10 standardization scored 78.33%, above the other settings in that group. Within the optimizer group, AdamW (1e-3, weight decay 1e-4) scored 76.10%, while Adam (3e-4) scored 75.31%. Batch size 128 scored 75.02%, narrowly above batch 64 at 74.62%; batch 32 scored 74.08%. In the gamma group, gamma 1.0 scored 79.44%, followed by 0.95 at 78.37%. These are one-factor comparisons and do not establish a global optimum or statistical significance.

![Ablation group comparison](results/figures/ablation_groups_comparison.png)

### Pair-level examples

The supplied visualizations show true positives, true negatives, false positives, and false negatives. False positives include different classes the model places close together; false negatives include same-class images separated by appearance, pose, or background. Displayed probabilities are model outputs for sampled examples, not calibrated confidence estimates.

![Best run pair predictions](results/figures/best_prediction_pairs.png)

![Baseline pair predictions](results/figures/baseline_prediction_pairs.png)

## Discussion

At epoch 14, the best-history run's 79.28% is 4.56 percentage points above the original notebook baseline's 74.72%. The within-run peaks are 79.28% and 75.91%, respectively, a separate peak-to-peak difference of 3.37 percentage points. The other baseline history and merged history are independent runs and should not be substituted into this comparison. The ablations suggest optimizer, normalization, and margin choices can affect results, but they are not a full factorial design and do not share one final configuration.

Important limitations are the 14-epoch training horizon, lack of repeated-seed uncertainty estimates, missing hardware/software version metadata, and use of test metrics during configuration selection. These results are exploratory, not a statistically conclusive benchmark. A stronger follow-up would select settings on a validation split, reserve a test split for final evaluation, and report mean and standard deviation across several seeds.

## What I learned

This project demonstrates how a shared-weight encoder supports pair comparisons with one representation space. It also shows why training curves, final metrics, peak metrics, and representative error cases should be interpreted together. Logging each configuration with its own history is necessary for fair comparisons.

## Conclusion

The Siamese network learned a useful same-class versus different-class signal on CIFAR-10. The main final-epoch comparison is 79.28% for the best-history run versus 74.72% for the original baseline, a gain of 4.56 percentage points. Their peaks were 79.28% and 75.91%. Test-set reuse and single-seed runs limit claims about generalization and reproducibility.

## Code and reproducibility

Run `notebooks/main.ipynb` from top to bottom in Jupyter with PyTorch, torchvision, NumPy, and Matplotlib installed. CIFAR-10 is loaded through torchvision. The JSON files preserve configurations and epoch metrics; supplied plots are stored under `results/figures/`. The main notebook now saves the best-epoch checkpoint to `models/siamese_cifar10_best.pth` when rerun. That checkpoint is not included until training is run and the generated file is committed.

## References and individual contribution

See [`references/REFERENCES.md`](references/REFERENCES.md). The notebooks and experiment artifacts supplied for this project were organized into this submission package. Before submission, describe which code was reused, what you implemented or changed, which experiments you ran, and where those contributions appear in the repository.
