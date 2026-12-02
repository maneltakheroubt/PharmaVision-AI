
# PharmaVision AI – Experimental Results

## 1. Project Overview

This project focuses on pharmaceutical tablet recognition and defect detection using computer vision and machine learning techniques.

The experiments compare classical image descriptors, learned visual representations, and advanced ensemble learning methods.

## 2. Best Performing Models

| Model | Family | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---|---:|---:|---:|---:|---:|
| DINOv2-B14@224 + TTA + Linear Probe | Learned Representations | **93.0%** | 92.2% | 94.0% | **93.1%** | 97.9% |
| DINOv2-B14@224 + TTA + Stacking (OOF) | Ensembles | 92.5% | 90.5% | **95.0%** | 92.7% | 96.9% |
| DINOv2-B14@224 + gw + TTA + Linear Probe | Learned Representations | 92.0% | 92.0% | 92.0% | 92.0% | 97.0% |
| DINOv2-B14@448 + TTA + Linear Probe | Learned Representations | 91.0% | 90.2% | 92.0% | 91.1% | **98.0%** |
| DINO-S16@224 + gw + TTA + Linear Probe | Learned Representations | 91.0% | 89.4% | 93.0% | 91.2% | 96.4% |

## 3. Complete Experimental Comparison

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|---:|---:|
| DINOv2-B14@448 + TTA + Linear Probe | 91.0% | 90.2% | 92.0% | 91.1% | 98.0% | 98.1% |
| DINOv2-B14@224 + TTA + Linear Probe | 93.0% | 92.2% | 94.0% | 93.1% | 97.9% | 97.9% |
| DINOv2-B14@448 + gw + TTA + Linear Probe | 90.5% | 90.9% | 90.0% | 90.5% | 97.2% | 97.4% |
| DINOv2-B14@224 + gw + TTA + Linear Probe | 92.0% | 92.0% | 92.0% | 92.0% | 97.0% | 97.0% |
| DINOv2-B14@224 + TTA + Stacking (OOF) | 92.5% | 90.5% | 95.0% | 92.7% | 96.9% | 97.1% |
| DINO-S16@224 + gw + TTA + Linear Probe | 91.0% | 89.4% | 93.0% | 91.2% | 96.4% | 96.6% |
| DINOv2-B14@224 + TTA + AdaBoost | 89.5% | 88.3% | 91.0% | 89.7% | 95.9% | 96.2% |
| DINO-S16@224 + TTA + Linear Probe | 88.5% | 88.1% | 89.0% | 88.6% | 95.1% | 95.3% |
| DINOv2-B14@224 + TTA + XGBoost | 89.5% | 86.9% | 93.0% | 89.9% | 95.1% | 95.2% |
| DINOv2-B14@224 + TTA + Gradient Boosting | 87.5% | 85.0% | 91.0% | 87.9% | 94.7% | 94.6% |
| DINO-ViT-S16 + Linear Probe | 84.0% | 84.7% | 83.0% | 83.8% | 93.8% | 94.6% |
| DINOv2-B14@224 + TTA + Random Forest | 89.0% | 91.5% | 86.0% | 88.7% | 93.5% | 94.2% |
| ResNet18 Fine-tuned | 81.5% | 88.9% | 72.0% | 79.6% | 90.5% | 91.5% |
| DINOv2-B14@224 + TTA + Bagging (OOB) | 81.0% | 77.7% | 87.0% | 82.1% | 90.3% | 91.4% |
| DINO-S16@448 + gw + TTA + Linear Probe | 78.0% | 76.9% | 80.0% | 78.4% | 88.8% | 89.5% |
| DINO-S16 Partial Fine-tuning | 80.0% | 80.6% | 79.0% | 79.8% | 88.8% | 89.9% |
| ResNet50 + Linear Probe | 79.5% | 79.8% | 79.0% | 79.4% | 88.4% | 87.1% |
| DINO-S16@448 + TTA + Linear Probe | 76.0% | 76.0% | 76.0% | 76.0% | 83.8% | 84.1% |
| HOG + SVM | 63.5% | 64.2% | 61.0% | 62.6% | 67.6% | 62.9% |
| HOG + LBP + Color + SVM | 63.0% | 63.5% | 61.0% | 62.2% | 67.6% | 63.0% |
| Autoencoder (Anomaly Score) | 52.5% | 56.8% | 21.0% | 30.7% | 51.8% | 51.9% |
| AE Latent + Linear Probe | 49.5% | 49.4% | 40.0% | 44.2% | 50.3% | 51.3% |

## 4. Key Observations

- DINOv2-B14@224 with Test-Time Augmentation and a Linear Probe achieved the highest accuracy (93%).
- Stacking achieved the highest recall (95%), making it particularly interesting for defect detection.
- DINOv2-based visual representations outperformed classical HOG-based descriptors.
- The Autoencoder-based approaches obtained lower classification performance in these experiments.
- The best ROC-AUC was 98%, achieved by DINOv2-B14@448 + TTA + Linear Probe.

## 5. Conclusion

The experimental results demonstrate the effectiveness of pretrained DINOv2 visual representations for pharmaceutical tablet recognition and defect detection.

The Linear Probe configuration achieved the best overall accuracy and F1-score, while Stacking provided the highest recall.

These findings highlight the importance of comparing multiple representation-learning and ensemble-learning strategies for reliable defect detection.

**Note:** Confidence intervals and CV/validation metrics are available in the main project notebook.
