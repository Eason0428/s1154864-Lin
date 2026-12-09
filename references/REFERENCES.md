# References

1. LeCun, Y., Bottou, L., Bengio, Y., and Haffner, P. (1998). “Gradient-Based Learning Applied to Document Recognition.” *Proceedings of the IEEE*, 86(11), 2278–2324. https://doi.org/10.1109/5.726791. (CNN foundations.)
2. Hadsell, R., Chopra, S., and LeCun, Y. (2006). “Dimensionality Reduction by Learning an Invariant Mapping.” *Proceedings of the IEEE Computer Society Conference on Computer Vision and Pattern Recognition (CVPR)*, 1735–1742. https://doi.org/10.1109/CVPR.2006.100. (Contrastive loss and invariant embeddings.)
3. Koch, G., Zemel, R., and Salakhutdinov, R. (2015). “Siamese Neural Networks for One-shot Image Recognition.” *ICML Deep Learning Workshop*. https://www.cs.cmu.edu/~rsalakhu/papers/oneshot1.pdf. (Siamese networks for image comparison.)
4. Krizhevsky, A. (2009). “Learning Multiple Layers of Features from Tiny Images.” University of Toronto technical report. https://www.cs.toronto.edu/~kriz/learning-features-2009-TR.pdf. (CIFAR-10 dataset.)
5. PyTorch documentation. “torchvision.datasets.CIFAR10.” https://pytorch.org/vision/stable/generated/torchvision.datasets.CIFAR10.html. (Dataset loading reference.)

## Contribution statement  

While keeping the dual-branch weight-sharing Siamese similarity architecture intact, this project establishes a comparable baseline through reproduction and expands the task from simpler datasets to higher-difficulty image-pairing scenarios. Through controlled single-variable experiments, it systematically evaluates how preprocessing normalization, optimizer and learning rate settings, batch size, and learning rate decay (gamma) affect convergence stability, pairing accuracy, and overall training runtime, clarifying the trade-offs and limitations between performance and efficiency across each factor.
