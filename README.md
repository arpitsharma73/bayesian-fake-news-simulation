# Bayesian Analysis & Simulation of Fake News Headlines

An empirical and theoretical investigation of Bayesian updating using R (`bayesrules`, `tidyverse`, `janitor`, `ggplot2`).

## 📌 Project Overview
This project evaluates how headline punctuation (specifically exclamation marks) serves as diagnostic evidence for updating the probability that a news article is fake vs. real.

- **Prior Probability $P(\text{Fake})$:** `40.0%`
- **Likelihoods:** 
  - $P(! \mid \text{Fake}) = 26.67\%$ (16/60)
  - $P(! \mid \text{Real}) = 2.22\%$ (2/90)
- **Analytical Posterior Probability $P(\text{Fake} \mid !)$:** `88.89%` ($8/9$)

---

## 🔬 Key Methodology
1. **Exploratory Data Analysis:** Extracted prior distributions and conditional likelihoods from the `fake_news` dataset using `janitor::tabyl`.
2. **Monte Carlo Simulation:** Generated $N = 10,000$ synthetic news articles using weighted random sampling to demonstrate the Law of Large Numbers.
3. **Data Verification:** Filtered the simulated dataset for articles with exclamation marks (`usage == "yes"`) to visually and empirically verify that the posterior fake news rate converges to $\approx 88.9\%$.

---

## 📊 Visualizations
- **Baseline Prior Plot:** Distribution of overall article types ($60\%$ Real vs $40\%$ Fake).
- **Proportional Stacked Bar Plot:** Conditional likelihood comparison across types.
- **Faceted Posterior Distribution:** Joint distributions segmented by observed punctuation evidence (`usage`).

---

## 🚀 How to Run
```R
# Install required packages if needed
install.packages(c("bayesrules", "tidyverse", "janitor", "ggplot2"))

# Run simulation
source("bayesian_fake_news_simulation.R")
