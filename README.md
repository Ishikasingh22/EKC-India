# 🌿 Environmental Kuznets Curve — India (1990–2022)

## 📌 Overview
This project empirically tests the **Environmental Kuznets Curve (EKC) hypothesis** 
for India using World Bank data from 1990 to 2022.

The EKC hypothesis suggests that as a country's income grows, pollution first 
**increases**, then after reaching a turning point, begins to **decrease** — 
forming an inverted-U shaped curve.

---

## ❓ Research Question
> *Does India follow the Environmental Kuznets Curve pattern between 
> CO₂ emissions and GDP per capita?*

---

## 📊 Data
| Variable | Indicator | Source |
|---|---|---|
| CO₂ per capita | EN.ATM.CO2E.PC | World Bank Open Data |
| GDP per capita | NY.GDP.PCAP.KD | World Bank Open Data (constant 2015 USD) |

- **Country:** India
- **Period:** 1990 – 2020
- **Frequency:** Annual

---

## 🔬 Methodology
The standard log-log quadratic model was estimated using OLS regression:
```
ln(CO₂) = β₀ + β₁·ln(GDP) + β₂·ln(GDP)² + ε
```

- If **β₂ < 0** and significant → inverted-U shape → EKC confirmed
- **Turning point** calculated as: GDP\* = exp(−β₁ / 2β₂)

---

## 📈 Results

| Parameter | Value |
|---|---|
| β₁ (ln GDP) | 33.38 ✅ significant |
| β₂ (ln GDP²) | −2.47 ✅ significant |
| R² | 0.822 |
| Adjusted R² | 0.810 |
| Turning Point GDP\* | $850.88 (2015 USD) |

### Key Findings
- **β₂ is negative and statistically significant** → EKC hypothesis is confirmed for India
- The model explains **82.2%** of the variation in CO₂ emissions
- India's **turning point** is estimated at a GDP per capita of **$850.88**
- Since India's current GDP per capita is well above this threshold, 
  CO₂ emissions are expected to **decline with further economic growth**

---

## ⚠️ Limitations
- **Durbin-Watson = 0.778** → presence of autocorrelation in residuals
- Residuals are non-normal (Jarque-Bera test significant)
- Analysis covers a **single country** — results may not generalize
- Only **CO₂** is used as the pollution indicator; other pollutants may differ
- The turning point of $850.88 appears low compared to the observed 
  peak in the data (~$1,100–$1,200), likely due to autocorrelation


---

## 🛠️ Libraries Used
| Library | Purpose |
|---|---|
| `pandas` | Data loading and manipulation |
| `numpy` | Mathematical operations |
| `matplotlib` | Plotting and visualization |
| `statsmodels` | OLS regression and diagnostics |

---


## 📁 Repository Structure
```
EKC-India/
│
├── data/                        # raw CSV files from World Bank
├── outputs/                     # all saved plots
├── ekc_analysis.ipynb           # main analysis notebook
├── requirements.txt             # required Python libraries
└── README.md                    # project description
```

---

## 👤 Author
**Ishika**  
Economics Student  
[Madras School of Economics]  
