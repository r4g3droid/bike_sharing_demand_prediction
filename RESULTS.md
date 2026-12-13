# Results and Model Comparison

## Model Performance

The two models were evaluated using the same features and chronological 80:20 train-test split.

| Metric | Linear Regression | Decision Tree (Depth 17) |
|---|---:|---:|
| Training R² | 0.6892 | ~0.91 |
| Testing R² | 0.6306 | ~0.73 |
| Testing MAE | 98.87 | 77.73 |
| Testing RMSE | 134.00 | 114.44 |

The Decision Tree performed better across all three testing metrics, achieving a higher R² and lower prediction errors. However, its larger training-testing gap suggests a greater risk of overfitting.

## Actual vs. Predicted Values

The plots compare predicted rental counts against actual rental counts. Points closer to the diagonal line represent more accurate predictions.

![Actual vs. Predicted Comparison Linear Regression](linear_reg_compare.png)
![Actual vs. Predicted Comparison Decision Tree Regressor](dec_tree_compare.png)

The Decision Tree predictions were generally closer to the actual values. Both models, however, struggled with very low and very high rental counts.

## Residual Analysis

Residuals represent the difference between actual and predicted rental counts.

![Residual Plot Comparison Linear Regression](linear_reg_residue.png)
![Residual Plot Comparison Decision Tree Regressor](dec_tree_residue.png)

Both models showed a tendency to overpredict at lower demand levels and underpredict at higher demand levels. The Decision Tree also displayed horizontal bands because observations in the same leaf node receive identical predictions.

## Conclusion

The Decision Tree Regressor (`max_depth=17`) outperformed Linear Regression on the testing set. Its ability to capture nonlinear relationships likely contributed to its better performance.

However, the larger training-testing gap indicates potential overfitting. The results suggest that the Decision Tree was the stronger model for this dataset and chronological split.
