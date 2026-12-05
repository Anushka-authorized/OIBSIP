# 📱 Google Play Store Analysis

## 📌 Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on the Google Play Store dataset to understand app market trends, user ratings, pricing strategies, installation patterns, and customer sentiment.

The analysis transforms raw app marketplace data into meaningful insights that can help developers understand competition, user preferences, and opportunities for improvement.

## 🎯 Objectives

- Clean and preprocess real-world Google Play Store datasets.
- Analyze app categories and market saturation.
- Explore app ratings and user satisfaction.
- Investigate relationships between app size and installations.
- Compare free and paid applications.
- Analyze app pricing and theoretical revenue estimates.
- Perform sentiment analysis on user reviews.
- Identify positive, negative, and neutral user feedback.
- Generate actionable insights for app developers.

## 📂 Project Structure

```text
DataAnalytics-L2-GooglePlayStoreAnalysis/
│
├── Google_Play_Store_Analysis.ipynb
├── googleplaystore.csv
├── googleplaystore_user_reviews.csv
└── README.md
```

## 📊 Datasets

The project uses two datasets:

### 1. Google Play Store Apps
Contains information about applications, including:
- App Name
- Category
- Rating
- Reviews
- Size
- Installs
- Type
- Price
- Content Rating
- Genres

### 2. Google Play Store User Reviews
Contains user feedback and sentiment-related information, including:
- App Name
- Translated Review
- Sentiment
- Sentiment Polarity
- Sentiment Subjectivity

**Dataset Source:** [Google Play Store Apps Dataset — Kaggle](https://www.kaggle.com/datasets/lava18/google-play-store-apps)

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- VADER Sentiment Analysis
- Jupyter Notebook

## 🔍 Project Workflow

### 1. Data Loading
Loaded app information and user reviews into separate Pandas DataFrames.

### 2. Data Cleaning
- Removed duplicate records.
- Handled missing values.
- Corrected data types.
- Converted installation counts into numeric values.
- Cleaned app prices.
- Converted app sizes into MB.
- Removed malformed dataset records.

### 3. Exploratory Data Analysis
- Category-wise app distribution.
- Market saturation analysis.
- Rating distribution.
- Average rating by category.
- App size versus installations.
- Free versus paid app comparison.
- Paid app pricing analysis.
- Estimated revenue analysis.

### 4. Sentiment Analysis
Applied VADER sentiment analysis to user reviews to classify feedback into:

- Positive
- Negative
- Neutral

### 5. Category-wise Sentiment Analysis
Compared sentiment proportions across app categories to understand customer satisfaction patterns.

### 6. Interactive Visualization
Created interactive visualizations using Plotly to explore category-level trends.

## 📈 Key Analysis Areas

| Analysis | Purpose |
|---|---|
| Category Distribution | Understand market competition |
| Ratings Analysis | Explore user satisfaction |
| App Size vs Installs | Investigate size-install relationships |
| Free vs Paid Apps | Compare app business models |
| Pricing Analysis | Understand paid application pricing |
| Revenue Estimation | Explore theoretical revenue patterns |
| Sentiment Analysis | Understand user feedback |
| Category Sentiment | Compare sentiment across app categories |

## 💡 Business Applications

The analysis can help app developers:

- Identify highly competitive categories.
- Explore categories with relatively fewer applications.
- Understand user satisfaction patterns.
- Evaluate pricing trends.
- Identify recurring negative feedback.
- Make data-informed product improvement decisions.

## ⚠️ Limitations

- The dataset represents a historical snapshot of the Play Store.
- Missing values may affect certain analyses.
- VADER may not fully interpret sarcasm or contextual meaning.
- Revenue estimates based on listed price and installs are theoretical approximations, not actual earnings.
- Correlation does not imply causation.

## 🏁 Conclusion

This project demonstrates how Python-based data analytics and sentiment analysis can be used to investigate the Google Play Store ecosystem.

By combining app metadata with user reviews, the analysis explores market competition, app performance, pricing patterns, and user sentiment.

The findings provide a foundation for understanding marketplace trends and supporting data-driven decisions for application developers.

## 👩‍💻 Author

Anushka Vinchurkar

---

⭐ If you find this project interesting, feel free to explore the notebook and analysis.
