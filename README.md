# Food_Delivery_Project

# 🛵 Food Delivery Time Prediction & Power BI Dashboard

## 📌 Project Overview
This end-to-end Data Science & Business Intelligence project analyzes 41,000+ food delivery records to identify key factors causing delivery delays and predicts delivery duration (`Time_taken (min)`) using Machine Learning.

## 🛠️ Tools & Technologies
- **Python:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn
- **Business Intelligence:** Power BI Desktop

## 📊 Key Findings
- **Rider Ratings:** Delivery partners rated **4.5+** complete orders **10–12 minutes faster** on average than lower-rated riders.
- **Distance Calculation:** Engineered `Distance_km` using the **Haversine formula**; delivery time rises from ~23 mins for short trips to ~32 mins at 20 km.
- **Traffic & Weather:** Heavy traffic ("Jam") increases median delivery times past 30 minutes, whereas sunny weather and good vehicle conditions speed up delivery.

## 🤖 Machine Learning Results (Random Forest Regressor)
- **R² Accuracy Score:** `0.831`
- **Mean Absolute Error (MAE):** `±3.09 minutes`
- **Top Predictors:** Rider Ratings (23.2%), Multiple Deliveries (13.6%), Traffic Density (12.2%), Distance in km (11.2%), and Rider Age (9.3%).

## 📈 Visualizations & Dashboard

### Power BI Interactive Dashboard
![Power BI Dashboard](powerbi_dashboard.png)

### Feature Importance (ML Model)
![Feature Importance](feature_importance.png)

### Exploratory Data Analysis (Python)
![Python Dashboard](food_delivery_dashboard.png)
