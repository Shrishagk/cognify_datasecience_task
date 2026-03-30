Restaurant Data Analysis & Predictive Modeling  
---
### Cognifyz Technologies – Data Science Internship Project

---

## 📌 Overview
This project focuses on analyzing a restaurant dataset to extract insights, perform data preprocessing, and build machine learning models to predict restaurant ratings.

The workflow includes:
- Data Exploration & Cleaning
- Descriptive & Geospatial Analysis
- Feature Engineering
- Predictive Modeling
- Customer Preference Analysis
- Data Visualization

---

## 📂 Dataset Description
The dataset contains information about restaurants, including:
- Location (City, Latitude, Longitude)
- Cuisines offered
- Pricing information
- Customer engagement (Votes)
- Ratings (Target Variable)

---

## 🎯 Objectives

### 🔹 Level 1
- Data Exploration and Preprocessing  
- Descriptive Analysis  
- Geospatial Analysis  

 

### 🔹 Level 3
- Predictive Modeling (Regression)  
- Customer Preference Analysis  
- Data Visualization  

---

##  Technologies Used
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  

---

## 🧹 Data Preprocessing
- Handled missing values (e.g., Cuisines column)
- Converted categorical features into numerical format
- Extracted **Main Cuisine** from multiple cuisines
- Created additional features like:
  - Number of cuisines per restaurant
- Removed unnecessary columns to optimize dataset

---

## 📊 Exploratory Data Analysis

### Key Insights:
- Most restaurants fall in the **3.0 – 4.5 rating range**
- Urban cities dominate the dataset distribution
- Some cuisines are significantly more popular than others

---

## 🌍 Geospatial Analysis
- Visualized restaurant locations using latitude and longitude
- Identified concentration of restaurants in major cities
- Observed that location has **limited direct impact** on ratings

---

## 🤖 Predictive Modeling

### Models Implemented:
- Linear Regression  
- Decision Tree Regressor  
- Random Forest Regressor  

### 📈 Model Performance:

| Model              | MSE     | R² Score |
|-------------------|--------|---------|
| Linear Regression | 0.0433 | 0.8598  |
| Decision Tree     | 0.0714 | 0.7690  |
| Random Forest     | 0.0389 | 0.8743  |

### ✅ Best Model:
**Random Forest Regressor**
- Highest R² Score
- Lowest error
- Best generalization

---

## 🍜 Customer Preference Analysis
- Identified most popular cuisines based on **votes**
- Analyzed average ratings across cuisines
- Observed:
  - Some cuisines are popular but not highly rated
  - Some cuisines are highly rated but less popular

---

## 📉 Data Visualization
Created multiple visualizations:
- Rating distribution (Histogram)
- Cuisine vs Rating (Bar plots)
- City vs Rating
- Votes vs Rating (Scatter plot)
- Price Range vs Rating (Box plot)
- Correlation Heatmap

---

## 🔍 Key Findings
- **Votes strongly influence ratings**
- **Random Forest performs best for prediction**
- Customer preferences vary significantly across cuisines
- Price range has a moderate impact on ratings
- Location influences availability, but not strongly ratings


---

## 🚀 Conclusion
This project demonstrates end-to-end data science workflow:
- From raw data → insights → predictive modeling  
- Highlights the importance of feature engineering  
- Provides actionable insights into customer behavior  

---

## 👤 Author
**Shrisha G K**  
Data Science Intern – Cognifyz Technologies  

--- 
