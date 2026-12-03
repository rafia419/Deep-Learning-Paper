# An Explainable Deep Learning Framework for Driver Distraction Detection and Risk-Aware Alerts

## 📌 Project Overview

Driver distraction is one of the major causes of road accidents. Drivers may become distracted by activities such as texting, talking on the phone, drinking, or interacting with other objects inside the vehicle.

This research aims to develop an explainable deep learning framework that can automatically detect distracted driving activities from driver images.

The proposed framework will combine CNN-based classification, Grad-CAM explainability, risk assessment, and bilingual voice alerts to support safer driving.

## 🎯 Research Objectives

The main objectives of this research are:

- To detect different types of driver distraction using deep learning.
- To develop and compare multiple CNN architectures.
- To identify important image regions using Grad-CAM.
- To calculate risk scores based on detected driver activities.
- To generate English and Bangla voice alerts.
- To evaluate the overall performance of the proposed framework.

## 📂 Dataset

This research will use the **State Farm Distracted Driver Detection Dataset** from Kaggle.

**Dataset Link:**

[State Farm Distracted Driver Detection – Kaggle](https://www.kaggle.com/competitions/state-farm-distracted-driver-detection/data)

### Dataset Information

- Dataset Type: Image Classification
- Total Classes: 10
- Dataset Size: Approximately 4.31 GB
- Image Format: JPG
- Source: Kaggle Competition

### Classes

| Class | Driver Activity |
|-------|-----------------|
| c0 | Safe Driving |
| c1 | Texting - Right |
| c2 | Talking on Phone - Right |
| c3 | Texting - Left |
| c4 | Talking on Phone - Left |
| c5 | Operating the Radio |
| c6 | Drinking |
| c7 | Reaching Behind |
| c8 | Hair and Makeup |
| c9 | Talking to Passenger |

**Note:** The dataset must be downloaded from Kaggle. It will not be uploaded directly to this GitHub repository because of its large size and usage conditions.

## ⚙️ Proposed Methodology

The research will follow these major steps:

1. **Literature Review:** Study existing research on driver distraction detection, CNN, Grad-CAM, and driver monitoring systems.

2. **Dataset Collection:** Download and explore the State Farm Distracted Driver Detection dataset.

3. **Data Preprocessing:** Resize, normalize, and prepare images for model training. Use driver-wise data splitting to reduce data leakage.

4. **Model Development:** Train and compare different CNN architectures.

5. **Model Evaluation:** Evaluate models using Accuracy, Precision, Recall, Macro-F1, AUC, and inference latency.

6. **Explainable AI:** Apply Grad-CAM to visualize the important image regions influencing model predictions.

7. **Risk Assessment:** Calculate activity-based risk scores to identify different levels of driving risk.

8. **Voice Alert System:** Generate English and Bangla voice alerts based on detected activities and risk levels.

9. **System Evaluation:** Analyze classification performance, explainability, alert delay, and false alerts.

## 🧠 Deep Learning Models

The following CNN architectures are planned for comparison:

- Custom CNN
- VGG16
- ResNet50
- DenseNet121
- MobileNetV2
- EfficientNetB0

## 🔍 Explainable AI

Grad-CAM (Gradient-weighted Class Activation Mapping) will be used to explain the model's predictions.

It will help visualize which regions of an image influence the model when detecting a driver's activity.

## 🚨 Risk-Aware Alert System

The proposed system will assign risk scores to detected driver activities.

Based on the risk level, the system will generate voice alerts in:

- English
- Bangla

The goal is to provide understandable warnings when risky driving activities are detected.

## 🔄 Overall Project Pipeline

Literature Review
        ↓
Dataset Collection
        ↓
Data Preprocessing
        ↓
CNN Model Training
        ↓
Model Evaluation
        ↓
Grad-CAM Explainability
        ↓
Risk Score Calculation
        ↓
English & Bangla Voice Alerts
        ↓
System Evaluation
        ↓
Research Paper Preparation

## 🛠️ Tools and Technologies

- Programming Language: Python
- Deep Learning: TensorFlow / Keras
- Image Processing: OpenCV
- Data Analysis: NumPy, Pandas
- Visualization: Matplotlib, Seaborn
- Explainable AI: Grad-CAM
- Voice Alerts: gTTS
- Development Environment: Jupyter Notebook / Google Colab
- Version Control: Git and GitHub

## 📁 Proposed Repository Structure

```text
Driver-Distraction-Detection/
│
├── dataset/
│   └── README.md
│
├── notebooks/
│   ├── 01_Data_Exploration.ipynb
│   ├── 02_Data_Preprocessing.ipynb
│   ├── 03_Model_Training.ipynb
│   ├── 04_Model_Evaluation.ipynb
│   ├── 05_GradCAM_Explainability.ipynb
│   └── 06_Risk_Aware_Alerts.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── models.py
│   ├── evaluation.py
│   ├── gradcam.py
│   └── alert_system.py
│
├── results/
│   ├── figures/
│   └── tables/
│
├── paper/
│   └── research_paper.pdf
│
├── requirements.txt
├── README.md
└── .gitignore
