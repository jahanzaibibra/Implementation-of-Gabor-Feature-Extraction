# Implementation-of-Gabor-Feature-Extraction
1. Project Overview
The code provides a structured pipeline for analyzing digital images. It is divided into three functional modules:

Image Preprocessing
Grayscale Conversion: Transforms RGB images into single-channel intensity maps to simplify computational complexity.

Normalization: Rescales pixel values to a standard range for consistent model input.

Feature Extraction (Local Binary Patterns - LBP)
Texture Analysis: Implements the LBP algorithm to summarize local pixel structures.

Histogram Generation: Computes histograms of LBP codes to create a feature vector that represents the image's texture in a rotation-invariant manner.

Machine Learning Classification
Support Vector Machines (SVM): Uses an SVM classifier to categorize images based on the extracted LBP features.

Evaluation: Generates classification reports including precision, recall, and F1-scores to measure the model's accuracy.
