# Network Traffic Anomaly Detection Using Causal Adaptive Trust-Based Model

## Overview
A traffic anomaly detection system that combines causal inference with trust-based modeling. The Causal Adaptive Trust-based Traffic Anomaly (CATTA) framework uses Mahalanobis distance with chi-squared thresholding as a causal residual measure, integrated with a Beta reputation system for adaptive trust updates to detect network intrusions on the UNSW-NB15 dataset.

## Key Features
- Causal residual analysis using Mahalanobis distance
- Chi-squared thresholding for anomaly identification
- Beta reputation system for adaptive trust scoring
- Real-time trust updates for evolving network conditions
- Lightweight architecture suitable for online deployment

## Technologies Used
Python, Scikit-learn, NumPy, SciPy, Causal Inference Methods

## Dataset
UNSW-NB15 dataset containing modern network traffic patterns with nine families of attacks including Fuzzers, Analysis, Backdoors, DoS, Exploits, Generic, Reconnaissance, Shellcode, and Worms.

## Outputs and Results
- Anomaly detection metrics across attack families
- Trust score evolution over time for different traffic patterns
- Causal residual distributions for normal vs attack traffic
- Comparative analysis with traditional anomaly detection methods

