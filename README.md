# Statistics for Data Science: Python Implementations

This repository contains practical Python implementations of core statistical concepts, hypothesis testing, and data analysis techniques. It serves as both a code repository and a quick-revision guide for bridging theoretical statistics with applied data science.

## 📚 Revision Guide & Repository Structure

Below is a breakdown of the Jupyter Notebooks included in this repository, acting as a quick cheat sheet for when to use each statistical method.

### 1. Z-Test (`Ztest.ipynb`)
* **When to use:** Used to determine whether two population means are different when the **population standard deviation ($\sigma$) is known** and the sample size is large ($n > 30$).
* **Core Concept:** Compares a sample mean to a population mean.
* **Test Statistic Formula:** $z = \frac{\bar{x} - \mu}{\sigma / \sqrt{n}}$

### 2. One-Sample T-Test (`t-test.ipynb`)
* **When to use:** Used when the **population standard deviation is unknown** and the sample size is small ($n \le 30$).
* **Core Concept:** Similar to the Z-test but relies on the sample standard deviation ($s$) and uses the Student's t-distribution, which has heavier tails to account for greater uncertainty.
* **Test Statistic Formula:** $t = \frac{\bar{x} - \mu}{s / \sqrt{n}}$

### 3. Two-Sample T-Test (`two_sample_T.ipynb`)
* **When to use:** Used to determine if there is a statistically significant difference between the **means of two independent groups**.
* **Core Concept:** Helps answer questions like "Do students who studied with Method A score differently than those who studied with Method B?"

### 4. Analysis of Variance - ANOVA (`ANNOVA_test.ipynb`)
* **When to use:** Used to compare the means of **three or more independent groups** to determine if there is a statistically significant difference between at least two of them.
* **Core Concept:** Instead of running multiple separate t-tests (which increases the chance of a false positive), ANOVA looks at the variance *between* the groups compared to the variance *within* the groups using the F-distribution.

### 5. Chi-Square Test (`ChiSquare.ipynb`)
* **When to use:** Exclusively used for **categorical data** (not numerical/continuous data). 
* **Core Concepts:** * **Goodness of Fit:** How well observed data fits an expected distribution.
  * **Test of Independence:** Determines if there is a significant association between two categorical variables.
* **Test Statistic Formula:** $\chi^2 = \sum \frac{(O_i - E_i)^2}{E_i}$ *(where O = Observed frequency, E = Expected frequency)*

### 6. Outlier Detection (`outliers.ipynb`)
* **When to use:** During the Exploratory Data Analysis (EDA) phase to find extreme values that could skew model performance.
* **Core Concepts Covered:**
  * **Z-Score Method:** Assumes a normal distribution. Data points falling outside of 3 standard deviations ($z < -3$ or $z > 3$) are flagged as outliers.
  * **IQR Method (Interquartile Range):** Does not assume normal distribution. Calculates the range between the 25th percentile ($Q1$) and 75th percentile ($Q3$). Outliers fall below $Q1 - 1.5 \times IQR$ or above $Q3 + 1.5 \times IQR$.

---

## 🛠️ Tech Stack & Libraries
* **Python 3.x**
* **Pandas & NumPy:** Data manipulation and numerical operations.
* **SciPy (`scipy.stats`):** Core library for running statistical tests (ttest_1samp, ttest_ind, f_oneway, chi2_contingency).
* **Statsmodels:** For more advanced statistical modeling and summary outputs.
* **Matplotlib / Seaborn:** For visualizing distributions and outliers (boxplots, histograms).

## 🚀 How to Run
1. Clone the repository: `git clone <your-repo-url>`
2. Ensure you have Jupyter Notebook or VS Code with the Jupyter extension installed.
3. Install required libraries: `pip install pandas numpy scipy statsmodels matplotlib seaborn`
4. Open any `.ipynb` file and run the cells sequentially to see the mathematical theory translated into Python code.