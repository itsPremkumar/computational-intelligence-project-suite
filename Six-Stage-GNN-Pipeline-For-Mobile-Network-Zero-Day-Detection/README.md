# Zero-Day Attack Detection in Mobile Networks Using Six-Stage GNN Pipeline

## Overview
A comprehensive six-stage Graph Neural Network pipeline for detecting zero-day attacks in Mobile Ad-Hoc Networks. Each stage progressively refines the detection, using a Graph Isomorphism Network encoder with SHAP-based explainability to distinguish genuine attacks from false positives caused by network congestion, achieving high precision in attack identification.

## Key Features
- Six-stage progressive detection pipeline for refined classification
- Graph Isomorphism Network encoder for topology learning
- SHAP-based explainability for attack attribution
- False positive mitigation distinguishing attacks from congestion
- Comprehensive evaluation on mobile network attack scenarios

## Technologies Used
PyTorch Geometric, PyTorch, SHAP, Scipy, Scikit-learn, Python

## Dataset
Mobile Ad-Hoc Network trace data under normal operation, congestion conditions, and zero-day attack scenarios, enabling robust discrimination between genuine threats and benign anomalies.

## Outputs and Results
- Per-stage detection performance and cumulative accuracy
- SHAP feature importance analysis for attack attribution
- False positive rate analysis distinguishing congestion from attacks
- End-to-end detection metrics and confusion matrices

