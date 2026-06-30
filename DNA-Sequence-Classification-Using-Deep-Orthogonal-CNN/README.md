# DNA Sequence Classification Using Deep Convolutional Neural Networks with Orthogonal Projection

## Overview
A deep learning approach for DNA sequence classification that employs a one-dimensional convolutional neural network with orthogonal latent perturbation. The model incorporates spatial one-hot encoding and a discriminative orthogonal projection loss to enhance feature discrimination for genomic sequence analysis.

## Key Features
- One-dimensional convolutional architecture designed for sequence data
- Orthogonal projection loss function for improved class separation
- Spatial one-hot encoding preserving positional information
- Gradient-based saliency for transcription factor binding site motif extraction
- Stability regularization for robust training

## Technical Architecture
A 1D convolutional neural network with spatial one-hot encoding for DNA sequence representation. The core innovation is an orthogonal projection loss layer that enforces discriminative feature separations in the latent space, complemented by a stability regularizer. Gradient-based saliency extraction identifies transcription factor binding site motifs from learned representations.

## Technologies Used
PyTorch, 1D-CNN, Orthogonal Projection Optimization, Spatial Encoding, Python

## Dataset
Human DNA sequence dataset with seven gene classes for multi-class classification. Includes transcription factor binding site annotations for motif analysis.

## Outputs and Results
- Multi-class classification accuracy and confusion matrices
- Extracted transcription factor binding site motifs
- Orthogonal projection visualizations showing class separation
- Ablation studies comparing loss functions

