# Bayesian Machine Learning: Learning with Uncertainty

**Parisa Mohammadi** · [Course on Prutor](https://prutor.ai/courses/137?overview=1) · 8 modules · 47 notebooks

*How much should I trust a model’s prediction?*

I started with how new data changes what we believe about a parameter. I then explored how that uncertainty affects predictions and how it can help us decide what to measure next.

## Course notebooks

Select a module title to open its folder, or a topic to open the notebook.

### [00 · Why Model Uncertainty?](Module_00_Uncertainty/)

1. [Conditional probability and Bayes’ rule](Module_00_Uncertainty/00_01_What_You_Need_A_Short_Recap.ipynb)
2. [Predictions with error bars](Module_00_Uncertainty/00_02_A_Prediction_with_Error_Bars.ipynb)
3. [Priors, likelihoods and posteriors](Module_00_Uncertainty/00_03_Belief_as_a_Distribution_over_Parameters.ipynb)
4. [Posterior predictive distributions](Module_00_Uncertainty/00_04_Predicting_by_Averaging_over_What_You_Believe.ipynb)
5. [Data uncertainty and model uncertainty](Module_00_Uncertainty/00_05_Two_Kinds_of_Uncertainty.ipynb)
6. [Expected loss and decision-making](Module_00_Uncertainty/00_06_From_Belief_to_Decision.ipynb)

### [01 · Estimation, Conjugacy and Latent Variables](Module_01_Estimation_and_Conjugacy/)

1. [Conjugate priors for four models](Module_01_Estimation_and_Conjugacy/01_01_Conjugate_Pairs_One_Pattern_Four_Models.ipynb)
2. [The exponential family](Module_01_Estimation_and_Conjugacy/01_02_The_Exponential_Family.ipynb)
3. [Model comparison using Bayesian evidence](Module_01_Estimation_and_Conjugacy/01_03_Comparing_Models_by_Their_Evidence.ipynb)
4. [Expectation maximisation (EM)](Module_01_Estimation_and_Conjugacy/01_04_The_EM_Algorithm.ipynb)
5. [The lower bound behind EM](Module_01_Estimation_and_Conjugacy/01_05_EM_as_a_Lower_Bound.ipynb)

### [02 · Bayesian Regression and Classification](Module_02_Bayesian_Regression_and_Classification/)

1. [Regression as a probabilistic model](Module_02_Bayesian_Regression_and_Classification/02_01_Regression_as_a_Probabilistic_Model.ipynb)
2. [Bayesian linear regression](Module_02_Bayesian_Regression_and_Classification/02_02_Bayesian_Linear_Regression.ipynb)
3. [Predictive uncertainty in regression](Module_02_Bayesian_Regression_and_Classification/02_03_Predictive_Uncertainty_in_Regression.ipynb)
4. [Choosing hyperparameters using evidence](Module_02_Bayesian_Regression_and_Classification/02_04_Choosing_Hyperparameters_by_Evidence.ipynb)
5. [Bayesian logistic regression and the Laplace approximation](Module_02_Bayesian_Regression_and_Classification/02_05_Bayesian_Logistic_Regression_and_the_Laplace_Approximation.ipynb)
6. [Generative classifiers with uncertain parameters](Module_02_Bayesian_Regression_and_Classification/02_06_Generative_Classifiers_with_Uncertain_Parameters.ipynb)

### [03 · Gaussian Processes](Module_03_Gaussian_Processes/)

1. [From weights to functions](Module_03_Gaussian_Processes/03_01_From_Weights_to_Functions.ipynb)
2. [Kernels as priors over functions](Module_03_Gaussian_Processes/03_02_Kernels_as_Priors_over_Functions.ipynb)
3. [Gaussian process regression](Module_03_Gaussian_Processes/03_03_Gaussian_Process_Regression.ipynb)
4. [Learning kernel hyperparameters](Module_03_Gaussian_Processes/03_04_Learning_Kernel_Hyperparameters.ipynb)
5. [Gaussian process classification](Module_03_Gaussian_Processes/03_05_Gaussian_Process_Classification.ipynb)
6. [Scaling Gaussian processes to larger datasets](Module_03_Gaussian_Processes/03_06_Making_Gaussian_Processes_Scale.ipynb)

### [04 · Variational Inference](Module_04_Variational_Inference/)

1. [Probabilistic PCA and factor analysis](Module_04_Variational_Inference/04_01_Probabilistic_PCA_and_Factor_Analysis.ipynb)
2. [Inference as optimisation and the evidence lower bound (ELBO)](Module_04_Variational_Inference/04_02_Inference_as_Optimisation.ipynb)
3. [Mean-field approximation and coordinate ascent](Module_04_Variational_Inference/04_03_Mean_Field_and_Coordinate_Ascent.ipynb)
4. [Variational mixture models](Module_04_Variational_Inference/04_04_A_Variational_Mixture_Model.ipynb)
5. [Stochastic and black-box variational inference](Module_04_Variational_Inference/04_05_Stochastic_and_Black_Box_Variational_Inference.ipynb)
6. [Reparameterisation gradients](Module_04_Variational_Inference/04_06_Reparameterisation_Gradients.ipynb)
7. [When variational inference underestimates uncertainty](Module_04_Variational_Inference/04_07_What_Variational_Inference_Gets_Wrong.ipynb)

### [05 · Sampling-Based Inference](Module_05_Sampling/)

1. [Monte Carlo estimation](Module_05_Sampling/05_01_Monte_Carlo_Estimates.ipynb)
2. [Markov chains and Metropolis–Hastings](Module_05_Sampling/05_02_Markov_Chains_and_Metropolis_Hastings.ipynb)
3. [Gibbs sampling](Module_05_Sampling/05_03_Gibbs_Sampling_for_Bayesian_Models.ipynb)
4. [Checking whether a chain has converged](Module_05_Sampling/05_04_Diagnosing_a_Chain.ipynb)
5. [Langevin dynamics and Hamiltonian Monte Carlo](Module_05_Sampling/05_05_Langevin_and_Hamiltonian_Monte_Carlo.ipynb)
6. [Sampling on large datasets and comparison with variational inference](Module_05_Sampling/05_06_Sampling_on_Large_Data_and_Sampling_against_Variational_Inference.ipynb)
7. [Uncertainty in neural networks](Module_05_Sampling/05_07_Uncertainty_in_a_Neural_Network.ipynb)

### [06 · Active Learning and Bayesian Optimisation](Module_06_Active_Learning_and_Optimisation/)

1. [Uncertainty sampling](Module_06_Active_Learning_and_Optimisation/06_01_Active_Learning_by_Uncertainty.ipynb)
2. [Information gain and model disagreement](Module_06_Active_Learning_and_Optimisation/06_02_Information_Gain_and_Disagreement.ipynb)
3. [The Bayesian optimisation loop](Module_06_Active_Learning_and_Optimisation/06_03_The_Bayesian_Optimisation_Loop.ipynb)
4. [Acquisition functions](Module_06_Active_Learning_and_Optimisation/06_04_Acquisition_Functions.ipynb)
5. [Hyperparameter tuning with Bayesian optimisation](Module_06_Active_Learning_and_Optimisation/06_05_Tuning_a_Model_with_Bayesian_Optimisation.ipynb)

### [07 · Nonparametric Bayes, Topic Models and Simulation](Module_07_Nonparametric_Bayes_and_Simulation/)

1. [The Chinese restaurant process and stick-breaking](Module_07_Nonparametric_Bayes_and_Simulation/07_01_Models_That_Grow_with_the_Data.ipynb)
2. [Dirichlet process mixtures](Module_07_Nonparametric_Bayes_and_Simulation/07_02_Dirichlet_Process_Mixtures.ipynb)
3. [Two ways to fit topic models](Module_07_Nonparametric_Bayes_and_Simulation/07_03_Inference_for_Topic_Models_Two_Routes.ipynb)
4. [Approximate Bayesian computation](Module_07_Nonparametric_Bayes_and_Simulation/07_04_Inference_When_Only_a_Simulator_Exists.ipynb)
5. [Learning a posterior from simulations and choosing an inference method](Module_07_Nonparametric_Bayes_and_Simulation/07_05_Learning_the_Posterior_from_Simulations_and_Choosing_a_Method.ipynb)

---

The lesson text, illustrations and examples come from Prutor. Each notebook links back to the original lesson.
