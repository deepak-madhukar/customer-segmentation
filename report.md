# Customer Risk Segmentation Report

## 1. Starting Point and Dataset Information
This analysis began with the goal of generating a synthetic customer dataset, analyzing attributes driving risk, and segmenting customers into low, medium, and high-risk categories. The dataset was synthetically generated to contain 1000 customer records with the following schema:

- **Customer_ID**: Unique identifier (C1001–C2000)
- **Age**: Integer, normally distributed (mean=37, std=10), clipped between 20 and 65.
- **Income**: Log-normally distributed (mean=11.2, std=0.6), clipped between $25,000 and $200,000.
- **Avg_Spending**: Derived from Income and a Beta-distributed spending ratio, with added normal noise, clipped between $50 and $30,000.
- **Payment_History**: Binary (1=Good, 0=Bad). This was an emergent variable, modeled using a logistic function based on `log(Income)`, `Spending_Ratio`, and `Age`, with added noise. This design principle ensures that payment behavior is a consequence of customer attributes rather than a fixed proportion.

The generated dataset exhibited a high proportion of 'Good' payers (approximately 96.4%), which is a direct result of the logistic model parameters used in the data generation process. This skewed distribution is an important consideration for interpreting the segmentation results.

## 2. Analysis Findings

### 2.1. Initial Data Exploration and Feature Engineering
After generating the dataset, several new features were engineered to enhance the analysis:
- **Spending_Ratio**: `Avg_Spending / Income`.
- **Disposable_Income**: `Income - Avg_Spending`.
- **log_Income**: Natural logarithm of `Income`.

Initial correlation checks revealed:
- A positive correlation between `Income` and `Avg_Spending` (approximately 0.56), which aligns with general economic understanding that higher income often leads to higher spending.
- A positive correlation between `Income` and `Payment_History`, suggesting that higher-income customers are more likely to have a good payment history.
- A negative correlation between `Spending_Ratio` and `Payment_History`, indicating that customers who spend a larger proportion of their income are more likely to have a bad payment history. This finding is consistent with common financial risk assessments.

Visualizations (histograms and scatter plots, saved in the `/plots/` directory) provided further insights into the distributions of these variables and their relationships with `Payment_History`.

### 2.2. Identification of Key Risk Attributes
Univariate logistic regressions were performed for each feature against `Payment_History` to identify the strongest individual predictors of payment behavior. The top three attributes, ranked by their Area Under the Curve (AUC) score, were:
1. **Disposable_Income**
2. **Income**
3. **log_Income**

While `Spending_Ratio` and `Age` were expected to be among the top predictors based on the data generation rules, `Disposable_Income`, `Income`, and `log_Income` showed slightly higher individual predictive power in this synthetic dataset. This could be attributed to the specific parameters chosen for the logistic model during data generation, which might have given more weight to income-related factors.

### 2.3. Risk Scoring and Segmentation
A multivariate logistic regression model was fitted using `log_Income`, `Spending_Ratio`, and `Age` to predict the probability of a good payment history (`p_good`). A `risk_score` was then calculated as `1 - p_good`.

Customers were segmented into three risk categories based on their `p_good` scores:
- **High Risk**: `p_good < 0.33`
- **Medium Risk**: `0.33 <= p_good <= 0.66`
- **Low Risk**: `p_good > 0.66`

A notable finding was that **all 1000 synthetic customers were categorized as 'Low' risk**. This outcome is a direct consequence of the high baseline probability of good payment history (96.4%) inherent in the synthetic data generation process. The logistic model parameters were set to produce a dataset with a very low incidence of 'Bad' payers, leading to `p_good` values consistently above the 'Low Risk' threshold for nearly all customers. In a real-world scenario, such a skewed distribution would necessitate a re-evaluation of the risk category thresholds or a different sampling strategy for model training if the goal is to identify a more balanced distribution of risk.

### 2.4. Evaluation of Segmentation
The evaluation of the segmentation, including the confusion matrix, precision, recall, and F1 score, reflected the highly skewed nature of the dataset. Since all customers were classified as 'Low' risk, and the vast majority were indeed 'Good' payers, the model showed high precision and recall for the 'Good' class, but effectively no ability to identify 'Bad' payers as 'High' risk due to their rarity and the chosen thresholds.

Boxplots and histograms per risk group (saved in `/plots/`) further illustrated the distributions of key attributes within the single 'Low' risk category. The group summary for Income and Spending_Ratio also showed consistent values across the 'Low' risk group, as expected.

## 3. Conclusion
This exercise successfully demonstrated the process of generating a synthetic customer dataset, performing exploratory data analysis, identifying risk attributes, and segmenting customers. The design principle of an emergent `Payment_History` allowed for a data-driven and statistically explainable risk segmentation.

The primary observation from this synthetic dataset is the overwhelming majority of 'Low' risk customers, which is a direct artifact of the data generation parameters. While the methodology for segmentation is sound, the practical application of these specific risk categories would require adjustment of the data generation parameters to create a more balanced distribution of good and bad payers, or a re-calibration of the risk thresholds, to be more useful in identifying and differentiating higher-risk individuals. This highlights the importance of understanding the underlying data distribution when interpreting model outputs and defining actionable segments.
