library(bayesrules)
library(tidyverse)
library(janitor)
library(ggplot2)

# Load dataset and check top rows
data("fake_news")
head(fake_news)  

# 1. EXPLORATORY DATA ANALYSIS & PRIOR/LIKELIHOOD EXTRACTION

# Compute prior probabilities of article types in observed sample
fake_news %>% 
  tabyl(type) %>%        # generate tables
  adorn_totals("row")

# Cross-tabulate exclamation point presence vs. article type to find likelihoods
fake_news %>% 
  tabyl(title_has_excl, type) %>%
  adorn_totals("row")

# 2. MONTE CARLO SIMULATION SETUP 

# Define outcome space for the underlying state (prior parameter space)
article <- data.frame(type = c("real", "fake"))

# Define prior model vector: P(real) = 0.6, P(fake) = 0.4
prior <- c(0.6, 0.4)

# Toy example: draw 3 articles based on prior probabilities
set.seed(84735)
sample_n(article, size = 3, weight = prior, replace = TRUE)

# Large-scale simulation: draw 10,000 articles reflecting the prior model
set.seed(84735)

article_sim <- sample_n(article, size = 10000, weight = prior, replace = TRUE)

# Visualize baseline distribution of simulated real vs. fake articles
ggplot(article_sim, aes(x = type)) +
  geom_bar()

# Verify empirical prior counts (~6000 real, ~4000 fake)
article_sim %>% 
  tabyl(type) %>%
  adorn_totals("row")

# 3. LIKELIHOOD ASSIGNMENT & DATA GENERATIVE PROCESS

# Assign conditional likelihood P(exclamation = TRUE | type) to each row
article_sim <- article_sim %>% 
  mutate(data_model = case_when(
    type == "fake" ~ 0.2667,  # Likelihood P(excl | fake) = 16/60
    type == "real" ~ 0.0222   # Likelihood P(excl | real) = 2/90
  ))

# Inspect structure of simulated data frame
glimpse(article_sim)

# Possible observed outcomes for data variable
data_outcomes <- c("no", "yes")

# Simulate observed exclamation point usage ("yes"/"no") for each article
set.seed(3)
article_sim <- article_sim %>%
  rowwise() %>%  # rowwise() or group_by(1:n()) forces per-row coin flip
  mutate(usage = sample(
    data_outcomes, 
    size = 1,
    prob = c(1 - data_model, data_model)
  )) %>% 
  ungroup()

# 4. JOINT DISTRIBUTION AND POSTERIOR EVALUATION

# Cross-tabulate simulated joint frequencies: usage vs. type
article_sim %>%
  tabyl(usage, type) %>%
  adorn_totals(c("col", "row"))

# Plot proportion of exclamation usage within each article type (stacked bar)
ggplot(article_sim, aes(x = type, fill = usage)) +
  geom_bar(position = "fill")

# Baseline count plot across types
ggplot(article_sim, aes(x = type)) +
  geom_bar()

# SIMULATED POSTERIOR: Filter for observed evidence (usage == "yes")
# Empirical calculation of P(fake | usage = "yes")
article_sim %>%
  filter(usage == "yes") %>%
  tabyl(type) %>%
  adorn_totals("row")

# Visualize updated posterior counts faceted by observed usage ("yes" vs "no")
ggplot(article_sim, aes(x = type)) +
  geom_bar() +
  facet_wrap(~ usage)
