# World Cup 2026 Match Prediction Model

An end-to-end Machine Learning pipeline built with **Oracle Autonomous Database** and **Python** to predict international football match outcomes and simulate the **2026 FIFA World Cup**.

## Project Overview

This project extracts historical international football results from an Oracle Cloud Infrastructure (OCI) Autonomous Database, engineers leakage-free historical performance metrics and dynamic **ELO ratings**, trains a **Random Forest Classifier**, and wraps the model in both a **Monte Carlo simulation engine** and an interactive **Jupyter GUI**.

### Key Features
* **Cloud Database Integration:** Secure encrypted connection to Oracle Autonomous Database using `oracledb` and an Oracle Wallet, with an automatic local CSV fallback for offline reproducibility.
* **Leakage-Free Feature Engineering:** Chronological cumulative win rates, match experience, home-advantage indicators, and tournament prestige flags computed strictly prior to each fixture.
* **Dynamic ELO Rating System:** Custom chronological ELO algorithm updating national team strength after every match based on opponent quality and match outcomes.
* **Model Validation:** Evaluated using temporal train/test splits, confusion matrices, feature importance analysis, and 10-Fold Cross-Validation.
* **Monte Carlo Simulation:** Simulates head-to-head fixtures 10,000 times using predicted class probabilities to visualize outcome distributions.
* **Interactive Prediction Dashboard:** Built with `ipywidgets` so non-technical users can select any two national teams, toggle neutral venue settings, and run real-time predictions.

