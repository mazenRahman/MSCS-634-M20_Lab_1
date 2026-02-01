 MSCS_634_Lab_1: Data Analysis and Visualization

 Overview
This lab focuses on data collection, cleaning, visualization, and statistical analysis using a dataset of **Video Game Sales**. The goal was to identify trends in sales performance and user ratings while practicing data preprocessing techniques like outlier removal and normalization.

 Key Insights
1. Genre Dominance: Before outlier removal, the "Sandbox" and "Action" genres dominated sales due to outliers like Minecraft and GTA V.
2. Impact of Outliers: Removing extreme outliers (games with >60M sales) provided a clearer view of "average" market performance, significantly lowering the standard deviation.
3. User Scores: There is a weak positive correlation between User Scores and Global Sales, suggesting that while quality matters, other factors (marketing, brand) drive sales.

 Challenges & Decisions
Missing Data: Several games had missing 'User_Score' values. I decided to fill these with the mean score to preserve the rows for sales analysis.
Outliers: The dataset contained massive outliers (e.g., Minecraft). I used the IQR method to remove them, which was necessary to prevent skewed statistical results.