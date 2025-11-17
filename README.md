# Lightweight Custom CNNs for Binary Facial Emotion Recognition and Intelligent Assistant

**A Comparative Study with Transfer Learning on Happy vs. Sad Classification**


## 🎯 Project Overview
This project implements **three lightweight custom CNNs** trained from scratch and compares them with transfer learning models (VGG16, ResNet50, MobileNetV2) for **binary classification of Happy vs Sad emotions** using the FER-2013 dataset.

**Best Model**: CNN-Large → **94.6% validation accuracy** | **1.41M parameters** | **3.8× faster** than VGG16

## 🚀 Features
- Custom CNNs (Small, Medium, Large) trained from scratch
- Transfer learning comparison (VGG16, ResNet50, MobileNetV2)
- Real-time webcam emotion detection
- Grad-CAM heatmaps for explainability
- TensorFlow Lite model for mobile/edge deployment
- Streamlit web app with live inference

## 📊 Results
| Model            | Val Acc | Params (M) | Inference Time |
|------------------|---------|------------|-----------------|
| CNN-Large        | 94.6%   | 1.41       | 18.7 ms         |
| MobileNetV2-TL   | 93.8%   | 3.50       | 36.2 ms         |
| VGG16-TL         | 95.7%   | 34.8       | 71.9 ms         |

