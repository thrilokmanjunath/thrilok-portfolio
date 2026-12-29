---
id: "proj-eyes-on-tigers"
title: "Eyes on Tigers"
description: "Interactive dashboard on tiger numbers, mortality, funding and a composite Tiger Success Index for India's tiger reserves."
coverImage: ""
tags: ["Python", "Streamlit", "Plotly", "Pandas", "SciPy", "Data Visualization", "Simulation"]
category: "ai-ml"
repoUrl: "https://github.com/thrilokmanjunath/Eyes-on-Tigers"
liveUrl: "https://eyes-on-tigers-7mtepkv8ruq3aaulgr7ves.streamlit.app"
featured: true
date: "2026-11-04"
challenge: "Tiger census data is published only every four years, and patrol data is not public, so gaps have to be estimated or simulated and clearly labelled."
solution: "Built a Streamlit dashboard with interpolated yearly estimates, a weighted Tiger Success Index and clearly labelled simulations for patrol routes and camera-trap screens."
---

# Eyes on Tigers: Tiger Conservation Dashboard

Eyes on Tigers is an interactive dashboard for exploring conservation data across India's Project Tiger reserves.

## Core Capabilities
- **Tiger Success Index**: A weighted score built with the Analytic Hierarchy Process, with each part's contribution shown.
- **Yearly Estimates**: Interpolated tiger densities between census years, using simulated habitat indicators.
- **Interactive Maps and Charts**: State and reserve views in Plotly covering population, mortality, conflict and funding.
- **Labelled Simulations**: Patrol routes and the camera-trap screen are simulated demonstrations. No trained vision model is used.
- **24/7 Keep-Alive & Health Monitoring**: Continuous automated GitHub Actions probe scheduled every 10 minutes to verify cloud availability and prevent cold-start suspension.
