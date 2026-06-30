# Human Activity Recognition Using Spatio-Temporal Graph Networks

## Overview
A deep learning framework for human activity recognition that models body-worn sensor data as spatio-temporal graphs. The Spatio-Temporal Quadruple-Feature augmented Graph (ST-QFaG) model captures both spatial relationships between sensors and temporal dynamics of movements to classify 18 distinct physical activities.

## Key Features
- Spatio-temporal graph construction from multi-channel sensor windows
- Quadruple-feature augmentation for enriched node representations
- Multi-channel sensor fusion for comprehensive activity capture
- Temporal dynamics modeling through graph sequence processing
- Classification of 18 distinct physical activities

## Technologies Used
TensorFlow, Keras, Graph Neural Networks, Spatio-Temporal Modeling, Python

## Dataset
PAMAP2 (Physical Activity Monitoring) dataset containing sensor data from multiple body-worn inertial measurement units. Includes 18 activity types such as walking, running, cycling, and household activities.

## Outputs and Results
- Per-activity classification accuracy and F1-scores
- Confusion matrix showing inter-activity classification boundaries
- Spatio-temporal attention visualizations
- Comparison with non-graph baseline approaches

