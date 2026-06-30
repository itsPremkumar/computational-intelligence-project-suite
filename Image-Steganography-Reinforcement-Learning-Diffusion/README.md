# Image Steganography Using Reinforcement Learning-Guided Diffusion Models

## Overview
An advanced image steganography system that combines reinforcement learning with diffusion models for secure and high-capacity data hiding. Uses a Denoising UNet guided by Deep Q-Network (DQN) and Proximal Policy Optimization (PPO) agents to optimally embed and extract secret binary messages within cover images while evading detection by a steganalyzer discriminator.

## Key Features
- Diffusion model architecture for high-quality image generation with embedded data
- Reinforcement learning (DQN/PPO) for optimal embedding strategy
- Denoising UNet for robust message extraction
- Adversarial training with steganalyzer discriminator
- High embedding capacity with minimal visual distortion

## Technologies Used
PyTorch, Diffusion Models, Denoising UNet, Reinforcement Learning (DQN/PPO), Steganalysis, Python

## Dataset
BOSSBase dataset of cover images used as carriers for secret message embedding. The dataset provides diverse natural images for training and evaluation.

## Outputs and Results
- Embedding capacity and extraction accuracy metrics
- Visual quality comparisons (PSNR, SSIM) between cover and stego images
- Detection evasion rates against steganalysis methods
- RL policy convergence and reward analysis

