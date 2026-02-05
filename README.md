# 📘 Enterprise IT Support Ticket Analysis Project

## 📝 Description  
This project focuses on **data cleaning, preprocessing, exploratory data analysis (EDA), and dashboard creation** for an **Enterprise IT Support Ticket dataset** using **Python and Power BI**.  
The goal of this analysis is to understand ticket patterns, SLA breaches, resolution efficiency, and operational bottlenecks to support **data-driven decision making** in IT support operations.

---

## ⚙️ Getting Started  

### 🔧 Dependencies  
- Python 3.9+  
- Google Colab / Jupyter Notebook  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Power BI Desktop  
- GitHub (for version control)

---

### 💻 Installing  
1. Clone or download this repository.  
2. Upload the dataset CSV file to Google Colab or local environment.  
3. Open the Python notebook (`.ipynb`) in Google Colab.  
4. Run the cells sequentially for data cleaning, EDA, and analysis.  
5. Open Power BI and load the cleaned dataset for dashboard creation.

---

## ▶️ Executing Program  

### 🚀 How to Run  
1. Load the dataset using Pandas.  
2. Perform **Stage 1 – Dataset understanding and basic EDA**.  
3. Perform **Stage 2 – Data cleaning and preprocessing**.  
4. Perform **Stage 3 – Exploratory Data Analysis (EDA) with visualizations**.  
5. Build an interactive **Power BI dashboard** using the processed dataset.  
6. Review insights and business recommendations from the final report.

### 🧩 Example Code  
```python
import pandas as pd

df = pd.read_csv("it_support_ticket_enterprise_bigdata.csv")
df.head()
