# Wireless Sensor Network Zero-Day Attack Detection Using Cascade Architecture

## Overview
A five-stage cascade detection pipeline (ProtoCausal-Zero) for identifying zero-day attacks in Wireless Sensor Networks. Combines Graph Isomorphism Networks (GIN), MLP classifiers, Random Forest, and rule-based systems to achieve high detection accuracy with false negative rates below three percent.

## Key Features
- Five-stage cascade pipeline for multi-layer defense
- Graph Isomorphism Network for structural pattern recognition
- Multi-layer perceptron for feature-based classification
- Random Forest ensemble for robust decision making
- Rule-based verification for false positive reduction
- Explainable AI with SHAP-based attack attribution

## Technologies Used
PyTorch Geometric, PyTorch, Scikit-learn (Random Forest), SHAP, Python

## Dataset
Wireless sensor network traffic data containing normal operations, known attacks, and simulated zero-day attack scenarios for comprehensive evaluation.

## Outputs and Results
- Zero-day attack detection accuracy and false negative rates
- Per-stage cascade performance and contribution analysis
- SHAP explanation plots identifying attack indicators
- Comparative analysis against single-stage detection approaches

