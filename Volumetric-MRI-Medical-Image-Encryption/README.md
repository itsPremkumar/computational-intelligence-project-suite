# Three-Dimensional MRI Medical Image Encryption Using Homomorphic Encryption

## Overview
A security framework for encrypting 3D medical MRI volumes using Learning-based Lightweight Block-wise Homomorphic Encryption (LLBHE-3DMRI). Combines a 6D hyper-chaotic system with Ring-LWE (Learning With Errors) cryptography to provide provable security guarantees while maintaining computational efficiency for large medical imaging data.

## Key Features
- 6D hyper-chaotic system for pseudo-random sequence generation
- Ring-LWE (Learning With Errors) cryptographic foundation
- Block-wise processing for efficient 3D volume encryption
- Lightweight design suitable for resource-constrained environments
- Provable security guarantees for medical data protection

## Technologies Used
Python, Nibabel (NIfTI processing), Tifffile, SciPy, NumPy, KaggleHub

## Dataset
3D MRI volume datasets in NIfTI format obtained via KaggleHub. Includes brain, abdominal, and other anatomical MRI sequences requiring secure storage and transmission.

## Outputs and Results
- Encryption quality metrics (entropy, correlation, histogram analysis)
- Security analysis against common cryptographic attacks
- Computational performance benchmarks
- Visual comparison of original vs encrypted volumes

