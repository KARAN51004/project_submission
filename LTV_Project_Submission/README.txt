
LTV Project Outputs
Generated on: 2025-08-25T10:39:19.235071

Files:
- customer_ltv_predictions.csv : Customer-level features + predicted_12m_LTV + ltv_segment
- rf_ltv_model.pkl : Pickled RandomForest model + scaler + features list

Model evaluation (test set):
- MAE: 40.30
- RMSE: 51.16

How to use the model:
Load rf_ltv_model.pkl (contains dict with keys: model, scaler, features).
Prepare a DataFrame with the same features in the same order, scale with scaler.transform, then call model.predict().
