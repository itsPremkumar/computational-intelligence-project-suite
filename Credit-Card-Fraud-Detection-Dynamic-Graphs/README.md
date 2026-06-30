# Credit Card Fraud Detection Using Hypergraph Convolutional Variational Autoencoders

## Overview
An anomaly detection system for credit card fraud that models transactions as dynamic graph structures. Uses a hypergraph convolutional variational autoencoder to capture complex relational patterns and temporal dynamics in financial transaction data.

## Key Features
- Hypergraph-based representation of transaction networks capturing multi-way relationships
- Variational autoencoder architecture for unsupervised anomaly detection
- Dynamic graph construction from temporal transaction sequences
- K-means clustering for hyperedge generation
- Comprehensive evaluation on real-world fraud datasets

## Technical Architecture
A hypergraph variational autoencoder that constructs dynamic graph representations from transaction sequences. Transactions are first clustered via K-means to form hyperedges, then encoded through hypergraph convolutional layers into a latent space. Anomalies are identified by high reconstruction error in the decoder, with temporal dynamics captured through sequential graph snapshots.

## Technologies Used
PyTorch, Hypergraph Convolutional Networks, Variational Autoencoders, Scikit-learn, K-Means Clustering, Python

## Dataset
Kaggle Credit Card Fraud dataset. The dataset contains anonymized credit card transactions labeled as fraudulent or legitimate, with temporal and relational information.

## Outputs and Results
- Anomaly detection accuracy, precision, recall, and F1-score
- ROC-AUC curves comparing against baseline methods
- Visualization of learned hypergraph embeddings
- Ablation studies on hyperedge construction strategies

