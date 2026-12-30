# Adversarial Attacks on DiffPure

In this group project for **Deep Generative Models**, we studied how well **DiffPure** removes adversarial changes from images before classification. We explored four attack strategies involving surrogate models, spatial distortions, low-frequency changes, and universal perturbations.

<p align="center">
  <img src="plots/diffpure-workflow.png" width="700" alt="An input image passes through forward diffusion and reverse denoising before reaching the classifier.">
  <br>
  <em>Figure 1. DiffPure adds noise to the input, then denoises it before classification.</em>
</p>

Our preliminary **CIFAR-10** experiment tested a single perturbation across many images. DiffPure recovered much of the lost accuracy, though the classifier still performed better on clean images.

<p align="center">
  <img src="plots/universal-perturbation.png" width="560" alt="The same perturbation is applied to images of a dog, a plane, and a car. All receive the same incorrect label after purification.">
  <br>
  <em>Figure 2. Illustration of how a universal perturbation can fool a classifier across different images.</em>
</p>

[View the full presentation](./dgm_slides-3.pdf)
