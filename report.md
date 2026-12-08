# Final Project Report

## Siamese Networks for CIFAR-10 Pair Verification

**Course:** Pattern Recognition (EEB532 template adapted)  
**Student:** [Add your name]  
**Instructor / section:** [Add details]  
**Date:** [Add submission date]

## Abstract

This project studies whether a Siamese convolutional network can learn to verify if two small images depict the same CIFAR-10 class. Two images are processed by a shared encoder and compared in embedding space using a contrastive objective. Experiments vary input normalization, optimizer and learning rate, batch size, and the contrastive margin. The baseline achieved a recorded peak pair accuracy of 75.23%. The best recorded configuration (Adam, learning rate 3e-4, batch size 64, gamma 0.95) reached 79.93% at epoch 11, an increase of 4.70 percentage points. Results are limited by short runs and configuration selection using the test set.

## Overview and research questions

Image classification assigns one label to an image. Pair verification instead predicts whether two images share a class, which is useful when identity or category comparisons are needed. This project asks: (1) How do training progress and pair predictions evolve across epochs? (2) Which of the tested training settings most improves pair accuracy? (3) What kinds of pairs remain difficult?

## Data and method

The experiments use CIFAR-10, with 32 × 32 color images in ten classes. Pair labels are binary: positive pairs contain images from the same class, and negative pairs contain images from different classes. A shared convolutional encoder maps each image to an embedding. The Euclidean distance between embeddings feeds a margin-based contrastive loss that pulls positive pairs closer and pushes negative pairs apart up to the selected margin.

The baseline configuration uses no input normalization, Adadelta (configured as `adadelta_lr1`), batch size 64, gamma 0.7, 14 epochs, and seed 1. Ablations change one parameter group at a time. The final merged and best-history files are separate run records; they are not the same training trajectory.

## Experimental setup

| Group | Compared settings | Fixed settings |
|---|---|---|
| Normalization | none, [0,1] scaling, CIFAR-10 standardization, [-1,1] | Adadelta, batch 64, gamma 0.7 |
| Optimizer | Adadelta, Adam 1e-3, Adam 3e-4, AdamW, SGD | no normalization, batch 64, gamma 0.7 |
| Batch size | 32, 64, 128 | no normalization, Adadelta, gamma 0.7 |
| Margin gamma | 0.7, 0.85, 0.95, 1.0 | no normalization, Adam 3e-4, batch 64 |

All listed comparisons use the supplied experiment results and run histories. Exact package versions and hardware were not recorded in the provided artifacts.

## Results

### Training progression

The baseline reached a peak of 75.23% test pair accuracy at epoch 13, while its final accuracy was 75.14%. The best-history run reached 79.93% at epoch 11 and ended at 79.61%. In a separate run, final-merged history reached 79.04% at epoch 14. Training losses decreased in all displayed runs; test loss and accuracy fluctuated, so the minimum training loss does not imply the best test epoch.

![Baseline training curves](results/figures/baseline_training_curve.png)

![Best run training curves](results/figures/best_training_curve.png)

### Ablation findings

In the normalization group, CIFAR-10 standardization scored 78.33%, above the other settings in that group. Within the optimizer group, AdamW (1e-3, weight decay 1e-4) scored 76.10%, while Adam (3e-4) scored 75.31%. Batch size 128 scored 75.02%, narrowly above batch 64 at 74.62%; batch 32 scored 74.08%. In the gamma group, gamma 1.0 scored 79.44%, followed by 0.95 at 78.37%. Because these are one-factor comparisons and run-to-run values vary, they do not establish globally optimal settings or statistical significance.

![Ablation group comparison](results/figures/ablation_groups_comparison.png)

### Pair-level examples

The supplied visualizations show true positives, true negatives, false positives, and false negatives. False positives include visually or semantically different classes that the model places close together; false negatives include same-class images separated by appearance, pose, or background. The probability values displayed are model outputs for sampled examples, not calibrated confidence estimates.

![Best run pair predictions](results/figures/best_prediction_pairs.png)

![Baseline pair predictions](results/figures/baseline_prediction_pairs.png)

## Discussion

The recorded best run improves on the baseline by 4.70 percentage points in peak pair accuracy. The ablations suggest that optimizer, normalization, and margin choices can matter, but the comparisons were not a full factorial design and are not all evaluated under a shared final configuration. The merged curve suggests steady test-accuracy gains with late-epoch fluctuations. Pair examples reveal residual ambiguity in low-resolution CIFAR-10 imagery.

Important limitations are the 14-epoch training horizon, lack of repeated-seed uncertainty estimates, missing hardware/software version metadata, and use of test metrics during configuration selection. These factors make the result useful as an exploratory course experiment, not a statistically conclusive benchmark. A stronger follow-up would split training data into train/validation/test, select settings only on validation data, and report mean and standard deviation across several seeds.

## What I learned

This project demonstrates how a shared-weight encoder supports pair comparisons without a separate classifier head for each image. It also shows why training curves, aggregate accuracy, and representative error cases should be interpreted together. Logging configuration alongside each history is necessary to compare experiments fairly.

## Conclusion

The Siamese network learned a useful same-class versus different-class signal on CIFAR-10. The best supplied run achieved 79.93% peak pair accuracy, compared with the baseline's 75.23%. The selected hyperparameters improved the observed result, but test-set reuse and single-seed runs limit claims about generalization and reproducibility.

## Code and reproducibility

Run `notebooks/main.ipynb` from top to bottom in Jupyter with PyTorch, torchvision, NumPy, and Matplotlib installed. CIFAR-10 is loaded through torchvision. The included JSON files preserve experiment configurations and epoch metrics; the supplied plots are stored under `results/figures/`. Dataset files and trained checkpoints are not bundled.

## References and individual contribution

See [`references/REFERENCES.md`](references/REFERENCES.md). The notebooks and experiment artifacts supplied for this project were organized into this submission package; the student should describe their own implementation, modifications, and contributions before turning in the report.
