# DNA Sequence Classification Using One-Class Learning with Positive Feedback

## Overview
A one-class classification framework for DNA sequence analysis that operates with positive feedback mechanisms. The model learns distinguishing characteristics of target DNA sequences using only positive examples, making it suitable for rare class detection and novel pattern discovery in genomic data.

## Key Features
- One-class learning paradigm requiring only positive training examples
- Positive feedback mechanism for iterative model refinement
- Multiple implementation variants exploring different architectural choices
- Comprehensive testing across diverse DNA sequence classification tasks
- Comparison with traditional binary and multi-class approaches

## Technical Architecture
A one-class classification framework that learns decision boundaries using only positive DNA sequence examples through a positive feedback mechanism. Multiple architectural variants implement different feature extraction and classification strategies, including k-mer frequency profiles and sequence embeddings, with iterative refinement through feedback loops for improved discrimination.

## Technologies Used
PyTorch, One-Class Classification, Scikit-learn, DNA Sequence Processing, Python

## Dataset
Human DNA sequence dataset with multiple gene classes. The one-class approach is particularly suited for scenarios where only target class examples are available.

## Outputs and Results
- One-class classification performance metrics
- Comparison with supervised approaches on the same data
- Positive feedback convergence analysis
- ROC curves and precision-recall analysis

