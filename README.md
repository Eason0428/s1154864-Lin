# Siamese Networks for CIFAR-10 Pair Verification

Final project materials for a contrastive Siamese convolutional network trained to decide whether two CIFAR-10 images belong to the same class. Experiments compare normalization, optimizer and learning rate, batch size, and the contrastive-loss margin (gamma).

## Main results

The headline comparison uses the final, 14th-epoch results from the original baseline notebook and the best-history run:

- Original notebook baseline: **74.72%** final test pair accuracy.
- Best-history run: **79.28%** final test pair accuracy, a **+4.56 percentage-point** difference from that baseline.
- Their within-run peaks were 75.91% (baseline, epoch 11) and 79.28% (best-history, epoch 14). Peak values are reported separately from final-epoch values.

Other files contain separate runs: the updated `baseline_history.json` ends at 74.72% and peaks at 75.23% in epoch 13; `best_run_history.json` ends at 79.20% (peak 79.21% at epoch 11), and the final-merged run ends at 79.04%. These runs are not substituted into the headline comparison. See `report.md` and `results/data/` for detail.

## Repository layout

- `report.md` — final report following the supplied report's topic-adapted sections.
- `presentation.pptx` — final project presentation.
- `notebooks/` — original, integrated, and main experiment notebooks.
- `models/` — best-epoch checkpoint, generated after rerunning the main notebook.
- `results/figures/` — supplied plots and qualitative pair visualizations.
- `results/data/` — experiment summaries and epoch histories.
- `references/` — bibliography and source links.

## Method overview

The model uses a shared convolutional encoder for both images and learns an embedding for each. Euclidean distance between embeddings is compared with a margin-based contrastive objective. Positive pairs come from the same CIFAR-10 class; negative pairs come from different classes. Ablations vary one configuration group at a time as recorded in `experiment_results.json`.

## Run the notebook

1. Use Python with Jupyter and the packages imported by `notebooks/main.ipynb` (notably PyTorch, torchvision, NumPy, and Matplotlib).
2. Open `notebooks/main.ipynb` and run cells from top to bottom. The notebook downloads CIFAR-10 through torchvision if it is not cached.
3. Run every cell in order. The main notebook saves `models/siamese_cifar10_best.pth` after training, using the epoch with the highest recorded test accuracy. The checkpoint includes the model weights, configuration, final accuracy, peak accuracy, and peak epoch.
4. In GitHub Desktop, commit and push the generated `models/siamese_cifar10_best.pth` file to include the trained model in the public repository.

The repository currently has no checkpoint because the training cell must be rerun to generate it. Runtime depends on hardware. The dataset is downloaded by torchvision and is not committed.

## Reproducibility and interpretation

The original baseline notebook and best-history run each contain 14 epochs. The test set was used during the reported configuration search, so the result is exploratory rather than an untouched holdout estimate. Other histories reflect separate runs with different final and peak values. Their original data files are retained so the differences remain traceable.

## References

See [`references/REFERENCES.md`](references/REFERENCES.md).

## Submission checklist

- [x] Report
- [x] Research references
- [x] Presentation slides
- [x] Source notebooks
- [x] Experimental figures and histories
- [x] Public GitHub repository
- [ ] Student name, course section, instructor, and submission date — fill in before submission

### Load the saved model

```python
import torch

checkpoint = torch.load("models/siamese_cifar10_best.pth", map_location=device)
model = SiameseNetwork().to(device)
model.load_state_dict(checkpoint["model_state_dict"])
model.eval()
```
