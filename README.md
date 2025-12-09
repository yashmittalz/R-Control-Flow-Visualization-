# R Understanding: Control Structure, Functions, and Visualization

## Overview
This project advances into the core programming capabilities of R, focusing on workflow automation and data visualization. It covers building custom functions, managing control flow with loops and conditionals, and generating comprehensive statistical plots to analyze datasets.

## Key Concepts

### 1. Control Structures
- **Conditionals**: Using `if`, `else if`, and `else` to control code execution flow.
- **Loops**: Implementing `for` and `while` loops for iterative tasks.
- **Vectorized Operations**: Understanding the efficiency of vectorized code vs. explicit loops.

### 2. Custom Functions
- **Function Definition**: Creating reusable code blocks with arguments and return values.
- **Lexical Scoping**: Understanding variable scope and environment hierarchy (local vs. global).

### 3. Data Visualization (Base R)
- **Basic Plots**:
    - **Scatter Plots**: Visualizing relationships between two continuous variables (e.g., `plot()`).
    - **Line Plots**: Connecting data points to show trends (e.g., `lines()`, `abline()`).
    - **Histograms**: Displaying the distribution of a single numerical variable (`hist()`).
    - **Bar & Pie Charts**: summarizing categorical data (`barplot()`, `pie()`).
    - **Box Plots**: Visualizing statistical summaries (median, quartiles, outliers) (`boxplot()`).
- **Customization**:
    - Adding titles, labels, legends, and adjusting margins.
    - Using colors (`col`, `RGB`, Hex codes).
    - Combining multiple plots in one view (`par(mfrow=...)`).

### 4. Statistical Concepts
- **Central Tendency**: Mean (Expected Value) vs. Median.
- **Dispersion**: Variance, Standard Deviation, and Interquartile Range (IQR).
- **Distributions**:
    - **Normal Distribution**: Probability density function (`dnorm`) and random sampling (`rnorm`).
    - **Binomial Distribution**: Probability mass function and histograms for discrete events.
- **Kernel Density Estimation (KDE)**: Smoothing histograms to estimate the probability density function.

### 5. The "Apply" Family
- **`apply()`**: Operating on matrix margins (rows/columns).
- **`lapply()` & `sapply()`**: Iterating over lists and vectors.
- **`tapply()`**: Applying functions to subsets of a vector variables based on factor levels (group-by operations).

## Files
- `HW2.ipynb`: Jupyter notebook containing the code and visualizations.
