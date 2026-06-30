# Medical Image Modality Translation Using Generative Adversarial Networks

## Overview
A Pix2Pix and CycleGAN-style generative framework for medical image-to-image translation, enabling conversion between different imaging modalities. Uses a UNet generator with adversarial training to transform medical images across modalities (e.g., MRI sequence conversion), with automatic mixed precision for efficient training.

## Key Features
- UNet generator architecture for high-fidelity image translation
- Adversarial training with discriminator for realistic outputs
- Support for multiple modality translation tasks
- Automatic mixed precision for efficient GPU training
- Cyclic consistency loss for unpaired translation scenarios

## Technologies Used
PyTorch, Generative Adversarial Networks, UNet, Automatic Mixed Precision, Python, KaggleHub

## Dataset
Kaggle medical imaging dataset containing paired or unpaired images across different modalities (e.g., T1-weighted MRI to T2-weighted MRI, CT to MRI).

## Outputs and Results
- Translation quality metrics (PSNR, SSIM, MS-SSIM)
- Visual comparisons of source, target, and generated images
- Ablation studies on loss function contributions
- Training convergence analysis with mixed precision benefits

