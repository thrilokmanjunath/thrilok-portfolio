---
id: "proj-chronoscast"
title: "ChronosCast"
description: "Global multi-series retail forecasting and conformal uncertainty platform modeling 913,000 observations with 10.16% Test WAPE and 94.08% conformal coverage."
coverImage: ""
tags: ["LightGBM", "XGBoost", "Statsmodels", "Conformal Prediction", "MLflow", "FastAPI", "Streamlit", "Docker"]
category: "ai-ml"
repoUrl: "https://github.com/thrilokmanjunath/ChronosCast"
liveUrl: ""
featured: true
date: "2026-11-25"
challenge: "Scaling multi-series retail demand forecasting across hundreds of store-SKU combinations without target leakage while providing calibrated uncertainty bounds for inventory planning."
solution: "Engineered a global pooled forecasting & MLOps platform modeling 913,000 daily observations across 500 retail series with strict chronological validation, achieving 10.16% Test WAPE (vs. 18.23% Seasonal Naive) and 94.08% empirical coverage at the 95% nominal conformal target."
---

# ChronosCast: Multi-Series Forecasting & Conformal Uncertainty Platform

ChronosCast is a production-grade global pooled forecasting and MLOps platform modeling **913,000 daily observations** across 500 retail time series (10 stores × 50 SKUs) with zero target leakage.

## Core Capabilities & Benchmarks

- **Verified Chronological Benchmarks**: Strict chronological validation (Train: 2013–2016, Val: H1 2017, Untouched Test: H2 2017) across 7 models in 3 tiers. Production LightGBM achieves **10.16% WAPE**, **6.24 MAE**, and **11.75% sMAPE** on the untouched test set (outperforming Seasonal Naive at `18.23%` WAPE).
- **Conformal Uncertainty Bounds**: Finite-sample calibrated prediction intervals achieving **94.08% empirical coverage** at the 95% nominal target (`88.31%` at 90%, `77.68%` at 80%).
- **Production Serving & QA**: FastAPI REST service, 7-page Streamlit dashboard with dynamic safety-stock and reorder-point (ROP) inventory insights, MLflow tracking, 35 automated tests, and Ruff CI.
