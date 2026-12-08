# Nigerian Retail & Dispatch Operations Optimizer (Maraba–Abuja vs. Lagos)

An end-to-end **Pandas** and **NumPy** data analysis project modeling retail POS operations and last-mile dispatch logistics across the **Maraba–Garki (Abuja)** and **Ikeja–Lekki (Lagos)** corridors.

## Key Findings
* **Hold-Up Fuel Drain:** `Maraba_to_Garki_Dispatch` suffers the highest idle fuel burn during peak rush hour (6–9 AM and 4–8 PM), significantly cutting into delivery margins.
* **Top Performing Unit:** `Maraba_Supermarket_POS` generates the highest total net profit by avoiding expressway gridlock while maintaining steady transaction volume.
* **E10 Fuel Savings:** Switching Maraba Supermarket generators from regular Petrol (**₦1,190/L**) to E10 Petrol (**₦1,080/L**) boosts average net profit to **₦24,432 per shift**.

## Tools & Techniques Used
* **NumPy:** Synthetic dataset simulation (`np.random`), conditional pricing and rush-hour modeling (`np.where`, `np.select`), and vectorized cost-savings math (`np.subtract`).
* **Pandas:** Missing data imputation using group medians (`groupby().transform()`), multi-metric aggregations, and route performance comparisons.
* **Matplotlib:** Visual comparison of gridlock fuel losses and fuel-type profitability.
