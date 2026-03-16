# Supply Chain Management - Delivery & Profit Prediction

## Project Description
Traditional machine learning models in supply chain management often act as "black boxes." They can predict 'what' will happen—like a delayed shipment—but they cannot explain 'why'. 

Using the DataCo Global dataset, this project builds machine learning models to predict two critical business metrics: **Late Delivery Risk** and **Order Profitability**. The core novelty of this project is the integration of Explainable AI (SHAP). By applying SHAP to our models, we translate raw predictions into transparent, human-readable insights. This allows businesses to see exactly which factors (e.g., lead times, shipping modes) are driving a delay or profit loss, enabling them to make proactive decisions.

## Models & Performance
* **Late Delivery Risk:** Random Forest Classifier achieving 72.4% accuracy.
* **Order Profitability:** Random Forest Regressor achieving a 0.998 R-squared score.

## Included Files
* `supplychain.ipynb`: The Python code covering data ingestion, feature engineering, model training, and SHAP visualizations.

## Tech Stack
Python, Scikit-Learn, LightGBM, SHAP, Pandas
