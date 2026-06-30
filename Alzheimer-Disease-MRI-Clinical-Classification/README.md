# Alzheimer Disease Classification Using Cross-Modal MRI and Clinical Data Fusion

## Overview
A deep learning framework for Alzheimer's disease classification that integrates magnetic resonance imaging (MRI) data with clinical measurements. The model employs cross-modal tensor fusion to combine imaging features with demographic and cognitive assessment data for improved diagnostic accuracy.

## Key Features
- Cross-modal tensor fusion architecture combining imaging and clinical data streams
- Multi-modal feature extraction and fusion for enhanced classification
- Saliency map visualization for model interpretability
- Dynamic causal graph visualization of disease progression patterns
- Comprehensive evaluation with sensitivity analysis

## Technical Architecture
A cross-modal tensor fusion pipeline that processes MRI images through a convolutional feature extractor while simultaneously encoding clinical measurements (Age, MMSE, eTIV) through a dense network. Both streams are fused via a tensor fusion layer that captures multiplicative interactions between modalities, followed by classification heads with saliency map generation and causal graph visualization for interpretability.

## Technologies Used
TensorFlow, Tensor Fusion Networks, MRI Preprocessing Pipelines, Clinical Data Integration, Saliency Mapping, Python

## Dataset
Kaggle Alzheimer's MRI dataset with simulated clinical measurements (Age, MMSE score, eTIV). The dataset combines 2D MRI slices with structured clinical data for multi-modal classification.

## Outputs and Results
- Classification accuracy metrics comparing fusion model vs single-modality baselines
- Saliency maps highlighting brain regions contributing to classification decisions
- Causal graphs showing relationships between clinical variables and disease state
- Ablation studies demonstrating the value of each data modality

