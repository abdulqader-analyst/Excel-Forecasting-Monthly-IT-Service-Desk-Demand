# Excel-Forecasting-Monthly-IT-Service-Desk-Demand
Forecasting monthly IT service desk tickets with regression, Holt-Winters and naive models. Shows why a single trend line fails after a client-driven structural break. Synthetic data, built in Excel.

---
## 📁 Repository Structure
 
```
Forecasting-Monthly-IT-Service-Desk-Demand/
├── Dataset
|    └── Raw Data
├── Doc
|    |── Problem Statement and Solution to Approach
|    └── Report ( Documentation )
├── Excel Workbook (Workplace)
├── Images
├── LICENSE
└── READMe
```

## 🎯 Problem Statement
 
A shared IT service desk needs to plan its **analyst rota**. The desk manager wants to know **how many new tickets to expect each month**.
 
- Too few analysts → tickets pile up in the queue
- Too many analysts → unnecessary cost
 
In **November 2019**, a second client organisation moved onto the desk, so ticket volume changed abruptly. The key questions:
 
1. How do you **record** that event in a model?
2. Would a **single trend line** tell the manager what happened?
3. Which forecasting method is most useful for rota planning?
 
---
 
## 🏆 Key Findings
 
| Finding | Result |
|---|---|
| **Biggest driver of demand** | Client 2 onboarding: **~+140 tickets/month** (about **+50%**) |
| **Average tickets before → after Client 2** | **289.9 → 435.2** |
| **Seasonality** | **Weak.** Month effects range only a few tickets either side of average |
| **Underlying trend (within each period)** | **Weak.** Volume is essentially flat between the step changes |
| **Best model (MAD and MAPE)** | **M3: Trend + Client 2 step + month effects** |
| **Best accuracy** | **MAD 15.6 tickets, MAPE 3.31%** over 13 unseen months |
| **Single trend line (M1)** | Misleading: it spreads the jump into a slow ramp (~2.9 tickets/month growth), which is **not** what happened |
 
---
 
## 🗂️ Dataset
 
- **Type:** Synthetic (simulated) monthly counts of new support tickets (email and phone) for a **fictional organisation**
- **Period:** January 2016 – August 2022 (**80 months**)
- **Known event:** Client 2 joined on **1 November 2019**
- **Data issues built in:** swapped day/month dates and **3 missing months**
- **Privacy:** no real organisation or personal data
 
---
 
## 🧹 Data Pre-processing
 
| Step | What was done |
|---|---|
| **Date fix** | Day and month were swapped in the raw dates; corrected with an Excel `DATE` formula |
| **Missing values** | 3 months (Feb 2018, Mar 2019, Apr 2019) filled by **linear interpolation** |
| **Outlier check** | **Z-scores calculated within each period** (before and after Client 2), since one overall mean would flag the whole post-jump period. Range −2.12 to +2.13, so **no data removed** |
| **Train/test split** | **Chronological:** train Jan 2016 – Jul 2021 (67 months), test Aug 2021 – Aug 2022 (13 months). No shuffling |
 
### 🛠️ Feature Engineering
- **`t`:** month counter (captures trend)
- **`Client2`:** **step dummy** (0 before Nov 2019, 1 from Nov 2019)
- **Month dummies:** Feb–Dec (January is the baseline)
 
---
 
## 🔍 Exploratory Data Analysis
 
Visuals included in the report:
 
