# Predictive-Maintenance-using-Degradation-Trajectory-Clustering-NASA-C-MAPSS-

•Transformed raw multivariate time-series sensor data (~20+ sensors, 100+ engine units) into degradation
trajectories using statistical summaries, rolling trends, and slope-based features, reducing dimensionality
and noise across operational cycles.
• Applied PCA to compress engineered features by ~70–80% while preserving dominant variance,
followed by unsupervised clustering to identify latent engine health states without labeled failure
data.
• Identified multiple degradation patterns spanning early-stage, mid-life, and near-failure engine
behavior, enabling comparative analysis of fault progression across engine populations.
• Enabled data-driven maintenance insights by linking cluster transitions to remaining operational
trends, supporting proactive maintenance planning and reducing reliance on rule-based thresholds.


# Objectives

Analyze aircraft engine sensor data across operating cycles

Identify degradation behavior using feature engineering

Cluster engines based on similar degradation trajectories

Interpret clusters as different health states

# Dataset

NASA C-MAPSS Dataset

Subset used: FD001

Simulated aircraft engine run to failure data

Multivariate sensor readings recorded over time for multiple engines

# Methodology

Data loading and preprocessing

Exploratory Data Analysis (EDA)

Degradation-oriented feature engineering

Feature scaling and dimensionality reduction (PCA)

Unsupervised clustering of degradation trajectories

Visualization and interpretation of engine health patterns

# Tech Stack

Python

NumPy

Pandas

Matplotlib, Seaborn

Scikit-learn

Jupyter Notebook / Google Colab


# Results

Engines are grouped into distinct clusters representing different degradation behaviors

PCA visualizations help interpret health trajectories and cluster separation

# Future Scope

Remaining Useful Life (RUL) prediction

Anomaly detection

Hybrid supervised unsupervised models

Real time health monitoring systems

# References

NASA Prognostics Center of Excellence – C-MAPSS Dataset
