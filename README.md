# 📊 AAL Sales Analysis — Q4 2020

End-to-end sales analysis and visualization project using Python, Pandas, Matplotlib, and Seaborn to analyze Q4 2020 sales performance of **Australian Apparel Limited (AAL)**.

---

## 📁 Project Structure

```
Sales_Analysis/
│
├── data/
│   └── AusApparelSales4thQrt2020.csv    # Raw sales dataset
├── notebook/
│    └── Sales_Analysis.ipynb            # Main Jupyter Notebook 
├── report/
│   └── Sales_Analysis_Report.pdf        # Detailed report
├── LICENCE                              # Project license
├── README.md                            # Project documentation
└── requirements.txt                     # Python dependencies

```

---

## 📌 Objectives

- Clean and preprocess raw retail sales data
- Identify top and bottom performing customer groups and states
- Analyse time-of-day, daily, weekly, and monthly sales trends
- Visualise insights for the Sales & Marketing team
- Generate data-driven recommendations for business expansion

---

## 🗂️ Dataset

| Field        | Description                                       |
|--------------|---------------------------------------------------|
| `Date`       | Transaction date (Oct–Dec 2020)                   |
| `Time`       | Period of day — Morning, Afternoon, Evening       |
| `State`      | Australian state (NSW, VIC, QLD, SA, WA, TAS, NT) |
| `Group`      | Customer segment — Kids, Men, Women, Seniors      |
| `Unit`       | Number of units sold                              |
| `Sales`      | Revenue value (AUD)                               |

- **Total Records**: 7,560 rows
- **Period:** 01 October 2020 – 31 December 2020

---

## ⚙️ Environment Setup

### Prerequisites

- [Anaconda](https://www.anaconda.com/download) installed
- [VS Code](https://code.visualstudio.com/) with the **Python** and **Jupyter** extensions

### Step-by-Step Setup


**Step 1 — Clone the Repository**
Open Anaconda Prompt and run:
```bash
1.  git clone https://github.com/KirtiGuriyan/Sales-Analysis.git
2.  cd Sales-Analysis
```

**Step 2 — Create the Conda Environment and activate it. Then open the directory in your vs code.**
```bash
1. conda create -n sales_eda python=3.11 -y
2. conda activate sales_eda
3. code .
```

**Step 3 — Select the Python Interpreter in VS Code**
```bash
1. Press Ctrl + Shift + P
2. Type Python: Select Interpreter
3. Choose sales_eda (Python 3.11) from the list
```

**Step 4 —Install Dependencies and Register Kernel**
Open a Bash terminal in VS Code and run:
```bash
1. conda activate sales_eda
2. pip install -r requirements.txt
3. pip install ipykernel
4. python -m ipykernel install --user --name sales_eda --display-name "Python (Sales EDA)"
```

**Step 5 — Open the notebook**
```bash
1. Open Sales_Analysis.ipynb in VS Code.
2. Select the  Kernel, choose Python (Sales EDA).
```

---

## 🧰 Libraries Used

| Library        | Purpose                                      |
|----------------|----------------------------------------------|
| `pandas`       | Data loading, cleaning, and aggregation      |
| `matplotlib`   | Base plotting engine                         |
| `seaborn`      | Statistical data visualisation               |
| `scikit-learn` | Data normalisation (MinMaxScaler)            |
| `ipykernel`    | Jupyter kernel support for the conda env     |

---

## 🔬 Analysis Steps

### 1. Data Wrangling
- Checked for missing values using `isna()` and `notna()`
- Applied `dropna(how='all')` to remove fully empty rows
- Used mean imputation for any missing `Sales` values
- Normalised `Sales` and `Unit` columns to `[0, 1]` using `MinMaxScaler`
- Aggregated state-wise sales using `groupby()`

### 2. Descriptive Analysis
- Computed mean, median, mode, std, and percentiles with `describe()` and `mode()`
- Identified top group: **Men** | lowest group: **Seniors**
- Identified top state: **VIC** | lowest state: **WA**
- Extracted weekly, monthly, and quarterly time features

### 3. Data Visualisations
- **Histplot** — Sales & Units distribution post-normalisation
- **Boxplot** — Statistical spread and outlier detection
- **Grouped Barplot** — State-wise sales by customer group
- **Grouped Barplot** — Group-wise sales by state
- **Boxplot with % labels** — Time-of-day sales analysis
- **Line & Bar plots** — Daily, weekly, monthly, quarterly trends

---

## 📈 Key Findings

- **VIC** is the highest-performing state (635.97 normalised); **WA** the lowest (106.37)
- **Men** is the top customer group; **Seniors** the lowest — though all groups are within ~2.3% of each other
- Sales are nearly equal across **Morning (33.6%)**, **Afternoon (33.5%)**, and **Evening (32.9%)**
- **December** is the strongest month (+57% vs November), driven by the holiday season
- **Week 40** is the weakest week; **Weeks 50–53** are the strongest

---

## 💡 Recommendations

1. **Increase investment** in VIC and NSW — they drive over 57% of Q4 sales
2. **Run targeted campaigns** in WA, NT, and TAS to close the performance gap
3. **Stock up by mid-November** to fully capitalise on the December spike
4. **Develop a Seniors loyalty programme** to grow the lowest-performing segment
5. **Distribute staffing and promotions evenly** across all time slots

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