- Full time series (Jan 2016 – Aug 2022) showing the **level shift**
- Average tickets by year
- Seasonal profile (average deviation from each period's mean)
- Summary statistics by period
 
| Statistic | All training | Before Client 2 | After Client 2 |
|---|---|---|---|
| Months | 67 | 46 | 21 |
| Mean | 335.4 | 289.9 | 435.2 |
| Std. deviation | 70.6 | 20.7 | 16.5 |
| Coefficient of variation | 21.1% | 7.1% | 3.8% |
 
**Insight:** most of the variation comes from the **single jump**, not from month-to-month movement. Within each period, the series is quite stable.
 
---
 
## 🤖 Models
 
| Model | Description |
|---|---|
| **M1** | Linear trend only |
| **M2** | Linear trend + **Client 2 step** |
| **M3** | Linear trend + Client 2 step + **month effects** |
| **M4** | **Holt-Winters** additive (level, trend, seasonality) |
| **Naive** | Next month = last month's actual (baseline) |
 
**Method notes**
- Regression coefficients were verified with Excel's `LINEST`.
- Holt-Winters parameters were optimised with **Solver** on training data only (α = 0.677, β = 0, γ = 0.553).
- **All parameters were estimated on data through July 2021 and held fixed** during the test period.
- Forecasts are **one month ahead**: each month is forecast before its actual is known. Holt-Winters and Naive then update with the actual.
 
---
 
## ✅ Validation Results (13 unseen months)
 
| Model | MAD | MAPE | MSE |
|---|---|---|---|
| M1 Linear trend | 17.8 | 3.89% | 581.5 |
| M2 Trend + step | 16.7 | 3.56% | 577.0 |
| **M3 Trend + step + season** | **15.6** 🥇 | **3.31%** 🥇 | 572.1 |
| M4 Holt-Winters | 19.7 | 4.33% | 572.4 |
| Naive | 18.2 | 3.95% | **526.0** 🥇 |
 
- **MAD:** average miss in tickets
- **MAPE:** average miss as a % of actual
- **MSE:** average squared miss (penalises large misses)
 
📌 **Biggest miss:** December 2021 (actual **501** tickets). No model predicted the spike (M3 was off by 61).
 
*(Add your chart here: `![Forecast vs Actual](images/forecast_vs_actual.png)`)*
 
---
 
## 💡 Would a Single Trend Line Be Enough?
 
**No.** M1 treats the jump as a slow upward slope (about **+2.9 tickets/month**), which fits the training data poorly (R² ≈ **62%** vs **93%** for the step models). Once the Client 2 step is modelled, the real trend within each period is only about **0.2 tickets/month**.
 
A manager using M1 would believe demand is climbing steadily and might **over-hire**, when the truth is a **one-off level shift**.
 
---
 
## 🧭 Business Recommendations
 
1. **Use M3 as the base forecast** for rota planning (e.g. ~436 tickets for Sep 2022).
2. **Add a buffer of about one MAD (≈16 tickets)** to cover typical misses.
3. **Keep a Plan B** (overtime or on-call staff) for spikes. The biggest miss was 61 tickets.
4. **Be extra careful in December/January**, but one year of spikes is not proof of a pattern.
5. **Refit the model regularly** and **add a new step dummy** whenever a client joins or leaves.
 
---
 
### Excel workbook guide
| Sheet | Contents |
|---|---|
| Summary | Key facts and model scorecard |
| Raw_Data | Original synthetic data |
| Clean_Data | Date fix, gap filling, step dummy, z-scores |
| EDA | Summary tables |
| Features | Regression variables |
| Holt-Winters | Smoothing model and Solver settings |
| R-Models | Coefficients, forecasts and training fit |
| Result | Errors, MAD, MAPE, MSE and ranks |
| Charts | Dashboard charts |
 
---
 
## 🧰 Skills Demonstrated
 
`Time Series Forecasting` · `Exploratory Data Analysis` · `Data Cleaning` · `Feature Engineering` · `Multiple Regression` · `Dummy Variables / Structural Breaks` · `Holt-Winters Exponential Smoothing` · `Solver Optimisation` · `Model Validation (MAD, MAPE, MSE)` · `Excel (LINEST, Solver, Charts)` · `Business Communication`
 
---
 
## 🌟 About me
 
**Mohammed Abdul Qader** · [LinkedIn](https://www.linkedin.com/in/abdul-qader-analyst/) · [GitHub](https://github.com/abdulqader-analyst)
 
*Data is simulated for a fictional organisation. No real client or personal information is used.*
