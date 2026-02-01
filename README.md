# High Dimensional Data Analysis

## Overview

This project explores statistical methods for analyzing high-dimensional datasets where the number of features (p) exceeds or is comparable to the number of observations (n). Applications include dimensionality reduction, variable selection, and model estimation in high-dimensional spaces.

## Objectives

- Apply PCA and other dimensionality reduction techniques
- Implement variable selection methods in high dimensions
- Perform statistical inference with p >> n
- Use sparse methods (Lasso, Elastic Net) for model selection
- Visualize high-dimensional data effectively

## Dataset

HDDAdataexam26.csv - High-dimensional dataset for analysis
- Features: Multiple variables (p >> n)
- Analysis focus: Dimensionality reduction and pattern recognition

## Technologies Used

### R (Primary)
- ggplot2
- glmnet
- caret
- MASS

### Python (Supplementary)
- Scikit-learn
- Pandas, NumPy
- Matplotlib, Seaborn

## Project Structure

```
.
├── HDDA_Project_Group2.Rmd           # Main R Markdown analysis
├── HDDA_Proect_Group2.Rmd            # Alternative version
├── test_hddda.ipynb                  # Python notebook for testing
├── PROJECT HDDA 2026.pdf             # Full project report
├── beamer_document (1).pdf           # Presentation slides
├── HDDAdataexam26.csv                # Dataset
└── README.md
```

## Getting Started

### Prerequisites

For R:
```r
install.packages(c("ggplot2", "glmnet", "caret", "MASS", "knitr"))
```

For Python:
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

### Running the Project

R Analysis:
```r
rmarkdown::render("HDDA_Project_Group2.Rmd")
```

Python Analysis:
```bash
jupyter notebook test_hddda.ipynb
```

## Key Concepts

### Dimensionality Reduction
- PCA (Principal Component Analysis) - Linear transformation
- t-SNE - Non-linear embedding for visualization
- UMAP - Uniform Manifold Approximation

### Variable Selection
- Lasso Regression - L1 penalty for sparsity
- Elastic Net - Combination of L1 and L2
- Forward/Backward Selection

### High-Dimensional Challenges
- Curse of dimensionality - Distance concentration
- Overfitting - Model complexity vs sample size
- Multiple testing - Bonferroni correction

## Analysis Pipeline

```
Raw Data → Exploratory Analysis → Dimensionality Reduction → 
Variable Selection → Model Fitting → Validation → Interpretation
```

## Team

Group 2 - AIMS Senegal HDDA Course

## Documentation

- Project report: PROJECT HDDA 2026.pdf
- Presentation: beamer_document (1).pdf
- R analysis: HDDA_Project_Group2.Rmd
- Python notebook: test_hddda.ipynb

## References

- Hastie, T., Tibshirani, R., & Wainwright, M. (2015). Statistical Learning with Sparsity
- Bühlmann, P., & Van De Geer, S. (2011). Statistics for High-Dimensional Data

## License

This project is part of academic coursework at AIMS Senegal.
