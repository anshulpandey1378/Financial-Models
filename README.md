# Three-Stage Discounted Cash Flow (DCF) Valuation Models

This repository contains structured **Three-Stage DCF Valuation Models** built in Excel for:

1. Varun Beverages Ltd. (VBL)  
2. Indian Oil Corporation Ltd. (IOCL)  

The objective of these models is to estimate the intrinsic enterprise value of each company using a lifecycle-based valuation framework and compare it with current market enterprise value to assess under/overvaluation.

---

# Valuation Framework

Both companies are valued using a Three-Stage DCF Model:

1. High Growth Phase  
2. Moderate Growth Phase  
3. Stable (Terminal) Growth Phase  

This structure captures the natural transition of a company from aggressive expansion to long-term steady-state operations.

---

# Company 1: Varun Beverages Ltd. (Undervalued)

## Business Overview

Varun Beverages Ltd. is one of the largest PepsiCo franchisees globally, operating in India and international markets including Africa and Nepal. The company benefits from rising beverage consumption, rural penetration, and premiumization trends.

---

## Stage 1: High Growth Phase (2025–2029)

### Method Used:
Excel `FORECAST()` function based on historical revenue and margin trends.

### Rationale:
- Strong historical revenue momentum  
- Geographic expansion  
- Capacity additions and backward integration  
- Operating leverage improvement  
- Urbanization and consumption growth  

### Projections:
- Revenue grows from ₹17,305 Cr (2025) to ₹26,980 Cr (2029)  
- EBIT increases from ₹4,148 Cr to ₹7,389 Cr  

---

## Stage 2: Moderate Growth Phase (2030–2031)

### Method Used:
Moving Average approach to smooth projections.

### Rationale:
- Market stabilization  
- Saturation in Tier-1 cities  
- Margin normalization  
- Balanced, sustainable forecasting  

### Projections:
- Revenue adjusts to ₹24,431 Cr (2030) and ₹25,275 Cr (2031)  
- EBIT moderates but remains stable  

---

## Stage 3: Stable Growth Phase (Terminal – 2032 onward)

### Terminal Growth Rate: 5%

Justified by:
- India’s long-term GDP + inflation expectations  
- Stable PepsiCo partnership  
- Conservative valuation assumptions  

---

## Beta & Cost of Equity

Beta calculated using Excel `SLOPE()` function:

- Dependent Variable: VBL stock returns  
- Independent Variable: NIFTY 50 returns  

CAPM applied:

Cost of Equity = Risk-Free Rate + Beta × Market Risk Premium

---

## Enterprise Value – Varun Beverages

| Component | Value (₹ Cr) |
|------------|--------------|
| PV of High Growth | ₹10,681.84 |
| PV of Moderate Growth | ₹5,172.41 |
| Terminal Value (PV) | ₹2,66,610.88 |
| **Total Enterprise Value** | **₹2,82,465.13** |

Market Enterprise Value: ₹2,54,665.34 Cr  
Implied Upside: 10.92%

### Conclusion:
Intrinsic Value > Market Value  
Varun Beverages appears **Undervalued** under base-case assumptions.

---

# Company 2: Indian Oil Corporation Ltd. (Overvalued)

## Business Overview

Indian Oil Corporation Ltd. is a leading public sector oil refining and marketing company. The valuation incorporates industry cyclicality, capital intensity, and evolving macroeconomic conditions.

---

## Key Assumptions

1. Revenue grows steadily due to demand expansion and infrastructure growth.  
2. EBIT increases with operational efficiency and favorable industry trends.  
3. Effective tax rate of -20% reflects government support or tax incentives.  
4. Capital expenditure remains controlled and strategic.  
5. Negative change in working capital improves free cash flow generation.  
6. Model assumes stable oil prices and gradual shift from high to stable growth.  

---

## Free Cash Flow Trend

FCF increases consistently from:

₹13,301 million (2025)  
to  
₹29,491 million (Terminal Year 2032)

The steady rise in FCF indicates:

- Strong operational efficiency  
- Effective working capital management  
- Long-term value creation potential  

---

## Capital Structure Assumptions

| Growth Phase | Debt | Equity | Rationale |
|--------------|------|--------|-----------|
| High Growth | 25% | 75% | Lower leverage to support expansion and reduce risk |
| Moderate Growth | 45% | 55% | Balanced structure for stability |
| Stable Growth | 55% | 45% | Higher leverage supported by steady cash flows |

---

## Expected Market Return (Rm) Assumptions

| Scenario | Expected Market Return |
|----------|------------------------|
| High Growth | 21% |
| Moderate Growth | 15% |
| Stable Growth | 11% |

These reflect varying macroeconomic expansion conditions across growth phases.

---

## Cost of Debt Assumptions

- High Growth: 11.06%  
- Moderate Growth: 14.98%  
- Stable Growth: 17.18%  

Higher cost of debt in stable phase reflects conservative long-term financing assumptions.

---

## Enterprise Value – IOCL

| Component | Value (₹ Mn) |
|------------|--------------|
| PV of High Growth | 70,562.18 |
| PV of Moderate Growth | 26,537.28 |
| Terminal Value (PV at T0) | 114,900.19 |
| **Total Enterprise Value** | **326,899.84** |

Market Enterprise Value: 346,681.46  
Overvaluation: 6.05%

### Conclusion:
Intrinsic Value < Market Value  
Indian Oil Corporation appears **Overvalued** under current assumptions.

---

# Comparative Insight

| Company | Intrinsic vs Market | Valuation Signal |
|----------|--------------------|------------------|
| Varun Beverages | IV > MV | Undervalued |
| IOCL | IV < MV | Overvalued |

The contrasting outcomes demonstrate how industry dynamics, capital intensity, growth stability, and macroeconomic sensitivity significantly impact intrinsic valuation.

---

# Methodological Strengths

- Structured Three-Stage Lifecycle Modeling  
- CAPM-based Cost of Equity Estimation  
- Scenario-based Market Return Assumptions  
- Dynamic Capital Structure Modeling  
- Conservative Terminal Growth Framework  
- Explicit Enterprise Value vs Market Value Comparison  

---

# Disclaimer

This model is built for academic and analytical purposes.  
Valuation outputs are highly sensitive to assumptions regarding growth rates, discount rates, capital structure, and macroeconomic conditions.

