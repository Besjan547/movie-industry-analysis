
Data Cleaning

Converted numeric columns (budget, gross, votes, profit) to numeric types.

Removed missing or invalid entries.

Calculated derived metrics:

Profit = gross - budget

ROI = (gross - budget) / budget

2️⃣ Correlation Analysis

Calculated Pearson correlations between numeric features.

Observed relationships such as:

Budget vs Gross: Strong positive correlation (~0.74)

Votes vs Score: Moderate positive correlation

Reordered correlation matrix for better readability.

Visualized with heatmaps.

3️⃣ Distribution Analysis

Plotted distributions of numeric features such as budget, gross, profit, ROI, score, and votes.

Used histograms, KDE plots, and log-transformed distributions to handle outliers.

Violin plots were used to show ROI distribution more effectively.

4️⃣ Box Plots

Built box plots for key metrics to detect outliers.

Applied log transformations to handle extreme values in ROI.

5️⃣ Pairplot Analysis

Created pairplots to examine relationships between numeric variables:

budget, gross, profit, score, votes, runtime

Optional log-transformation for skewed variables to improve readability.

6️⃣ Linear Regression

Explored relationships between numeric variables using linear regression.

Example: Profit vs Votes

Slope: ~525 → each additional vote increases profit by ~$525 on average

Intercept: ~$6.5M → baseline profit if zero votes (mathematical anchor)

Regression lines plotted with scatter plots.

Optional log-transformed regression to handle outliers.

7️⃣ Top Movies Analysis

Identified top 20 most profitable movies overall.

Optionally analyzed top movies per year.

Calculated ROI to find surprise hits (low-budget, high-profit movies).

Plotted bar charts and scatter plots to visualize profitability trends.
