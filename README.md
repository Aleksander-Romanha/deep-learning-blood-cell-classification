# Blood Cell Classification: MLP, CNN & DenseNet

This repository contains an applied deep learning project exploring various neural network architectures for the classification of peripheral blood cell images.

## 📌 Project Overview

The objective of this project is to accurately classify peripheral blood cell images into 8 distinct categories (Basophils, Eosinophils, Erythroblasts, Immature Granulocytes, Lymphocytes, Monocytes, Neutrophils, and Platelets).

The study explores and compares the performance of:
- **Multiple Layer Perceptrons (MLP)**
- **Standard Convolutional Neural Networks (CNN)**
- **Advanced Architectures** inspired by DenseNets to solve this multi-class classification problem.

### Key Highlights:
- **Deep Learning Pipelines:** Complete end-to-end training and evaluation pipelines using TensorFlow/Keras.
- **Architectural Comparison:** Evaluating the feature extraction capabilities of dense layers vs. spatial convolutions vs. densely connected convolutional blocks.
- **Performance Metrics:** Comprehensive evaluation using accuracy, F1-scores, and confusion matrices for all 8 cell types.

## 🛠️ Technologies Used
- **Python 3**
- **TensorFlow / Keras** (Deep Learning framework)
- **MedMNIST API**
- **Scikit-Learn** (Evaluation metrics)
- **Matplotlib & NumPy**

## 📊 Dataset
We utilize the **BloodMNIST** dataset, comprising 17,092 RGB microscopic images with a resolution of 28x28 pixels. The dataset provides a challenging benchmark for multi-class medical image classification.

## 🚀 How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/Aleksander-Romanha/deep-learning-blood-cell-classification.git
   cd deep-learning-blood-cell-classification
   ```

2. Activate your virtual environment and install the requirements:
   ```bash
   pip install -r requirements.txt
   ```

3. Open the Jupyter Notebook:
   ```bash
   jupyter notebook neural_networks.ipynb
   ```
