# Consistency Models

In this group project for **Deep Generative Models**, we studied how consistency models can generate an image in a single step. I learned how the model maps different noise levels along the same **probability flow ODE trajectory** to the same clean image.

<p align="center">
  <img src="plots/consistency-mapping.png" width="640" alt="A dog image becomes progressively noisier. Red arrows point from different noise levels back to the same clean image.">
  <br>
  <em>Figure 1. The red arrows show the mapping a consistency model learns at different noise levels.</em>
</p>

We also studied **consistency distillation**, which uses a pretrained diffusion model, and **consistency training**, which learns directly from data.

<p align="center">
  <img src="plots/generated-samples.png" width="390" alt="Four generated images showing a stone formation, a cockatoo, a snow leopard, and a river valley.">
  <br>
  <em>Figure 2. Image samples from our presentation on continuous-time consistency models.</em>
</p>

[View the full presentation](./Consistency_Models_presentation.pdf)
