# Bayesian Beta Regression on Admission Data

This project applies **Bayesian Beta Regression** using **JAGS** to model graduate school admission probabilities (`Chance.of.Admit`) based on applicant features.

## 📊 Dataset

The dataset (`admission_data.csv`) contains student application profiles with features such as:

* GRE Score
* TOEFL Score
* University Rating
* SOP & LOR Strength
* CGPA
* Research Experience
* **Target**: `Chance.of.Admit` (continuous between 0 and 1).

## 🧩 Why Beta Regression?

* The response variable (`Chance.of.Admit`) is **bounded between 0 and 1**, making **Beta regression** more appropriate than linear regression.
* A logit link is used:

[
\text{logit}(\mu_i) = \beta_0 + \mathbf{X}_i \cdot \beta
]

where ( \mu_i ) is the mean of the Beta distribution.

## 🛠️ Methodology

1. **Model**:

   * Likelihood: ( Y_i \sim \text{Beta}(\phi \mu_i, \phi (1-\mu_i)) )
   * Link: Logit
   * Priors: Weakly informative Gaussian priors for coefficients, Gamma prior for precision ( \phi ).

2. **Diagnostics**:

   * MCMC sampling using `rjags`,
   * Posterior summaries of parameters.

3. **Model Fit**:

   * WAIC (Watanabe–Akaike Information Criterion) computed from log-likelihood samples.

## 📈 Results

* Regression coefficients estimated for all predictors,
* WAIC reported as an out-of-sample model assessment,
* Posterior credible intervals provide uncertainty quantification.

## 🚀 How to Run

1. Clone this repository.
2. Place `admission_data.csv` in the project folder.
3. Run the `.Rmd` or `.R` script in RStudio.
4. Required packages: `rjags`, `coda`.

---

📌 This project demonstrates Bayesian Beta regression for probability modeling, a valuable technique in **admission prediction, credit scoring, and risk modeling**.
