# Water Pipeline System Anomaly Detection Using Spatio-Temporal Autoencoders

## Overview
A machine learning framework for detecting cyber-physical attacks on water distribution systems. The ACML-ESP-QRSF model uses a GRU/GNN-based autoencoder architecture to monitor sensor data from pipeline infrastructure, learning normal operational patterns and identifying anomalous events indicative of cyber-attacks or system failures.

## Key Features
- GRU-based sequential modeling for time-series sensor data
- Graph neural network integration for sensor relationship modeling
- Autoencoder architecture for unsupervised anomaly detection
- Visual analytics and image generation for result interpretation
- BATADAL benchmark evaluation for standardized comparison

## Technologies Used
PyTorch, Scikit-learn, NetworkX, GRU, Graph Neural Networks, Python

## Dataset
BATADAL (Battle of the Attack Detection Algorithms) dataset containing sensor measurements from a water distribution system under both normal operation and cyber-attack conditions, including pipeline pressure, flow rate, and water quality parameters.

## Outputs and Results
- Anomaly detection accuracy and timing metrics
- Reconstruction error analysis for attack identification
- Sensor-level anomaly attribution and visualization
- Comparative performance against benchmark methods

