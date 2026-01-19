# CNN Architecture Comparison on Fashion-MNIST
## Fully Connected Layers vs Global Average Pooling

## Overview
This project presents a comparative analysis of two CNN classifier designs for image classification:
1. CNN with fully connected classifier layers
2. CNN with Global Average Pooling (GAP)

The objective is to evaluate generalization behavior, parameter efficiency, and classification performance.

## Dataset
Fashion-MNIST is a dataset of grayscale images across 10 clothing categories.  
It poses a more challenging classification task than MNIST due to visual similarity between classes.

## Experimental Setup
Two models are trained under identical conditions:
- Same convolutional backbone
- Same optimizer and learning settings
- Different classifier heads

This ensures a fair architectural comparison.

## Models
### Fully Connected CNN
A conventional CNN architecture using fully connected layers for classification.

### GAP-based CNN
A CNN architecture that replaces fully connected layers with Global Average Pooling to reduce parameter count and improve generalization.

## Results
The GAP-based model demonstrates:
- Reduced overfitting
- Lower parameter count
- Comparable classification accuracy

## Conclusion
Global Average Pooling is an effective architectural alternative to fully connected layers, offering better generalization with minimal performance tradeoff.

## How to Run
1. Install dependencies: