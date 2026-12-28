# Deep Generative Models

I learned how generative models represent probability distributions and how the choice of training objective shapes what they learn. When the likelihood is hard to compute, we can sometimes bound it, estimate a density ratio, or learn the gradient of the log density.

## What I learned

### [Graphical models and variational inference](./HW%231/Report.pdf)

I used **d-separation** to identify conditional independence in Bayesian networks. For Markov networks, I learned how the **Hammersley–Clifford theorem** connects the Markov properties of a positive distribution to its factorization over cliques.

I derived the **evidence lower bound (ELBO)** and learned what determines the gap between the bound and the log likelihood.

$$
\log p_\theta(x) = \mathrm{ELBO}(x) + D_{\mathrm{KL}}\!\left(q_\phi(z\mid x)\,\|\,p_\theta(z\mid x)\right)
$$

The gap closes when the approximate posterior matches the true posterior. In my **β-VAE** experiments on dSprites, I explored how weighting the KL penalty affects reconstruction quality and latent disentanglement.

### [Autoregressive models and Monte Carlo estimation](./HW1/)

I learned how **real-valued neural autoregressive density estimation (RNADE)** factors a joint density into conditional distributions, each modeled by a Gaussian mixture. I also worked through the variance of Monte Carlo estimates and learned how to construct unbiased estimators of an objective and its gradient.

### [KL divergence and latent variable models](./HW2/)

I studied why reversing **KL divergence** can change a Gaussian approximation from covering several modes to concentrating on one. For a Gaussian encoder with full covariance, I used the **reparameterization trick** with a triangular factor to turn independent noise into correlated samples. I also studied **Gaussian mixture priors** and how **VQ-VAE** uses a straight-through estimator to pass gradients through discrete codebook assignments.

### [Normalizing flows and GANs](./HW3/)

I used the **change-of-variables formula** to study why volume-preserving flows with a fixed Gaussian base cannot approximate every target density. For GANs, I derived the optimal discriminator for a fixed generator and studied why a nearly perfect discriminator can leave the generator with vanishing gradients under the original minimax loss.

### [Energy-based models, score matching, and diffusion](./HW4/)

I learned how **noise-contrastive estimation** fits an unnormalized model by distinguishing data from noise. I then used integration by parts to connect **explicit and implicit score matching**. This lets us train a score model without knowing the true data score.

For diffusion models, I derived the mean and covariance of the Gaussian posterior $q(x_{t-1}\mid x_t,x_0)$ and saw how it provides a training target for the reverse process.

The course also covered **stochastic differential equations**, **flow matching**, and state space models such as **Mamba**.

## Experiments and further reading

- [VAE experiments](./CHW2/) · [GAN inversion and flow-based inpainting](./CHW3/) · [Energy-based models and MCMC sampling](./CHW4/)
- [Guided diffusion and image restoration](./Project/) explores how to measure meaningful differences between plausible reconstructions of the same masked image.
