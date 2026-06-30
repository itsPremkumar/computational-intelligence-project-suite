# Three-Dimensional Liver and Tumor Segmentation from CT Scans

## Overview
A dynamic prototypical segmentation framework for automated liver and tumor delineation from 3D CT scans. The DPS-Liver model employs a 3D U-Net architecture with attention-based meta-learning to segment liver tissue and hepatic tumors with high precision, supporting clinical treatment planning and disease monitoring.

## Key Features
- 3D U-Net architecture for volumetric medical image segmentation
- Attention-based meta-learner for improved generalization
- Dynamic prototypical segmentation for handling variable anatomy
- Hausdorff distance evaluation for boundary accuracy
- Automated liver and tumor delineation from CT volumes

## Technologies Used
PyTorch, 3D U-Net, Nibabel (NIfTI processing), Scipy, KaggleHub, Python

## Dataset
Kaggle Liver Tumor Segmentation dataset containing abdominal CT scans with ground truth segmentation masks for liver and tumor regions in NIfTI format.

## Outputs and Results
- Dice similarity coefficient for liver and tumor segmentation
- Hausdorff distance metrics for boundary accuracy
- 3D visualization of segmentation results
- Comparative performance against baseline segmentation methods

