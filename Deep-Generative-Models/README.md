# Deep Generative Models

I learned how generative models represent probability distributions and how their training objectives shape what they learn. For models with intractable likelihoods, I studied **variational bounds**, **density ratios**, and **score functions**.

## Theoretical foundations

I used **d-separation** to identify conditional independence in Bayesian networks. For Markov networks, I studied the **Hammersley–Clifford theorem**. It connects the Markov properties of a strictly positive distribution to its factorization over graph cliques.

In **variational inference**, I derived the evidence lower bound (ELBO) and the exact gap between the bound and the log likelihood.

$$
\log p_\theta(x) = \mathrm{ELBO}(x) + D_{\mathrm{KL}}\!\left(q_\phi(z\mid x)\,\|\,p_\theta(z\mid x)\right)
$$

The gap is the **KL divergence** from the approximate posterior to the true posterior. It vanishes when the two distributions agree.

## Theoretical assignments

### [HW1 — Autoregressive models and Monte Carlo estimation](./HW1/)

I learned how **autoregressive models** factor a joint density into conditional densities. In **RNADE**, each conditional is a Gaussian mixture whose parameters depend on the preceding variables. I also derived the variance of a Monte Carlo average and constructed unbiased estimators of an objective and its gradient.

### [HW2 — KL divergence and latent variable models](./HW2/)

I studied how the direction of **KL divergence** affects which modes a Gaussian approximation captures. I derived the **reparameterization trick** for a Gaussian encoder with a full covariance matrix. I also studied Gaussian mixture priors and the **straight-through estimator** used in VQ-VAE.

### [HW3 — Normalizing flows and GANs](./HW3/)

I used the **change-of-variables formula** to study the limits of volume-preserving flows with a fixed Gaussian base. For **GANs**, I derived the optimal discriminator for a fixed generator. I then examined why the original minimax loss can give the generator almost no gradient when the discriminator is highly accurate.

### [HW4 — Energy-based models, score matching, and diffusion](./HW4/)

I learned how **noise-contrastive estimation** fits an unnormalized model by distinguishing data from noise. Using integration by parts, I derived the **implicit score matching** objective. It lets us fit a model without knowing the gradient of the true log density.

For diffusion models, I derived the mean and covariance of $q(x_{t-1}\mid x_t,x_0)$. This Gaussian posterior provides a training target for the reverse process.

The course also covered **stochastic differential equations**, **flow matching**, and state space models such as **Mamba**.

## Course projects

- [**Consistency Models**](./Consistency-Models/)  
  I learned why points along the same **probability flow ODE** trajectory should map to the same clean image. This property makes single-step generation possible. We studied both consistency distillation and training directly from data.

- [**Adversarial Attacks on DiffPure**](./Adversarial-Attacks-on-DiffPure/)  
  We studied the trade-off between removing adversarial perturbations and preserving information needed for classification. We explored four attack strategies and tested whether a **universal perturbation** could still affect predictions after purification.

- [**Adaptive SISS for Generative Model Unlearning**](./Adaptive-SISS-for-Generative-Model-Unlearning/)  
  I learned how **SISS** uses importance weights to balance two goals. The model should forget selected samples while preserving what it learned from the rest. I compared fixed and adaptive mixing weights and examined how unlearning affected the quality of generated images.

- [**DDPM Compressed Sensing on MNIST**](./ddpm-compressed-sensing-mnist/)  
  I compared sparse recovery using **ISTA** with reconstruction using a **diffusion prior**. I learned how to guide each denoising step with a gradient correction that reduces the mismatch between the reconstruction and the measurements.
