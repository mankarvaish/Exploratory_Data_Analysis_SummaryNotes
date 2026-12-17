# Exploratory Data Analysis (EDA) — Study Notes

> Organized from handwritten EDA notes. The topics are grouped into sections and written as GitHub-friendly bullet points.
>
> **Topics covered:** data types, data sources, outlier detection, missing data, visualization, transactional and time-series data, preprocessing, data mining, dimensionality reduction, feature selection, distance metrics, and canonical correlation analysis.

## Table of Contents

- [1. Exploratory Data Analysis](#1-exploratory-data-analysis)
- [2. Data Types](#2-data-types)
- [3. Data Sources and Their Characteristics](#3-data-sources-and-their-characteristics)
- [4. Outliers](#4-outliers)
- [5. Missing Data](#5-missing-data)
- [6. Data Visualization](#6-data-visualization)
- [7. Transactional Data](#7-transactional-data)
- [8. Time-Series Data](#8-time-series-data)
- [9. Data Preprocessing](#9-data-preprocessing)
- [10. Data Mining](#10-data-mining)
- [11. Dimensionality Reduction](#11-dimensionality-reduction)
- [12. Feature Selection](#12-feature-selection)
- [13. Distance Metrics](#13-distance-metrics)
- [14. Canonical Correlation Analysis](#14-canonical-correlation-analysis)

---

## 1. Exploratory Data Analysis

- Exploratory Data Analysis (EDA) is used to understand, inspect, and summarize a dataset before applying further analysis or modelling.
- It helps identify:
  - Patterns and relationships in the data.
  - Missing values and unusual observations.
  - Data distribution and variation.
  - Possible errors or inconsistencies.

### Relational Database Management Systems (RDBMS)

- An RDBMS stores data in tables made up of rows and columns.
- It helps organize data and maintain relationships between tables.

### Advantages of databases

- Data integrity.
- Data consistency.
- Data security.
- Efficient data retrieval.
- Scalability.

### Disadvantages of databases

- Complexity.
- Latency.

### Applications / database types

- Data mining and OLAP models.
- Data warehouse.
- Transactional databases.
- Multimedia databases.
- Spatial databases.
- Time-series databases.

### Data science and data evolution

- Data science involves working with data to extract useful information and insights.
- Data-related work may include:
  - Data collection.
  - Data preparation and cleaning.
  - Data analysis.
  - Data visualization.
  - Interpretation of results.

---

## 2. Data Types

- **Logical / Boolean**
  - Represents true or false values.
- **Numerical**
  - **Integer:** whole-number values; the required range or size may need to be specified.
  - **Floating-point / real:** values that can contain decimal places.
- **Complex**
  - Values with real and imaginary parts.
- **Character / string**
  - Stores text, characters, or strings.
- **Raw**
  - Stores raw values as bytes.
  - In R, raw values can be converted using functions such as `charToRaw()` and `rawToChar()`.

### Qualitative and quantitative data

- **Qualitative data**
  - Describes categories or qualities.
  - **Nominal:** categories without a natural order.
  - **Ordinal:** categories with an order.
- **Quantitative data**
  - Represents numerical measurements.
  - **Discrete:** countable values.
  - **Continuous:** values that can take any value within a range.

---

## 3. Data Sources and Their Characteristics

### 3.1 Social network data

- Focuses on relationships and connections between individuals or entities.
- Main elements:
  - **Nodes:** represent users or entities.
  - **Edges:** represent relationships or connections.
- Common characteristics and analysis areas:
  - Directed and undirected networks.
  - Attributes and metadata.
  - Community structure.
  - Centrality measures.
  - Network density.
  - Network visualization.
  - Temporal information.
  - Sentiment and content analysis.

### 3.2 Biological data

- Biological data is generated through biological processes or collected from living systems.
- Examples of sources:
  - Genes.
  - Proteins.
  - Cells.
  - Laboratory experiments.
  - Clinical trials.
- Purposes:
  - Understand the fundamental mechanisms of biological processes.
  - Study diseases.
  - Develop personalized treatments.
  - Support drug discovery.
- Types of biological data:
  - Genomic sequence data.
  - Proteomic data.
  - Clinical data.
  - Metabolomic data.
  - Biological pathways.
  - Environmental data.
  - Temporal data.

### 3.3 Spatial data

- Spatial data represents information related to a physical location or geographical area.
- Main types:
  - **Vector data**
    - Represents spatial information using:
      - Points — e.g. locations.
      - Lines — e.g. roads.
      - Polygons — e.g. hospitals, lakes, or other bounded areas.
    - Uses defined coordinates and attributes.
    - Suitable for discrete features.
    - Can be less suitable for representing very large or continuously varying datasets.
  - **Raster data**
    - Represents data using a grid of cells or pixels.
    - Each cell contains a value.
    - Cells generally have a regular structure and consistent size.
    - Continuous surfaces can be represented using raster data.
    - Commonly used for satellite imagery.
    - Can be efficient for storing and processing continuous data.

---

## 4. Outliers

- Outliers are observations that are unusually different from the majority of the data.
- They may represent:
  - Abnormalities.
  - Distant or unusual observations.
  - Errors or anomalies in data mining and statistical analysis.

### 4.1 Outlier detection techniques

- **Statistical measures**
  - Mean.
  - Median.
  - Standard deviation.
  - Quartiles.
  - Measures of central tendency and data dispersion.
- **Visualization techniques**
  - Box plots.
  - Scatter plots.
  - Histograms.
  - Graphical representations that help identify patterns and outliers.
- **Machine-learning models**
  - Supervised methods.
  - Unsupervised methods.
- **Distance-based methods**
  - Use distance measures, such as Euclidean distance.
- Other approaches:
  - Clustering techniques.
  - Probabilistic models.
  - Time-series analysis.
  - Robust statistics.
  - Dimensionality reduction.

### 4.2 Outlier detection methods

- **Clustering-based methods**
  - Group similar observations.
  - Points that do not fit well into clusters may be treated as potential outliers.
- **Distance-based methods**
  - Identify observations that are far from other observations.
  - Examples include K-nearest-neighbour (KNN) distance-based approaches.
- **Density-based methods**
  - Identify observations in low-density regions.
  - Examples:
    - Local Outlier Factor (LOF).
    - Kernel-density-based methods.
- **Probabilistic methods**
  - Use probability distributions to identify observations that are unlikely under the assumed model.
- **Grid-based methods**
  - Divide the data space into cells or regions and identify unusual regions.

### 4.3 Local Outlier Factor (LOF)

- LOF is a local density-based outlier detection method.
- It compares the local density of an observation with the local density of its neighbours.
- An observation with substantially lower local density than its neighbours may be considered an outlier.

### 4.4 Extreme value analysis

- Extreme values are observations located in the tails of a statistical distribution.
- They can represent rare events with potentially high impact.
- Extreme value analysis focuses on modelling these tail events.
- Extreme values are not necessarily errors or outliers.
- The distribution may show:
  - Symmetry.
  - Asymmetry.
- A Z-score can be used to identify values that are far from the mean:
  - `z = (x - μ) / σ`
  - `x` = observation.
  - `μ` = mean.
  - `σ` = standard deviation.
- Large positive Z-scores indicate values in the upper tail.
- Large negative Z-scores indicate values in the lower tail.
- Extreme value analysis can help identify observations in the tails and distinguish unusual values from ordinary observations.

### 4.5 Depth-based outlier detection

- Based on the idea of data depth.
- A convex hull can be used to describe the boundary of a set of points.
- Points near or outside the outer regions of a convex hull may be treated as potential outliers.
- Limitations noted in the source:
  - May not provide statistical normalization.
  - Can be affected by high dimensionality.
  - May not work well for every data distribution.

### 4.6 High-dimensional outlier detection and subspace exploration

- High-dimensional data can make outlier detection difficult.
- Subspace exploration can be used to search for outliers in subsets of dimensions.
- Approaches noted:
  - Grid-based search / rare-subspace exploration.
  - Random subspace sampling.
  - Feature bagging.
- These methods explore selected subsets of features rather than relying only on the full feature space.

### 4.7 Probabilistic models: Gaussian mixture models

- A Gaussian Mixture Model (GMM) assumes that data is generated from a mixture of multiple Gaussian distributions.
- The model estimates the probability that a data point belongs to each Gaussian component.
- The Expectation-Maximization (EM) algorithm is commonly used to estimate the model parameters.

#### EM algorithm

- **E-step (Expectation step)**
  - Calculate the probability that each data point belongs to each Gaussian component.
- **M-step (Maximization step)**
  - Update the parameters of the Gaussian components to maximize the likelihood.
- The E-step and M-step are repeated until the model converges or reaches a stopping condition.

### 4.8 Univariate and multivariate outlier analysis

- **Univariate analysis**
  - Analyses one variable at a time.
- **Multivariate analysis**
  - Analyses multiple variables together.
  - Can identify unusual combinations of values that may not look unusual when each variable is considered separately.

#### Mahalanobis distance

- Measures the distance of an observation from the mean while considering relationships between variables.
- Formula:

  `D²(x) = (x - μ)ᵀ S⁻¹ (x - μ)`

- `x` = observation vector.
- `μ` = mean vector.
- `S` = covariance matrix.
- The squared Mahalanobis distance can be compared with a chi-square distribution under suitable multivariate Gaussian assumptions.
- This can help identify observations with unusually large multivariate distances.

### 4.9 Grid-based outlier score

- The notes include a grid-based score of the form:

  `S(f) = (n_f - n·f^k) / √(n·f^k·(1 - f^k))`

- Here, the notation represents a count-based score for a grid region.
- Check the original class material for the exact definitions of each symbol before using this expression in calculations.

---

## 5. Missing Data

- Missing data occurs when no value is stored for a variable in an observation.
- Missing values can affect analysis and model performance.

### 5.1 Missing-data patterns

- A missing-data pattern describes how missing values are distributed across observations and variables.
- It can help identify whether missingness is related to other variables or observations.

### 5.2 Missing-data mechanisms

- **MCAR — Missing Completely At Random**
  - The probability of a value being missing is unrelated to observed or unobserved data.
  - Often treated as the simplest missing-data mechanism.
- **MAR — Missing At Random**
  - Missingness is related to observed data.
  - It is not related to the missing value itself after considering the observed information.
- **MNAR — Missing Not At Random**
  - Missingness is related to the missing value itself or to unobserved information.
  - The reason for missingness is not fully explained by the observed data.

### 5.3 Methods for handling missing data

- **Deletion methods**
  - Remove observations or values containing missing data.
  - **Listwise deletion:** removes an entire case/row if it contains a missing value.
  - **Pairwise deletion:** uses available observations for each calculation or pair of variables.
  - Deletion can reduce the amount of available data.
- **Imputation methods**
  - Replace missing values with estimated or substituted values.
  - **Single imputation:** replaces each missing value with one estimate.
  - **Multiple imputation:** creates multiple plausible values or datasets to account for uncertainty.

### 5.4 Types of imputation

- Mean imputation.
- Regression imputation.
- Stochastic imputation.
- Hot-deck imputation.
- Similar-response-pattern imputation.
- Average available-item imputation.
- Last observation carried forward.

### 5.5 Mean and regression imputation

- **Mean imputation**
  - Replaces a missing value with the mean of the available values.
  - Can reduce variability in the data.
- **Regression imputation**
  - Predicts a missing value using one or more other variables.
  - A general regression form is:

  `Y = β₀ + β₁X + ε`

  - `β₀` = intercept.
  - `β₁` = regression coefficient.
  - `X` = predictor.
  - `ε` = residual/error term.
- The notes also show a predicted-value form for an incomplete observation:

  `Ŷᵢ = β̂₀ + β̂₁Xᵢ`

- Regression-based imputation can produce biased estimates if the model does not represent the data appropriately.
- Imputation methods should be selected according to the missing-data mechanism and the purpose of the analysis.

---

## 6. Data Visualization

- Data visualization represents information using charts, plots, and graphical forms.
- It helps identify patterns, trends, relationships, distributions, and unusual values.

### Common visualization methods

- Bar chart.
- Histogram.
- Box plot.
- Scatter plot.
- Pie chart.
- Strip chart.
- Heatmap.
- Plot function.
- Stem-and-leaf plot.

### Stem-and-leaf plot

- **Stem:** leading digit or digits.
- **Leaf:** trailing digit or digits.
- It displays the distribution while retaining the original data values.

---

## 7. Transactional Data

- Transactional data records events or transactions.
- Examples include:
  - Items purchased.
  - Transactions made.
  - Purchase method.
  - Price or amount.
  - Where and when a transaction occurred.

### Features of transactional data

- Timestamps.
- Entities and relationships.
- Transaction amount.
- Transaction type.

### Challenges

- Volume.
- Velocity.
- Variety.
- Complexity.
- Security and privacy.
- Data integrity.
- Data quality.
- Data preprocessing.

---

## 8. Time-Series Data

- Time-series data consists of observations collected over time.
- It studies how a variable changes with time.
- Time is treated as the independent variable.
- Common time units:
  - Years.
  - Months.
  - Weeks.
  - Days.
  - Hours.
  - Minutes.
  - Seconds.
- Time-series analysis can be used to study trends and changes over time.

---

## 9. Data Preprocessing

- Data preprocessing prepares raw data for analysis or modelling.
- It includes:
  - Data cleaning.
  - Data integration.
  - Data reduction.
  - Data transformation.

### 9.1 Data cleaning

- Handles missing data.
- Removes or handles noise.
- Detects and handles outliers.
- Corrects inconsistent entries.
- Addresses duplicate or incorrect records.
- Standardizes formats.
- Cleans text data.

### 9.2 Data integration

- Combines data from multiple sources into a single, consistent view.
- May involve:
  - Combining datasets.
  - Resolving inconsistent data.
  - Integrating databases or data sources.
- Data warehousing can support integrated data storage and analysis.
- Related terms in the notes:
  - Data federation.
  - Data consolidation.
  - Open-source tools and platforms.

### 9.3 Data reduction

- Reduces the volume or number of dimensions in a dataset while trying to preserve useful information.
- Goals:
  - Reduce storage requirements.
  - Improve processing efficiency.
  - Simplify analysis.
- Methods:
  - Dimensionality reduction.
  - Data compression.
  - Numerosity reduction.
  - Data cube aggregation.

### 9.4 Data transformation

- Converts data into a suitable format or structure for analysis.
- May include:
  - Smoothing.
  - Aggregation.
  - Discretization.
  - Normalization.
  - Categorical-to-numerical conversion.
  - Numerical-to-categorical conversion.
- The conversion method depends on the type of data and the analysis requirements.
- ETL stands for:
  - Extract.
  - Transform.
  - Load.

### 9.5 Normalization methods

- **Min-max normalization**
  - Scales values to a specified range, commonly 0 to 1.
  - Formula:

  `v' = (v - min) / (max - min)`

  - To scale to a new range:

  `v' = ((v - min) / (max - min)) × (new_max - new_min) + new_min`

- **Z-score normalization**
  - Standardizes values using the mean and standard deviation.
  - Formula:

  `v' = (v - μ) / σ`

- **Decimal scaling**
  - Moves the decimal point to bring values into a smaller range, commonly between -1 and 1.
  - Formula:

  `v' = v / 10^j`

  - `j` is selected according to the maximum absolute value in the data.

---

## 10. Data Mining

- Data mining is the process of discovering useful patterns and relationships in data.
- It helps identify hidden patterns and extract meaningful information.
- It may involve:
  - Data preparation.
  - Mining the data.
  - Analysing and interpreting the results.
- Data mining can be used to discover patterns that support decision-making.

---

## 11. Dimensionality Reduction

- Dimensionality reduction converts high-dimensional data into a lower-dimensional representation.
- It aims to retain important information while reducing the number of dimensions or features.

### 11.1 Causes and challenges of high dimensionality

- Increased computational requirements.
- Increased model complexity.
- Degraded model performance.
- Higher risk of overfitting.
- A model may fit the training data rather than generalize well to new data.

### 11.2 Advantages of dimensionality reduction

- Improves computational efficiency.
- Can help prevent overfitting.
- Can make visualization and analysis easier.
- Can simplify models.

### 11.3 Common methods

- Principal Component Analysis (PCA).
- t-distributed Stochastic Neighbor Embedding (t-SNE).
- Linear Discriminant Analysis (LDA).
- Other methods may also be used depending on the data and task.

---

## 12. Feature Selection

- Feature selection identifies a useful subset of features from the original dataset.
- It removes irrelevant or less useful features.
- It can be treated as a search problem:
  - Select a subset of features.
  - Evaluate the subset.
  - Compare it using a chosen criterion.
  - Select a suitable feature subset.

### 12.1 Feature-selection search strategies

- **Exhaustive search**
  - Evaluates all possible feature subsets.
- **Greedy search**
  - Makes locally preferred choices at each step.
- **Randomized search**
  - Explores subsets using random selection.

### 12.2 Feature-selection workflow

- Start with the original feature set.
- Generate a candidate subset.
- Evaluate the subset using a criterion.
- Compare or validate the result.
- Select the final feature subset.

### 12.3 Feature-selection approaches

- **Filter methods**
  - Select features using statistical or data-based measures.
- **Wrapper methods**
  - Evaluate feature subsets using a learning model.
- **Embedded methods**
  - Perform feature selection as part of model training.

### 12.4 Classification and evaluation

- Feature-selection evaluation may use:
  - A univariate schema.
  - A multivariate schema.
  - A Fisher score or other scoring metric.
- Classification approaches can include:
  - Linear methods.
  - Non-linear methods.
  - Methods based on class categories and separability.

### 12.5 Relief family of algorithms

- Relief is a feature-selection approach that assigns importance weights to features.
- It uses nearby observations to estimate how useful a feature is for distinguishing classes.
- **Relief algorithm**
  - Basic Relief is designed for binary classification.
  - It uses nearby examples from the same and different classes.
- **ReliefF**
  - Extends Relief to multiclass problems.
  - Can work with incomplete or noisy data, depending on the implementation.
  - Uses nearest hits and nearest misses.
- **Nearest Hit (H)**
  - A nearest neighbour belonging to the same class as the target instance.
- **Nearest Miss (M)**
  - A nearest neighbour belonging to a different class.
- **Weight update**
  - Feature weights are updated based on differences between the target instance, its nearest hit, and its nearest miss.
  - Difference values may be normalized, for example using a range from 0 to 1.

---

## 13. Distance Metrics

- Distance metrics measure how different or far apart two observations are.
- They are used in clustering, classification, and other data-mining tasks.

### 13.1 Manhattan distance (L1 norm)

- Adds the absolute differences between corresponding dimensions.
- Formula:

  `d(x, y) = Σ |xᵢ - yᵢ|`

### 13.2 Euclidean distance (L2 norm)

- Measures straight-line distance between two points.
- Formula:

  `d(x, y) = √Σ(xᵢ - yᵢ)²`

### 13.3 Minkowski distance

- General form of distance that includes Manhattan and Euclidean distance as special cases.
- Formula:

  `D(p, q) = (Σ |pᵢ - qᵢ|^r)^(1/r)`

- The value of `r` determines the specific distance:
  - `r = 1`: Manhattan distance.
  - `r = 2`: Euclidean distance.

---

## 14. Canonical Correlation Analysis

- Canonical Correlation Analysis (CCA) is an extension of correlation analysis.
- It explores relationships between two sets of variables measured on the same subjects.
- It can be useful when analysing two groups of variables with several dimensions.
- Interpreting many individual scatter plots or correlations can become difficult as the number of variables increases.
- CCA addresses this by finding linear combinations of variables from each set.

### Canonical variables

- CCA creates pairs of canonical variables:
  - `Uᵢ`: a linear combination of variables from the first set.
  - `Vᵢ`: a linear combination of variables from the second set.
- It aims to maximize the correlation between the canonical-variable pairs.

### Canonical correlation

- The correlation between a pair of canonical variables can be written as:

  `r = Cov(Uᵢ, Vᵢ) / √(Var(Uᵢ) Var(Vᵢ))`

- CCA summarizes relationships between two sets of variables using a smaller number of canonical-variable pairs.

---

## Quick Revision Checklist

- [ ] Explain EDA and the purpose of an RDBMS.
- [ ] Differentiate qualitative and quantitative data.
- [ ] Identify social network, biological, and spatial data.
- [ ] Explain outliers and compare major detection methods.
- [ ] Differentiate MCAR, MAR, and MNAR.
- [ ] Compare deletion and imputation methods.
- [ ] Identify common data-visualization techniques.
- [ ] Describe transactional and time-series data.
- [ ] Explain cleaning, integration, reduction, and transformation.
- [ ] Apply min-max, Z-score, and decimal-scaling normalization.
- [ ] Explain data mining and dimensionality reduction.
- [ ] Compare filter, wrapper, and embedded feature selection.
- [ ] Explain Relief and ReliefF.
- [ ] Calculate Manhattan, Euclidean, and Minkowski distances.
- [ ] Explain the purpose of Canonical Correlation Analysis.

---

## Notes

- These notes are organized from the six-page handwritten source.
- Some handwritten formulas and symbols were difficult to read. In particular, verify the grid-based outlier score and any formula-specific notation against the original lecture material before using them in an exam or implementation.
