# 📊 PCA-Based Factor Analysis of Stock Returns

## Overview

This project explores the latent risk structure of equity returns using **Principal Component Analysis (PCA)**. The objective is to extract statistical risk factors from individual stock returns and interpret them economically by comparing them to major market and sector ETFs.

The project bridges quantitative finance theory and practical implementation, demonstrating how dimensionality reduction techniques can be applied to portfolio risk analysis and factor modeling.

---

## Methodology

### Data Collection

- Historical daily price data downloaded using `yfinance`
- Log returns computed for stability and additivity:

\[r_t = \log(P_t) - \log(P_{t-1})\]

---

### Standardization

Returns are standardized (zero mean, unit variance) to ensure PCA is applied to the **correlation structure** rather than raw covariance. This prevents high-volatility assets from dominating the factor extraction process.
<img width="911" height="809" alt="image" src="https://github.com/user-attachments/assets/d59145a7-ed2f-4a48-b25e-3320ba6247db" />

---

### Principal Component Analysis

- PCA is applied to the standardized return matrix
- Principal components represent **orthogonal statistical risk factors**
- The explained variance ratio is analyzed using a scree plot
<img width="891" height="638" alt="image" src="https://github.com/user-attachments/assets/90f31794-7ca8-40b6-a611-8d0cc2073499" />

---

### Economic Interpretation

Each principal component is correlated with sector and market ETFs to interpret its economic meaning:
<img width="912" height="803" alt="image" src="https://github.com/user-attachments/assets/70e29003-8a7b-4e14-a705-495a1143d58b" />

- **PC1** → Market / Tech-dominated factor  
- **PC2** → Sector rotation (cyclical vs growth)  
- **Higher PCs** → Residual / idiosyncratic structure  

---

## Key Insights

- The first principal component explains the majority of return variance, consistent with the presence of a dominant market factor.
- Strong correlation between PC1 and SPY / QQQ suggests a market-driven structure with significant technology exposure.
- Secondary components capture sector rotation effects (e.g., energy vs technology exposure).
- Later components primarily represent asset-specific or noise-driven variation.
