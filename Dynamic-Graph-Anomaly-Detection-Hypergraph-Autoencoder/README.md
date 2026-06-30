# Dynamic Graph Anomaly Detection Using Variational Hypergraph Autoencoders

## Overview
A sophisticated anomaly detection framework for temporally-evolving graph data. Uses a Dynamic Variational Hypergraph Auto-Encoder (DVHAE) to model complex high-order relationships in dynamic graphs and identify anomalous patterns. Designed for applications in fraud detection, network monitoring, and security analytics.

## Key Features
- Dynamic graph modeling capturing temporal evolution of relationships
- Hypergraph structure for modeling multi-way interactions
- Variational autoencoder for probabilistic anomaly scoring
- Temporally-aware node and edge representation learning
- Scalable architecture for large-scale dynamic graphs

## Technical Architecture
A dynamic variational hypergraph autoencoder (DVHAE) that models temporally-evolving graphs through sequential hypergraph convolutional encoders and probabilistic latent sampling. The decoder reconstructs graph structure and node attributes, with anomaly scores derived from reconstruction probability. Temporal snapshots enable tracking of anomaly evolution over time.

## Technologies Used
PyTorch, Hypergraph Neural Networks, Variational Autoencoders, Dynamic Graph Processing, Scikit-learn, Python

## Dataset
Kaggle credit card fraud dataset adapted for dynamic graph representation. Transaction sequences are modeled as temporally-evolving graphs with hyperedges capturing complex transaction patterns.

## Outputs and Results
- Anomaly detection performance across temporal snapshots
- Latent space visualizations showing normal vs anomalous patterns
- Reconstruction error analysis for anomaly identification
- Temporal anomaly score trends and early detection metrics

