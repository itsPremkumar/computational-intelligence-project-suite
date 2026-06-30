# DNA Sequence Classification Using Hybrid Ensemble Methods

## Overview
A comprehensive DNA sequence classification system that combines multiple machine learning and deep learning approaches. Features an ensemble of XGBoost, LightGBM, and a hybrid CNN-MLP network with stacking, focal loss, mixup augmentation, and saliency map visualization.

## Key Features
- Multi-algorithm ensemble combining gradient boosting and deep learning
- Hybrid CNN-MLP architecture with residual blocks and attention pooling
- Stacking ensemble for improved generalization
- Focal loss for handling class imbalance
- Mixup data augmentation for robust training
- Saliency map visualization for model interpretability

## Technical Architecture
A stacked ensemble architecture combining gradient boosting (XGBoost, LightGBM) with a hybrid CNN-MLP network (HybridNet) featuring residual blocks and attention pooling. Features are extracted as k-mer frequencies across multiple k values, then processed through individual models whose predictions are stacked and meta-classified. Focal loss and mixup augmentation address class imbalance.

## Technologies Used
XGBoost, LightGBM, PyTorch (CNN-MLP HybridNet), Scikit-learn, Focal Loss, Mixup Augmentation, Python

## Dataset
Kaggle human DNA dataset with seven gene classes. The dataset contains DNA sequences encoded as k-mer frequency features across multiple k values (3-6).

## Outputs and Results
- Ensemble performance metrics compared against individual models
- K-mer frequency analysis and feature importance rankings
- Saliency maps highlighting influential sequence regions
- Confusion matrices and classification reports

