---
id: "proj-wifi-csi-har"
title: "Wi-Fi CSI-Based HAR (Study of Published Work)"
description: "A study copy of Andrii Zhuravchak's published Wi-Fi activity recognition project, updated to run with current library versions."
coverImage: ""
tags: ["Deep Learning", "PyTorch", "LSTM", "Machine Learning", "Study"]
category: "ai-ml"
repoUrl: "https://github.com/thrilokmanjunath/WIFI_CSI_based_HAR"
liveUrl: ""
featured: false
date: "2025-11-05"
challenge: "Recognizing human activities without relying on privacy-invasive cameras or wearables."
solution: "Studied the original authors' PyTorch LSTM pipeline, updated its dependencies, made the dataset path configurable and wrote a user manual."
---

# Wi-Fi CSI-Based Human Activity Recognition

This is a study copy of [Retsediv/WIFI_CSI_based_HAR](https://github.com/Retsediv/WIFI_CSI_based_HAR) by Andrii Zhuravchak. The research, dataset and models are the original authors' work, published as A. Zhuravchak, O. Kapshii and E. Pournaras, ["Human Activity Recognition based on Wi-Fi CSI Data"](https://doi.org/10.1016/j.procs.2021.12.211), *Procedia Computer Science* 198 (2022).

## What the Original Project Does

- **Privacy-Preserving AI**: Uses Wi-Fi signals (CSI) instead of video feeds to detect and classify human activities.
- **Deep Learning**: Classifies activities from Wi-Fi signals over time with LSTM networks in PyTorch.

## What I Added

- Updated dependency versions and made the dataset folder configurable.
- Fixed training when the model output folder is missing.
- Wrote a user manual, an import test and a mock dataset script.
