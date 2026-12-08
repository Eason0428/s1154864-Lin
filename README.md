# Siamese Networks for CIFAR-10 Pair Verification

Final project materials for a contrastive Siamese convolutional network trained to decide whether two CIFAR-10 images belong to the same class. The project compares normalization, optimizer and learning rate, batch size, and contrastive-loss margin (gamma).

## Main result

- Baseline run: 75.23% peak test pair accuracy (14 epochs; Adadelta, batch 64, gamma 0.7).
- Best recorded run: 79.93% peak test pair accuracy at epoch 11 (Adam, learning rate 3e-4, batch 64, gamma 0.95), a +4.70 percentage-point change versus baseline.
- A separate final merged run recorded 79.04% at epoch 14. See `results/data/` for the original JSON histories; these are separate runs and should not be combined as if they were one curve.

## Repository layout

- `report.md` — report following the provided report's topic-adapted sections.
- `presentation.pptx` — final presentation.
- `notebooks/` — original, integrated, and main experiment notebooks.
- `results/figures/` — supplied plots and qualitative pair visualizations.
- `results/data/` — experiment summaries and epoch histories.
- `references/` — bibliography and source links.

## Method overview

The model uses a shared convolutional encoder for both images and learns a compact embedding. Euclidean distance between the two embeddings is compared with a margin-based contrastive objective. Positive pairs come from the same CIFAR-10 class; negative pairs come from different classes. The ablation experiments vary one configuration group at a time as recorded in `experiment_results.json`.

## Run the notebook

1. Use Python with Jupyter and the packages imported by `notebooks/main.ipynb` (notably PyTorch, torchvision, NumPy, and Matplotlib).
2. Open `notebooks/main.ipynb` and run cells from top to bottom. The notebook downloads CIFAR-10 through torchvision if it is not cached.
3. Runtime depends on hardware. The recorded experiments used 14 epochs; results can vary by hardware, library version, and random state.

The notebooks are the authoritative implementation. The project does not include model checkpoints or the CIFAR-10 binary dataset.

## Reproducibility and interpretation

The supplied histories identify seed 1 and 14 epochs for baseline/best runs. Reported test metrics are from the provided experiment artifacts; the test set was used during the reported configuration search, so final performance should be treated as exploratory rather than an untouched holdout estimate. Some JSON files reflect separate runs with small differences. The charts are included as supplied.

## References

See [`references/REFERENCES.md`](references/REFERENCES.md).

## Submission checklist

- [x] Report
- [x] Research references
- [x] Presentation slides
- [x] Source notebooks
- [x] Experimental figures and histories
- [ ] GitHub repository URL — add after publishing
- [ ] Student name, course section, instructor, and submission date — fill in before submission
