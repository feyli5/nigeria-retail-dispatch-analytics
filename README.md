# Nigerian Retail & Dispatch Operations Optimizer (Maraba–Abuja vs. Lagos)

An end-to-end **Pandas** and **NumPy** data analysis and predictive modeling project simulating retail POS operations and last-mile dispatch logistics across the **Maraba–Garki (Abuja)** and **Ikeja–Lekki (Lagos)** corridors.

## Key Findings & Business Recommendations
* **Hold-Up Fuel Drain:** `Maraba_to_Garki_Dispatch` suffers the highest idle fuel burn during peak rush hour (6–9 AM and 4–8 PM), significantly cutting into delivery profit margins.
* **Top Performing Unit:** `Maraba_Supermarket_POS` generates the highest total net profit by avoiding expressway gridlock while maintaining steady transaction volume.
* **E10 Fuel Savings:** Switching Maraba Supermarket generators from regular Petrol (**₦1,190/L**) to E10 Petrol (**₦1,080/L**) boosts average net profit to **₦24,432 per shift**.
* **Predictive Cost Forecasting:** Using linear regression (`np.polyfit`), a 15-minute delay costs roughly **₦4,593** in fuel, whereas a severe **90-minute Maraba–Nyanya hold-up** spikes fuel expenses past **₦8,800** per trip—justifying a peak-hour delivery surcharge.

## Tools & Techniques Used
* **NumPy:** Synthetic dataset simulation (`np.random`), conditional pump pricing and rush-hour modeling (`np.where`, `np.select`), vectorized cost-savings math (`np.subtract`), and linear regression forecasting (`np.polyfit`).
* **Pandas:** Missing data imputation using group medians (`groupby().transform()`), multi-metric aggregations, and route performance comparisons.
* **Matplotlib:** Comparative bar charts for gridlock losses and fuel profitability, plus a regression scatter plot visualizing predicted fuel costs.

## Notebook Structure
* **`nigeria_business_project.ipynb`**: Full end-to-end workflow including synthetic data generation, missing-value cleaning, business profitability analysis, visualizations, and the NumPy fuel cost predictor.
