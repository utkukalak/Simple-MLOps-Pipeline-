
---

# 📘 APS02 – MLOps Assignment

This project implements a simple **MLOps pipeline** for training and predicting store sales using PostgreSQL and Python.  

---

---
## 🛠️ Tasks

### **Task 1 – Training Query**
- Query aggregates **daily sales per store**.  
- Data covers the last year (excluding “today”) or the last available date in the dataset.  
- Features used: `store_id, year, month, day, weekday`.  
- Target: `total_sales`.

### **Task 2 – Exporting Predictions**
- The model predicts **from the current day to the next 6 days** (7 days total).  
- For each store, features are generated and predictions (`y_hat`) are made.  
- Old predictions are cleared (`TRUNCATE`) before inserting new ones.  
- Predictions are stored in:  
  `sales_analytics.scoring_ml_utkukalak`.

### **Task 3 – Training View**
- Training query was moved into a **database view**:  
  `sales_analytics.view_abt_train_utkukalak`.  
- This centralizes the logic inside PostgreSQL.  
- Now `data/train.sql` just selects explicit columns from this view (no `SELECT *`).

---
