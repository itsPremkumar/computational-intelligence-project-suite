# Drone Jamming Detection Using Topological Data Analysis

## Overview
An advanced detection system for drone communication jamming attacks that leverages topological data analysis through the Differential Manifold-Topological Signal Monitoring (DM-TSM) framework. Uses persistent homology and persistence images to distinguish between normal drone operations and jamming events.

## Key Features
- Topological data analysis using persistent homology
- Time-delay embedding for signal reconstruction
- Persistence image generation for feature extraction
- Differential manifold analysis for signal characterization
- Real-time jamming detection capability

## Technical Architecture
A topological data analysis pipeline that processes drone communication signals through time-delay embedding to reconstruct state spaces, then computes persistent homology to extract topological features. Persistence images are generated as feature vectors for classification, using Wasserstein distance to measure topological differences between normal and jamming signal patterns.

## Technologies Used
Python, Ripser (Topological Data Analysis), Persistence Images, Time-Delay Embedding, Scikit-learn

## Dataset
Tokyo Drone dataset containing drone communication signals under normal and jamming conditions. Includes time-series signal data from multiple sensors.

## Outputs and Results
- Jamming detection accuracy and false positive rates
- Persistence diagram and persistence image visualizations
- Topological feature analysis showing signal structure differences
- ROC-AUC performance across different jamming scenarios

