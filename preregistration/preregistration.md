## Study Information

#### Research questions

Salience difference: 1. Does a higher salience-difference between targets and distractors lead to a lower item difficulty?

Salience components: 2. Does a higher similiarty between targets leads to lower item difficulty? 3. Does a higher divergence between targets and distractors leads to a lower item difficulty? 4. Does a higher similarity between distractors lead to a lower item difficulty? 5. Does a higher similiarity between distractors and targets lead to higher item-diffculty?
    
Feature dimension: 6. Does the item difficulty differ depending on which feature dimension is the same or different between the targets?  &#x20;

#### Hypotheses

Salience difference (directional)  H1: A higher salience difference between targets and distractors leads to a lower item-difficulty.  

Salience components (directional)  H2: Higher similiarty between targets leads to lower item difficulty. H3: Higher divergence between targets and distractors leads to a lower item difficulty. H4: Higher similarity between distractors leads to a lower item difficulty. H5: Higher similiarity between distractors and targets lead to higher item-diffculty.  
Feature dimension (non-directional, exploratory) H6: The item difficulty differs depending on which feature dimension is the same or different between the targets. &#x20;

## Data Description

#### Datasets used

Type of data: The data at hand was collected in the 2022/23 school year (longitudinal data). The tasks were performed by a considerable number of pupils aged between 4 and 12.   Subset: It is important to note that only items played more than 2,468 times were analysed, as indicated by their position above the 1st quantile of the frequency distribution. Consequently, 391 items were excluded from a total of 1,560 items. The final data set encompasses a total of 1,169 items.  Respondents Children are given access to the game via the school or via their families. The data set only includes data from children who have signed a declaration of consent that their data may be used for research purposes. To protect privacy, the data is anonymized so that it cannot be traced back to individuals through the game data.  Note  There is no information about where the game was played, so that no conclusions can be drawn about the influence of specific external environmental stimuli on the data. The data may have been collected at school or at home. Furthermore, it is unknown whether there was a clear work assignment from the supervisors regarding the duration of the game or whether the child themselves decided when to start and end the game.   The main analysis is on item difficulty, so that the items are the sample, not the students. These difficulties are calculated based on the performance of all students who have ever played the item and not just the data collected 2022/2023.&#x20;

#### Data availability

The dataset is not publicly available

#### Data access

The data are proprietary. Because the data are collected from children, additional privacy considerations apply.

#### Data identifiers

*No data*

#### Access date

01.06.2025

#### Data collection procedures

The data set is based on the recordings made in the context of the digital adaptive learning game “One-Two-Three” on the learning platform “Prowise Learn”. The data results from the children's natural playing behavior.   We have a research agreement with Oefenweb.nl B.V., a company incorporated under the laws of the Netherlands, which grants us access to game data relating to the current game for a fixed period of time.

#### Data collection procedures documentation

