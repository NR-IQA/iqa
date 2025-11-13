# No-Reference Image Quality Assessment using CNN

This project implements a **No-Reference Image Quality Assessment (NR-IQA)** model using **Convolutional Neural Networks (CNNs)**.  
The goal is to predict image quality scores directly from distorted images **without needing the original reference image**.

---

## Abstract

We propose a no-reference image quality assessment approach using deep CNNs.  
Distorted images are divided into smaller patches and preprocessed before being passed to CNNs for automatic feature extraction.  
Two CNN architectures of varying depth are trained and later **ensembled** to enhance prediction accuracy.  

Experiments performed on **LIVE** and **VCL@FER** databases show that the proposed method achieves superior accuracy compared to traditional models like **BRISQUE**, **DIIVINE**, and **CORNIA**.

---

## Technologies Used

- Python  
- TensorFlow / Keras – Model building and training  
- OpenCV – Image preprocessing  
- NumPy / Pandas / Matplotlib – Data handling and visualization  

---

## Model Overview

Two different CNN architectures are trained independently and later combined through an ensemble approach.

| Layer Type | CNN1 | CNN2 |
|-------------|------|------|
| Convolution | 3×3, 8 | 3×3, 8 |
| Convolution | 3×3, 16 | 3×3, 16 |
| Convolution | 3×3, 32 | 3×3, 32 |
| Pooling     | 2×2 | 2×2 |
| Convolution | 3×3, 64 | 3×3, 64 |
| Pooling     | 2×2 | 2×2 |
| Convolution | 3×3, 128 | 3×3, 128 |
| Pooling     | 2×2 | Conv 3×3, 256 |
| Output      | 1 node (quality score) | 1 node (quality score) |

**Ensemble Output:**

\[
Y(x) = \frac{2}{3}y_1(x) + \frac{1}{3}y_2(x)
\]

where \( y_1 \) and \( y_2 \) are the predicted scores from CNN1 and CNN2 respectively.

---

## Methodology

1. **Image Preprocessing**  
   - Distorted images are divided into smaller patches (40×40 for LIVE and 50×50 for VCL@FER).  
   - Each patch inherits the same quality score as the original image.

2. **Training**  
   - Each CNN predicts patch-level quality scores.  
   - The final image quality score is computed as the average of all patch scores.

3. **Evaluation Metrics**  
   - SROCC (Spearman Rank Order Correlation Coefficient)  
   - LCC (Linear Correlation Coefficient)

---

## Results

### LIVE Database

| Model | SROCC | PLCC |
|--------|--------|------|
| BRISQUE | 0.940 | 0.942 |
| DIIVINE | 0.916 | 0.917 |
| CORNIA | 0.942 | 0.935 |
| Shallow CNN | 0.956 | 0.953 |
| **Ensemble CNN (Proposed)** | **0.989** | **0.958** |

### VCL@FER Database

| Model | SROCC |
|--------|--------|
| BRISQUE | 0.812 |
| DIIVINE | 0.727 |
| BLIINDS-II | 0.810 |
| **Ensemble CNN (Proposed)** | **0.988** |

---

## Datasets

- **LIVE IQA Database** – [Download Here](https://live.ece.utexas.edu/research/quality/subjective.htm)  
- **VCL@FER Database** – [Download Here](https://www.fer.unizg.hr/ipg/resources/image_quality_database)

---
