# Industrial Water System Anomaly Detection Using Spatio-Temporal Autoencoders

## Overview
An anomaly detection system for critical infrastructure monitoring, specifically designed for the BATADAL (Battle of the Attack Detection Algorithms) water distribution system. Uses a spatio-temporal autoencoder with graph attention mechanisms to detect cyber-physical attacks on water treatment and distribution infrastructure.

## Key Features
- Spatio-temporal autoencoder for learning normal system behavior
- Graph attention (GAT) approximation for modeling sensor relationships
- Adaptive thresholding for dynamic anomaly detection
- Robust data loading with automatic fallback to synthetic data
- Multiple architecture variants for comparative analysis
- Real-time monitoring capability for critical infrastructure

## Technologies Used
PyTorch, Graph Attention Networks, Autoencoders, Spatio-Temporal Modeling, Scikit-learn, Python

## Dataset
BATADAL (Battle of the Attack Detection Algorithms) dataset containing sensor measurements from a water distribution system under both normal operation and cyber-attack conditions.

## Outputs and Results
- Anomaly detection accuracy across multiple attack scenarios
- Adaptive threshold visualization and detection timing
- Reconstruction error analysis for attack identification
- Comparative performance across architecture variants

