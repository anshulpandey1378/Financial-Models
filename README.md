# Three-Stage Discounted Cash Flow (DCF) Valuation  
## Varun Beverages Ltd.

---

## Overview

This project presents a structured **Three-Stage Discounted Cash Flow (DCF) valuation** of Varun Beverages Ltd. (VBL). The model captures the company’s transition from high-growth expansion to stable long-term operations.

The valuation framework is divided into:

1. High Growth Phase (2025–2029)  
2. Moderate Growth Phase (2030–2031)  
3. Stable Growth Phase (2032 onward)  

The objective of this analysis is to estimate the intrinsic enterprise value of the company based on projected free cash flows and compare it with the prevailing market enterprise value.

---

# Stage 1: High Growth Phase (2025–2029)

## Methodology

Revenue projections during the high-growth period were generated using Excel’s `FORECAST()` function based on historical revenue and margin trends.

## Justification

Varun Beverages has demonstrated strong historical growth driven by:

- Rising beverage consumption in India  
- Increasing rural penetration  
- Geographic expansion into markets such as Africa and Nepal  
- Capacity additions and backward integration  
- Continued volume growth in PepsiCo bottling operations  
- Urbanization and premiumization trends  

The use of Excel’s forecasting function is justified because it:

- Reflects historical revenue momentum  
- Captures margin expansion and operating leverage  
- Aligns with management expansion strategy  
- Incorporates organic growth based on established trends  

## Financial Projections

- Revenue increases from ₹17,305 Cr in 2025 to ₹26,980 Cr in 2029  
- EBIT grows from ₹4,148 Cr to ₹7,389 Cr  

The improvement in EBIT reflects strong operating leverage during the expansion phase.

---

# Stage 2: Moderate Growth Phase (2030–2031)

## Methodology

A **Moving Average approach** was applied to project revenue and operating performance during the moderate growth phase.

## Justification

Following aggressive expansion, the company is expected to transition toward a mature operating phase supported by:

- Saturation in Tier-1 cities  
- Increased competitive intensity  
- Margin normalization due to cost pressures  
- Stabilization in volume growth  

The moving average method:

- Smooths historical anomalies  
- Avoids overly optimistic projections  
- Reflects stabilized operating efficiency  
- Provides balanced, sustainable forecasts  

## Financial Projections

- Revenue moderates to ₹24,431 Cr in 2030  
- Revenue improves to ₹25,275 Cr in 2031  
- EBIT adjusts to ₹6,589 Cr in 2030 and improves to ₹6,856 Cr in 2031  

This phase reflects consolidation and operational efficiency rather than expansion-led growth.

---

# Stage 3: Stable Growth Phase (Terminal Phase – 2032 Onward)

## Terminal Growth Assumption: 5%

## Justification

By 2032, Varun Beverages is assumed to reach steady-state operations with sustainable long-term growth.

The 5% terminal growth rate is justified because:

- It aligns with India’s long-term inflation and real GDP growth  
- The company may continue benefiting from product innovation and exports  
- The PepsiCo partnership supports long-term structural stability  
- It reflects conservative and sustainable terminal assumptions  

## Terminal Year Projection (2032)

- Revenue: ₹26,539 Cr  
- EBIT: ₹7,198 Cr  

This stage represents operational maturity and long-term stability.

---

# Beta Estimation and Cost of Equity

To estimate the cost of equity under the CAPM framework, beta was calculated using historical return data.

## Method Used

- Excel `SLOPE()` function  
- Dependent variable: VBL stock returns  
- Independent variable: NIFTY 50 returns  

The regression-based beta measures the sensitivity of VBL’s returns to broader market movements.

The calculated beta was incorporated into:

> **Cost of Equity = Risk-Free Rate + Beta × Market Risk Premium**

The resulting cost of equity was used to discount projected free cash flows.

---

# Enterprise Value Calculation

The Enterprise Value (EV) represents the intrinsic value of Varun Beverages based on discounted future cash flows.

## Valuation Breakdown

| Component | Value (₹ Cr) | Explanation |
|------------|--------------|-------------|
| PV of High Growth (2025–2029) | ₹10,681.84 | Discounted free cash flows during expansion phase |
| PV of Moderate Growth (2030–2031) | ₹5,172.41 | Discounted free cash flows during stabilization |
| Terminal Value (Present Value) | ₹2,66,610.88 | Value beyond 2031 assuming 5% growth |
| **Total Enterprise Value** | **₹2,82,465.13** | Sum of all discounted values |

The terminal value contributes the majority of total valuation, consistent with long-duration consumer businesses.

---

# Market Comparison

- **Market Enterprise Value:** ₹2,54,665.34 Cr  
- **Intrinsic Enterprise Value:** ₹2,82,465.13 Cr  
- **Implied Upside:** 10.92%  

Since intrinsic value exceeds market value, the stock appears **undervalued** under base-case assumptions.

---

# Conclusion

This valuation framework captures the lifecycle progression of Varun Beverages from aggressive expansion to operational stabilization and steady-state growth.

The structured three-stage DCF model ensures:

- Realistic forecasting  
- Conservative terminal assumptions  
- Regression-based cost of equity estimation  
- Alignment with macroeconomic fundamentals  

The analysis demonstrates disciplined assumption-building, structured financial modeling, and comprehensive valuation methodology suitable for equity research and investment analysis.
