# Siamese Network for CIFAR-10 Pair Verification

**Student:** 林奕辰  
**Student ID:** 1154864  
**Course:** Pattern Recognition — Final Project

## Abstract

This project studies whether a Siamese neural network can determine if two CIFAR-10 images belong to the same class. Both images are processed by a shared ResNet-18 feature extractor. Their feature vectors are concatenated and passed to a classifier that predicts the probability of a same-class pair. The selected main run reached **79.28% test pair accuracy at epoch 14**, compared with **74.72%** at the final epoch of the original baseline, a gain of **4.56 percentage points**. The results are exploratory because test-set measurements were used during parameter comparisons.

## 1. Introduction

Image classification predicts a label for one image. Pair verification instead takes two images and predicts whether they share a class. This project applies the Siamese-network idea to CIFAR-10 and asks:

1. How do training loss and pair accuracy change over the training epochs?
2. How do input normalization, optimizer and learning rate, batch size, and learning-rate decay affect pair accuracy?
3. Which types of image pairs does the model classify correctly or incorrectly?

## 2. Dataset and Pair Labels

CIFAR-10 contains 50,000 training images and 10,000 test images. Each image is a 32 × 32 RGB image from one of ten classes. The task uses image pairs with binary labels:

- **Same class (1):** both images have the same CIFAR-10 class.
- **Different classes (0):** the images have different classes.

## 3. Model and Training Method

The two input images pass through the same ResNet-18 encoder, so both branches share one set of weights. Each branch produces a 512-dimensional feature vector. The vectors are concatenated into a 1,024-dimensional representation and passed through an MLP (1,024 → 256 → 1) with a sigmoid output. The output represents the predicted probability that the pair belongs to the same class.

The model is trained as a binary classification task using binary cross-entropy (`BCELoss`). Gradients are propagated through the classifier and both shared branches, and the optimizer updates their weights. The implementation does **not** compare embeddings with Euclidean distance and does **not** use contrastive loss or FaceNet's triplet loss. The `gamma` parameter in this experiment is the `StepLR` learning-rate multiplier, not a loss margin.

### Baseline and selected configuration

| Setting | Original baseline | Selected main run |
|---|---|---|
| Input normalization | None | None |
| Optimizer | Adadelta, learning rate 1.0 | Adam, learning rate 3 × 10⁻⁴ |
| Batch size | 64 | 64 |
| StepLR gamma | 0.70 | 0.95 |
| Epochs | 14 | 14 |
| Random seed | 1 | 1 |

With 50,000 training pairs and batch size 64, each epoch processes about 782 batches. The selected configuration is the configuration used for the main run; the one-factor comparisons below do not establish that it is a global optimum.

## 4. Results

### 4.1 Training Progress and Final Accuracy

The main comparison uses final-epoch accuracy for both runs. Peak accuracy is reported separately so it is not confused with the final result.

| Run | Final test accuracy | Peak test accuracy | Peak epoch |
|---|---:|---:|---:|
| Original baseline notebook | **74.72%** | 75.91% | 11 |
| Selected main run | **79.28%** | 79.28% | 14 |

The final-epoch difference is **79.28% − 74.72% = 4.56 percentage points**. The baseline's 75.91% is its peak at epoch 11; its final result is 74.72%. Other saved histories correspond to separate executions and are not merged into this comparison. Training loss generally decreases, while test loss and accuracy fluctuate, which suggests that accuracy should be interpreted together with the loss curves and evaluation limitations.

![Original baseline training and test curves](results/figures/training_curves.png)

![Selected main run training and test curves](results/figures/best_training_curve.png)

### 4.2 One-Factor Parameter Comparisons

Each group changes one setting while keeping the other listed settings fixed. The results are the accuracies recorded for the tested configurations.

| Comparison group | Tested settings and results | Highest within group |
|---|---|---|
| Input normalization | None: 74.80%; [0, 1] scaling: 74.77%; CIFAR-10 standardization: 78.33%; [−1, 1] scaling: 74.32% | CIFAR-10 standardization, **78.33%** |
| Optimizer and learning rate | Adadelta (1.0): 74.56%; Adam (1 × 10⁻³): 74.84%; Adam (3 × 10⁻⁴): 75.31%; AdamW (1 × 10⁻³, weight decay 1 × 10⁻⁴): 76.10%; SGD (0.01, momentum 0.9): 73.86% | AdamW, **76.10%** |
| Batch size | 32: 74.08%; 64: 74.62%; 128: 75.02% | 128, **75.02%** |
| StepLR gamma | 0.70: 75.34%; 0.85: 77.53%; 0.95: 78.37%; 1.00: 79.44% | 1.00, **79.44%** |

