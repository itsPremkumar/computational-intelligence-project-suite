# Handwritten Mathematical Expression Recognition Using Graph-Based Neural Networks

## Overview
An end-to-end system for recognizing handwritten mathematical expressions from the CROHME dataset. Uses a graph-based encoder-decoder architecture (G^2HT: Grid-to-Graph Handwritten Text) with attention mechanisms to parse and transcribe complex mathematical notations including symbols, operators, and structural layouts.

## Key Features
- Graph-based encoder-decoder architecture for expression parsing
- Attention mechanism for focusing on relevant spatial regions
- InkML parsing for processing raw handwritten stroke data
- LaTeX tokenizer for generating formatted mathematical output
- GRU-based decoder for sequential symbol generation
- Positional encoding for spatial relationship understanding

## Technologies Used
PyTorch, Graph Neural Networks, Attention Mechanisms, GRU, InkML Parser, LaTeX Tokenizer, Python, einops

## Dataset
CROHME (Competition on Recognition of Online Handwritten Mathematical Expressions) dataset containing handwritten mathematical expression strokes with ground truth LaTeX annotations.

## Outputs and Results
- Expression recognition accuracy (WER, ExpRate)
- Qualitative examples showing input strokes and recognized LaTeX output
- Attention visualization demonstrating model focus during decoding
- Comparative performance against baseline sequence models

