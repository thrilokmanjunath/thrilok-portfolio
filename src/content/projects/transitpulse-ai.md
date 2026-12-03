---
id: "proj-transitpulse-ai"
title: "TransitPulse-AI"
description: "Explainable spatiotemporal ML platform for public transport delay forecasting — 37.2% MAE reduction over persistence, 0.34ms P95 latency, and Grade A scientific audit."
coverImage: ""
tags: ["LightGBM", "XGBoost", "CatBoost", "TreeSHAP", "FastAPI", "Streamlit", "MLflow", "GeoPandas", "Docker"]
category: "ai-ml"
repoUrl: "https://github.com/thrilokmanjunath/TransitPulse-AI"
liveUrl: ""
featured: true
date: "2026-11-28"
challenge: "Public transit delay forecasting often suffers from target leakage, uncalibrated spatial features, and opaque black-box predictions that lack real-time serving latency."
solution: "Built an audited multi-horizon (15m, 30m, 60m) spatiotemporal ML platform combining verified Bengaluru BMTC GTFS topology, Open-Meteo weather reanalysis, and venue schedules, achieving MAE = 1.463 min (37.2% reduction vs. 2.329m persistence) at 0.34ms P95 latency."
---

# TransitPulse-AI: Explainable Spatiotemporal Transit Delay Forecasting

TransitPulse-AI is an explainable, production-grade spatiotemporal machine learning platform for public transport delay forecasting. It fuses verified Bengaluru BMTC GTFS topology, hourly Open-Meteo weather reanalysis, and major urban venue schedules with multi-horizon gradient boosting and TreeSHAP explainability.

## Core Engineering & Scientific Benchmarks

- **Audited Out-of-Time Performance**: Passed independent Phase 2 scientific & leakage audit (Grade A, 22 passing tests). Delivers a **37.2% marginal MAE reduction** over the upstream persistence baseline (`2.329m`), achieving **MAE = 1.463 min** (`RMSE = 2.220m`, `R² = 0.9365`) with production LightGBM (**0.34 ms P95 latency**, `1.39 MB` footprint) and **MAE = 1.382 min** (`R² = 0.9513`) with auxiliary XGBoost.
- **Scientific Integrity**: Explicitly tags physics-calibrated stochastic delay labels (`dataset_mode: simulated`) with a documented real-world AVL validation roadmap (Delhi DTC, NYC MTA).
- **Full-Stack Delivery**: Multi-horizon (`15m`, `30m`, `60m`) FastAPI REST service, 8-page Streamlit visual analytics dashboard with scenario simulator, MLflow experiment tracking, and Docker Compose deployment.