The dashed line in the figure marks the original baseline reference of 74.72%. These independent one-factor results do not show how every setting interacts when combined. The gamma 1.00 score is the best in its comparison group, but it is not the selected main-run configuration.

![Test accuracy across the four parameter comparison groups](results/figures/ablation_groups_comparison.png)

### 4.3 Pair-Prediction Examples

The visualizations show true positives (same-class pairs correctly identified), true negatives (different-class pairs correctly identified), false positives (different-class pairs predicted as same), and false negatives (same-class pairs predicted as different). Difficult pairs can share similar colors or backgrounds, or show substantial variation within the same class. The displayed probabilities are model outputs for sampled pairs and are not calibrated confidence scores.

![Siamese Network: Correct vs. Wrong Pair Predictions](results/figures/prediction_pairs_visualization.png)

![Original baseline pair predictions](results/figures/baseline_prediction_pairs.png)

![Selected main run pair predictions](results/figures/best_prediction_pairs.png)

## 5. Discussion and Limitations

The selected main run finished 4.56 percentage points above the original baseline's final-epoch accuracy. The ablations show that the tested input scaling, optimizer, batch size, and learning-rate decay can affect measured pair accuracy. They are exploratory comparisons rather than a search over every possible configuration.

The test set was evaluated during parameter comparisons, so it was not fully independent of model selection. Pair generation during evaluation can also introduce variability. The reported main run used one random seed and trained for 14 epochs; hardware and complete software-version details were not recorded. These limitations mean the result should not be treated as a statistically conclusive estimate of generalization.

Future work should select parameters using a validation set, keep test pairs fixed, repeat runs with multiple random seeds, and report mean and standard deviation. Precision, recall, F1-score, ROC-AUC, and a confusion matrix would provide additional evaluation detail.

## 6. Conclusion

This project implemented a shared-weight ResNet-18 Siamese network with concatenated features and a binary classifier for CIFAR-10 pair verification. The selected main run achieved **79.28%** final test pair accuracy, compared with **74.72%** for the original baseline, an increase of **4.56 percentage points**. The findings demonstrate the effect of selected training settings in these runs, while test-set reuse and single-seed evaluation limit broader conclusions.

## References

1. Koch, G., Zemel, R., & Salakhutdinov, R. (2015). “Siamese Neural Networks for One-shot Image Recognition.” *ICML Deep Learning Workshop*. [Paper](https://www.cs.cmu.edu/~rsalakhu/papers/oneshot1.pdf).
2. He, K., Zhang, X., Ren, S., & Sun, J. (2016). “Deep Residual Learning for Image Recognition.” *CVPR*. [Paper](https://openaccess.thecvf.com/content_cvpr_2016/papers/He_Deep_Residual_Learning_CVPR_2016_paper.pdf).
3. Krizhevsky, A. (2009). “Learning Multiple Layers of Features from Tiny Images.” University of Toronto technical report. [Report](https://www.cs.toronto.edu/~kriz/learning-features-2009-TR.pdf).
4. Schroff, F., Kalenichenko, D., & Philbin, J. (2015). “FaceNet: A Unified Embedding for Face Recognition and Clustering.” *CVPR*. [Paper](https://openaccess.thecvf.com/content_cvpr_2015/papers/Schroff_FaceNet_A_Unified_2015_CVPR_paper.pdf). Related background; this project does not use FaceNet's triplet-loss method.
5. Hadsell, R., Chopra, S., & LeCun, Y. (2006). “Dimensionality Reduction by Learning an Invariant Mapping.” *CVPR*. [DOI](https://doi.org/10.1109/CVPR.2006.100). Related metric-learning background; this project does not implement contrastive loss.
6. PyTorch. [`BCELoss` documentation](https://pytorch.org/docs/stable/generated/torch.nn.BCELoss.html) and [`StepLR` documentation](https://pytorch.org/docs/stable/generated/torch.optim.lr_scheduler.StepLR.html).
7. PyTorch. [`torchvision.datasets.CIFAR10` documentation](https://pytorch.org/vision/stable/generated/torchvision.datasets.CIFAR10.html).

