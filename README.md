# Siamese Network for CIFAR-10 Pair Verification

This project trains a Siamese neural network to decide whether two CIFAR-10 images belong to the same class.
## Project summary

- **Dataset:** CIFAR-10 (32 × 32 RGB images, 10 classes)
- **Task:** Binary image-pair verification (`same class = 1`, `different classes = 0`)
- **Architecture:** Two shared-weight ResNet-18 branches; concatenate their feature vectors; classify with an MLP and sigmoid output
- **Loss:** Binary cross-entropy (`BCELoss`)
- **Main configuration:** No input normalization, Adam (`lr = 3 × 10⁻⁴`), batch size 64, StepLR gamma 0.95, 14 epochs
- **Main result:** 79.28% test pair accuracy at epoch 14, compared with 74.72% at the final epoch of the original baseline (+4.56 percentage points)

The baseline reached a peak of 75.91% at epoch 11. This peak is different from its final-epoch result of 74.72%.

## Repository contents

```text
.
├── .gitignore
├── Final Project.pptx
├── Final Project_report.html
├── README.md
├── report.md
├── notebooks/
│   ├── CIFAR-10-original.ipynb
│   ├── CIFAR-10-integrated.ipynb
│   └── main.ipynb
├── references/
│   ├── README.md
│   └── four cited paper PDFs
└── results/
    └── figures/
        ├── ablation_groups_comparison.png
        ├── baseline_prediction_pairs.png
        ├── best_prediction_pairs.png
        ├── best_training_curve.png
        ├── prediction_pairs_visualization.png
        └── training_curves.png
```


## Experiments

Four one-factor comparisons examined input normalization, optimizer and learning rate, batch size, and StepLR gamma. In the recorded comparisons, CIFAR-10 standardization scored 78.33%; AdamW (`lr = 10⁻³`, weight decay `10⁻⁴`) scored 76.10%; batch size 128 scored 75.02%; and gamma 1.0 scored 79.44% within its comparison group. The selected main run used the configuration listed above and reached 79.28% at epoch 14.

Each ablation changes one factor under its own fixed conditions. The highest result within a group does not prove that combining all group winners would improve the main run, and the tested configurations do not establish a global optimum.

## How to run

1. Install Python and Jupyter Notebook or JupyterLab.
2. Install PyTorch, torchvision, NumPy, matplotlib, pandas, and tqdm in the Python environment used by the notebooks.
3. Open `notebooks/main.ipynb` and run its cells from top to bottom to execute the main experiment. The notebook downloads CIFAR-10 if it is not already available locally.
4. Open `notebooks/CIFAR-10-integrated.ipynb` for the parameter-comparison experiments and result plots. These experiments require several training runs and may take longer.
5. Open `Final Project_report.html` in a web browser to view the report. The presentation is `Final Project.pptx`.

The provided folder includes result figures and notebooks. It does not include a trained model checkpoint; running training is required to produce model weights.

## Experimental Results & Findings

- **Baseline (14 epochs):** Final test pair accuracy was **74.72%**. It peaked at **75.91% in epoch 11**.
- **Selected main run (14 epochs):** Final test pair accuracy was **79.28% at epoch 14**, a gain of **4.56 percentage points** over the baseline final result.
- **Experiments and analysis:** The one-factor comparisons cover input normalization, optimizer and learning rate, batch size, and StepLR gamma. The pair-prediction figures show examples of true positives, true negatives, false positives, and false negatives.
- **Results location:** Figures are in `results/figures/`; experiment notebooks are in `notebooks/`.

The approximately 58% (`5813/10000`) value is not the reported 14th-epoch baseline result.  Use the final-epoch value above when comparing the baseline with the selected main run.  These are **pair verification** accuracies, not single-image CIFAR-10 classification accuracy.

The test set was evaluated during parameter comparisons, and the main experiment used one random seed. Test accuracy may therefore be optimistic and the result does not measure variation across runs. For stronger evaluation, select settings with a validation set, keep test pairs fixed, and report multiple seeds with mean and standard deviation. Precision, recall, F1, ROC-AUC, and a confusion matrix can also provide a fuller view.

## References

- Koch, G., Zemel, R., & Salakhutdinov, R. (2015). *Siamese Neural Networks for One-shot Image Recognition*.
- He, K., Zhang, X., Ren, S., & Sun, J. (2016). *Deep Residual Learning for Image Recognition*.
- Krizhevsky, A. (2009). *Learning Multiple Layers of Features from Tiny Images*.
- Schroff, F., Kalenichenko, D., & Philbin, J. (2015). *FaceNet: A Unified Embedding for Face Recognition and Clustering*.

