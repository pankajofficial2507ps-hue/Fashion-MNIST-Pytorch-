# 👕 Fashion-MNIST Classification using PyTorch

## Overview

This project implements a fully connected neural network (ANN) using PyTorch to classify images from the Fashion-MNIST dataset into 10 clothing categories.

The project was built as part of my deep learning learning journey to understand neural network training, overfitting, regularization techniques, and model evaluation.

---

## Dataset

Fashion-MNIST is a dataset consisting of grayscale images of fashion products.

- Training Images: 60,000
- Test Images: 10,000
- Image Size: 28 × 28
- Classes: 10

The dataset is downloaded automatically using torchvision.

---

## Model

The model was implemented using PyTorch and includes:

- Fully Connected Neural Network (ANN)
- ReLU Activation
- Batch Normalization
- Dropout (p = 0.3)
- Cross Entropy Loss

---

## Training Details

| Parameter | Value |
|-----------|------:|
| Epochs | 100 |
| Dropout | 0.3 |
| Framework | PyTorch |
| Training Platform | Google Colab (T4 GPU) |

---

## Results

- Training Accuracy: **93%**
- Test Accuracy: **89.5%**

The model demonstrates good generalization while reducing overfitting using Dropout and Batch Normalization.

---

## Requirements

Install the required libraries:

```bash
pip install -r requirements.txt
```

---

## Run

Simply open the notebook and execute all cells.

```
fashion_mnist_classifier.ipynb
```

---

## Key Learnings

- Building Neural Networks using PyTorch
- Forward and Backward Propagation
- Model Training
- Loss Functions
- Optimizers
- Overfitting
- Dropout
- Batch Normalization
- Model Evaluation

---

## Future Improvements

- Implement CNN architectures
- Hyperparameter tuning
- Data augmentation
- Compare different optimizers

## Author
- PANKAJ SHARMA

## Future Projects
- This project played a key role in understanding the basics of AI and ML. It gave a good hands on experience to train and test ML models. Projects that can arrive in the future will be based on CNN's, continuing the COIN-COUNTER series with a greate accuracy and a dashing COMBO of OpenCV and PyTorch.

## THANKS FOR READING..