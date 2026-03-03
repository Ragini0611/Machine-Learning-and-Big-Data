Project Overview

This project presents a large-scale machine learning analysis for predicting and analysing urban crime patterns using the Crimes – 2001 to Present dataset from the City of Chicago Open Data Portal. The study addresses a real-world big data analytics problem involving structured crime records containing attributes such as date, time, primary crime type, location description, arrest status, and geographical coordinates. With a dataset exceeding 1GB and comprising multiple features, the task represents a high-volume classification problem requiring scalable data processing and distributed analytical techniques.

The primary objective of this project is to develop a scalable machine learning framework capable of processing large crime datasets, comparing multiple algorithms, and generating actionable insights for data-driven decision-making. Four classification techniques were implemented: Logistic Regression, Random Forest, Gradient Boosting, and XGBoost. Logistic Regression was used as a baseline model, while ensemble-based methods were applied to improve predictive performance and model stability. Comparative evaluation demonstrated that tree-based ensemble methods achieved stronger predictive accuracy and robustness across multiple performance metrics.

Technical Implementation

The complete analytical workflow was implemented in Google Colab using Python. The project pipeline includes data ingestion, schema inspection, data cleaning, feature engineering, encoding of categorical variables, and model training. Temporal features such as year, month, and hour were engineered to capture crime trends and improve classification performance.

Distributed processing concepts and computational optimization strategies were considered to address big data challenges including memory usage, storage efficiency, and processing scalability. Model evaluation was conducted using Accuracy, F1-score, AUC, and R² metrics. Cross-validation techniques were applied to enhance model generalisation and reduce overfitting. Experimental findings indicated that ensemble methods outperformed the baseline model in predictive stability and overall performance.

Visualization and Dashboards

Four interactive Tableau dashboards were developed to support analytical interpretation and strategic insights:

Data Quality and Pipeline Monitoring

Model Performance and Feature Importance

Business Insights and Crime Trend Analysis

Scalability and Cost Analysis

These dashboards provide interactive visual exploration of crime patterns, model outcomes, and system performance, demonstrating a complete end-to-end big data analytics solution integrating machine learning and business intelligence.
