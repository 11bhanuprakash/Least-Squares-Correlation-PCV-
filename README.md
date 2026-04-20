📷 Photogrammetric Computer Vision – Least Squares Correlation


📌 Project Overview

This project was developed as part of the Photogrammetric Computer Vision course during my Master’s studies. The main objective is to perform geometric alignment of images using a Least Squares Correlation (LSC) approach with an affine transformation model.

The implementation estimates transformation parameters to align a distorted image back to its original form using intensity-based optimization.

🎯 Objectives
Apply an affine transformation model to simulate image distortion
Recover transformation parameters using least squares optimization
Implement iterative refinement using Moore-Penrose pseudoinverse
Evaluate performance quantitatively and qualitatively
Apply the method to real test datasets
🧠 Key Concepts
Affine Transformation (6 parameters)
Least Squares Optimization
Image Gradients (∂x, ∂y)
Iterative Linearization
Image Registration & Alignment
Stereo Matching (conceptual understanding)



⚙️ Methodology

1. Image Preparation
A grayscale image (~150×150 pixels) is selected
An affine transformation is applied to create a distorted image


2. Parameter Estimation
The goal is to estimate the 6 affine parameters:
Translation
Rotation
Scaling
Shearing
Optimization is based on minimizing gray-value differences between:
Original image
Transformed (distorted) image


3. Iterative Optimization
Linearized system solved using:
Moore-Penrose Pseudoinverse (pinv)
Image gradients computed using:
gradient() function


4. Evaluation
Compare:
Estimated vs actual transformation parameters
Analyze:
Effect of number of iterations
Influence of image patch size
Perform experiments on multiple distorted images




📊 Results
Successful recovery of affine parameters under moderate distortions
Improved alignment with increasing iterations (up to an optimal point)
Sensitivity observed with:
Initial conditions
Image texture quality
Patch size selection




📁 Project Structure
├── src/
│   ├── least_squares_correlation.m
│   ├── affine_transform.m
│   ├── utils.m
│
├── data/
│   ├── input_images/
│   ├── evaluation_images/
│
├── results/
│   ├── intermediate_outputs/
│   ├── final_results/
│
├── docs/
│   ├── report.pdf
│
└── README.md
