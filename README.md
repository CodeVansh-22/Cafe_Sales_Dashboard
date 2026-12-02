# ☕ Cafe Sales Performance Dashboard 

> **💡 Quick Tip:** Post ke saath apne **`Cafe_Dashboard`** sheet ka ek crisp screenshot (KPIs + Charts + Slicers) aur optional carousel slides zaroor attach karein taaki engagement badhe.

---

## 📋 Copy-Paste Ready Post

Excited to share my latest End-to-End Excel Data Analytics Project: **Cafe Sales Performance Dashboard**! ☕📊

Turning **10,000 rows** of messy, real-world sales records into an interactive, decision-ready dashboard required a structured workflow—from raw data profiling to dynamic visual storytelling.

Here is the exact step-by-step process I followed:

### 1️⃣ Data Profiling & Transformation (Power Query)
I started with an 8-column raw dataset (`Transaction ID`, `Item`, `Quantity`, `Price Per Unit`, `Total Spent`, `Payment Method`, `Location`, and `Transaction Date`) filled with real-world inconsistencies:
* **Categorical Cleaning:** Replaced all `"ERROR"`, `"UNKNOWN"`, and blank entries in columns like `Item`, `Payment Method`, and `Location` with a standardized `"Unknown"` label to preserve record counts without dropping rows.
* **Numerical Imputation:** Handled `"ERROR"` and unknown values in `Quantity`, `Price Per Unit`, and `Total Spent` by replacing them with the **Median**—preventing skew from extreme outliers.
* **Date Standardization:** Converted invalid/missing `Transaction Date` entries using a placeholder date in **2026** so historical **2023** monthly and quarterly sales trends remain completely undistorted.

### 2️⃣ Data Modeling & Pivot Analysis
* Built a dedicated **Date Table** (`Year`, `Month`, `Quarter`, `Day Name`) and linked it to the cleaned dataset.
* Engineered multiple **Pivot Tables** to analyze Product Performance, Payment Preferences, In-Store vs. Takeaway splits, and Transaction Size segments (`Small`, `Medium`, `Large`).

### 3️⃣ Interactive Dashboard & Connected Slicers
* Designed dynamic **KPI Cards** tracking:
  * **Total Revenue:** ₹88,652.5
  * **Total Units Sold:** 30,271
  * **Total Transactions:** 10,000
  * **Average Order Value (AOV):** ₹8.87
  * **Sales Mismatch %:** 13.58%
* Built interactive **Slicers** (`Item`, `Payment Method`, `Location`) and a **Timeline Filter**, connecting every single slicer across all charts via Report Connections for seamless drill-down analysis.

### 💡 Key Business Insights & Recommendations
* **Top Performers:** **Salad** generated the highest revenue (~₹16.86K), while **Coffee** led in volume (3,551 units sold).
* **Peak Period:** **Q2** recorded the strongest quarterly performance, with **June** leading monthly revenue.
* **Actionable Strategy:** Recommended launching a *"Healthy Combo"* (Salad + Beverage), offering 5% cashback on **Digital Wallets** (most preferred payment mode), and introducing a *"Buy 3 Items, Get 1 Cookie Free"* bundle to lift AOV.

**Projects > Certificates** — always focused on solving messy data quality challenges and translating numbers into real business decisions! 🚀

Would love to hear your thoughts or feedback on this workflow! 👇

#DataAnalytics #MicrosoftExcel #PowerQuery #DataVisualization #DashboardDesign #BusinessAnalytics #DataCleaning #PivotTables #PortfolioProject #DataAnalyst

---

## ✅ Pre-Post Checklist (Interactive)

- [ ] **Dashboard Screenshot:** Full-screen high-resolution image of `Cafe_Dashboard` attached
- [ ] **Slicer Demo (Bonus):** 10-second screen recording showing slicers dynamically updating all graphs
- [ ] **First Comment:** Add a link to your GitHub/Google Drive portfolio file in the first comment
- [ ] **Formatting Check:** Remove Markdown symbols (`**`, `###`, `` ` ``) if pasting directly into LinkedIn's plain-text editor (or use a LinkedIn Unicode bold formatter)
