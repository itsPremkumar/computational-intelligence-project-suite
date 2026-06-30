# Zero-Day Attack Detection in Mobile Ad-Hoc Networks Using Causal Data Generation

## Overview
A system for detecting zero-day (blackhole and grayhole) attacks in Mobile Ad-Hoc Networks (MANETs). Generates synthetic causal network data with signal-to-noise ratio (SNR)-based graph construction and uses Graph Neural Networks for classification, with support for research data export and analysis.

## Key Features
- Synthetic causal data generation for zero-day attack scenarios
- SNR-based graph construction from network traces
- Graph Neural Network classification using PyTorch Geometric
- Blackhole and grayhole attack detection
- Data export for research manuscript tables and analysis

## Technologies Used
PyTorch Geometric, NetworkX, PyTorch, Graph Neural Networks, Python

## Dataset
Synthetic MANET network trace data generated under normal, blackhole attack, and grayhole attack conditions. Includes SNR values and routing metrics for graph construction.

## Outputs and Results
- Attack detection accuracy and false positive rates
- Graph visualizations showing attack impact on network topology
- Exported data tables for research publication
- Comparative analysis of GNN vs traditional ML approaches