[**Information_Dataframe.pdf**](https://osf.io/project/nmtv4/files/osfstorage/68a59cf436142559618d5eaa)

#### Codebook

see   Information_Dataframe.pdf&#x20;

#### Codebook documentation

[**Information_Dataframe.pdf**](https://osf.io/project/nmtv4/files/osfstorage/68a59cf436142559618d5eaa)

## Variables

#### Manipulated variables

Independent Variables:   1. Distractor count - the number of false cards in a task. The count can range from 1 to 13.    2. Salience of cards Note: - similarity = number of equal feature dimensions between two cards - divergence = number of different feature dimensions between two cards  2.1 salience difference (target salience - distractor salience) - salience of targets: target-target similarity + target-distractor divergence - salience of distractors: distractor-target similarity + distractor-distractor similarity  2.2 salience components - target-target similarity - target-distractor divergence - distractor-target similarity - distractor-distractor similarity&#x20;

#### Manipulated variables documentation

[**Variable documentation.pdf**](https://osf.io/project/nmtv4/files/osfstorage/68a59cf436142559618d5eab)

#### Measured variables

Dependent Variable: Item difficulty (rating of an item)  Background:  The game's adaptive mechanism is based on fly item calibration and the application of the computer adaptive practice (CAP) system to the learning games in question (Klinkenberg et al., 2011).  This means that the player and the current item are treated as 'opponents'. If the player solves an item correctly, this is considered a 'victory' over the task. Each task is therefore associated with a difficulty rating (item difficulty parameter), while each player has an ability rating (ability parameter). If a player solves an item correctly, their ability rating increases and the item's difficulty rating decreases.  Therefore, if an item is frequently solved correctly by players of different ability levels, it is rated as less difficult. Conversely, players who solve increasingly difficult items are classified as more capable in the game (higher ability parameter). If an item is answered incorrectly, the player's ability parameter decreases and the item is rated as more difficult. As a result, players receive items whose difficulty corresponds to their ability level.    Thus, the item difficulty (rating) of an item represents how challenging the visual search of the set is for the children, given the visual conditions of this item.&#x20;

#### Missing data

\# Number of missing value for item-difficulty (rating) > sum(is.na(items$rating))   [1] 0  # number of missing value for play-count of items (modified count) > sum(is.na(items$Modified_count))   [1] 0  # number of missing values for card information (answer_options) > sum(is.na(items$answer_options))   [1] 0&#x20;

#### Unit of analysis

\- Minimum of play count: 2,468 times ( = 1st quantile of the frequency distribution). Consequently, 391 items were excluded from a total of 1,560 tasks. Thus data set encompasses a total of 1,169 items.&#x20;

#### Statistical outliers

*No data*

#### Sampling weights

*No data*

## Knowledge of Data

#### Prior Publication/Dissemination

There is no prior publication based on the dataset we will use.

#### Prior knowledge

As part of the previous master's thesis, the described salience operationalisation based on the data material was developed. Furthermore, a descriptive item analysis was carried out, as well as the already mentioned item exclusion. Linear regressions using frequentist statistics have also been performed for some of the hypotheses. Additionally, the correlations between item difficulty and the various salience components were visualized.

## Analyses

#### Statistical models

#### Statistical models

To answer the research questions at hand, Bayesian linear hierarchical models will be used.

**1. Salience difference**

H1: A higher salience difference between targets and distractors leads to a lower item-difficulty.

**Model formula:**

```r
rating ~ `Target-Distraktor-Diff` +
  (1 + `Target-Distraktor-Diff` | distractor_count)
```

**Priors:**

```r
# Fixed Effect
set_prior("normal(-0.5, 0.03)", class = "b", coef = "Sal_Diff"),

# Intercept
set_prior("normal(0, 1)", class = "Intercept"),

# Random intercept
set_prior("normal(0, 0.3)", class = "sd",
          group = "distractor_count", coef = "Intercept"),

# Random slopes
set_prior("normal(0, 0.02)", class = "sd",
          group = "distractor_count", coef = "Sal_Diff"),

# Residual error
set_prior("normal(0, 1)", class = "sigma")
```

**2. Salience components**

- H2: Higher similarity between targets leads to lower item difficulty.
- H3: Higher divergence between targets and distractors leads to a lower item difficulty.
- H4: Higher similarity between distractors leads to a lower item difficulty.
- H5: Higher similarity between distractors and targets leads to higher item-difficulty.

**Model formula:**

```r
rating ~ Target_Distraktor_Verschiedenheit +
  T_T_Aehnlichkeit +
  Target_Distraktor_Aehnlichkeit +
  D_D_Aehnlichkeit +
  (1 + Target_Distraktor_Verschiedenheit +
     T_T_Aehnlichkeit +
     Target_Distraktor_Aehnlichkeit +
     D_D_Aehnlichkeit | distractor_count)
```

**Priors:**

```r
# Fixed effects
set_prior("normal(0, 0.03)", class = "b",
          coef = "Target_Distraktor_Verschiedenheit"),
set_prior("normal(0, 0.2)", class = "b",
          coef = "T_T_Aehnlichkeit"),
set_prior("normal(0, 0.07)", class = "b",
          coef = "Target_Distraktor_Aehnlichkeit"),
set_prior("normal(0, 0.02)", class = "b",
          coef = "D_D_Aehnlichkeit")

# Intercept
set_prior("normal(0, 1)", class = "Intercept"),

# Random intercept
set_prior("normal(0, 0.3)", class = "sd",
          group = "distractor_count", coef = "Intercept"),

# Random slopes
set_prior("normal(0, 0.05)", class = "sd",
          group = "distractor_count",
          coef = "Target_Distraktor_Verschiedenheit"),
set_prior("normal(0, 0.1)", class = "sd",
          group = "distractor_count",
          coef = "T_T_Aehnlichkeit"),
set_prior("normal(0, 0.07)", class = "sd",
          group = "distractor_count",
          coef = "Target_Distraktor_Aehnlichkeit"),
set_prior("normal(0, 0.03)", class = "sd",
          group = "distractor_count",
          coef = "D_D_Aehnlichkeit"),

# Residual error
set_prior("normal(0, 1)", class = "sigma")
```

In addition to the main models, we will assess convergence and model fit. For model fit, we will attempt to employ Bayesian model comparison via Bayes factors. Given the large data set, this might not be possible. In addition, we will run prior and posterior predictive checks.

#### Effect size

We expect large effects.

#### Statistical power

Power is not relevant for Bayesian analyses.

#### Inference criteria

Bayes factors do not need inference criteria.

#### Assumption Violation/Model Non-Convergence

If the models do not converge we will assess whether some predictors are highly correlated or unnecessary. In these cases we will remove the predictors (or interactions) from the model.

#### Reliability and Robustness Testing

We will assess the impact of the chosen priors.

#### Exploratory analysis

Feature dimension H6: The item difficulty differs depending on which feature dimension is the same or different between the targets.  # Main effects formula = rating \~ Number + Form + Color + Filling +               (1 + Number + Form + Color + Filling | distractor_count), data = Itemdatensatz_Final)  # Haupteffekte + 2-fach Interaktionen formula = rating \~ (Number + Form + Color + Filling)^2 + (1 + (Number + Form + Color + Filling)^2 | distractor_count), data = Itemdatensatz_Final)&#x20;
