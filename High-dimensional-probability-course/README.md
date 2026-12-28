# High-Dimensional Probability

I studied how to derive **finite-sample probability bounds** and track how they depend on dimension, sample size, and the geometry of a set. A central idea was moving from a bound for a single random variable to a guarantee that holds across an entire family of variables.

## What I learned

### [Sub-Gaussian variables and concentration](./HW1/pset1.pdf)

I worked through the connections between **tail decay, moment growth, and moment-generating functions**. I learned how to use these descriptions to bound maxima, study chi-squared fluctuations, and reduce the failure probability of randomized algorithms through repetition.

### [Covering numbers and random matrices](./HW2/pset2.pdf)

I learned how an **ε-net** reduces a problem over infinitely many directions to a finite collection of estimates. For a random matrix, this lets us control its operator norm by bounding its action on a net and accounting for the approximation error.

The size of the net matters. Taking a finer net improves the approximation but also increases the number of events in the union bound.

### [Chaining, Gaussian width, and metric entropy](./HW3/pset3.pdf)

I learned how **chaining** uses a sequence of increasingly fine nets to control the supremum of a random process. For a centered process with sub-Gaussian increments under a metric $d$, **Dudley’s entropy bound** takes the form

$$
\mathbb{E}\sup_{t\in T} X_t
\leq C\int_0^{\mathrm{diam}(T,d)}
\sqrt{\log N(T,d,\varepsilon)}\,d\varepsilon.
$$

Here $N(T,d,\varepsilon)$ is the number of balls needed to cover the index set at scale $\varepsilon$. I also studied how the bound changes for processes with other tail behavior.

One exercise showed me where this bound loses information. For a set of rescaled coordinate vectors, the **Gaussian width stays finite even though the entropy integral diverges**.

### [Matrix concentration and covariance estimation](./HW5/pset5.pdf)

I studied the **matrix Bernstein and Khintchine inequalities** and how they control the operator norm of a random matrix sum. I also worked through concentration bounds for individual eigenvalues and applied these ideas to estimating a diagonal covariance matrix.

## Applications and course materials

- [Final problems](./Final/) include portfolio optimization when the number of assets exceeds the number of observations. I studied how errors in the sample mean and covariance affect estimated returns and risk.
- [Project materials](./Project/) connect **Gaussian randomized smoothing** to certified robustness. The gap between the leading class probabilities helps determine how much an input can change while the smoothed prediction stays the same.
- [Lecture notes](./Notes/HDP_Notes.pdf) by Mohammad Eshtehardian · [Reference texts](./Sources/)
