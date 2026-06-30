# Lung Segmentation Using Bayesian Graph Attention U-Net

## Overview
A symbolic-guided Bayesian Graph Attention U-Net for automated lung segmentation from medical images. The architecture integrates graph attention mechanisms with the classic U-Net framework, enhanced with Monte Carlo dropout for uncertainty estimation, providing both segmentation maps and confidence measures.

## Key Features
- Graph attention mechanisms integrated within U-Net architecture
- Bayesian inference with Monte Carlo dropout for uncertainty quantification
- Symbolic-guided learning for improved anatomical consistency
- Uncertainty-aware segmentation maps for clinical decision support
- Multiple implementation variants including an improved version

## Technologies Used
PyTorch, PyTorch Lightning, Graph Attention Networks, U-Net, Bayesian Deep Learning, Python

## Dataset
Kaggle Lung Segmentation dataset containing chest X-ray or CT images with ground truth lung segmentation masks.

## Outputs and Results
- Segmentation accuracy metrics (Dice, IoU)
- Uncertainty maps showing prediction confidence
- Model calibration analysis
- Comparison with deterministic U-Net baselines

