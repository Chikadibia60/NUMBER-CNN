# Handwritten Digit Classification using CNN

## Overview

This project implements a **Convolutional Neural Network (CNN)** using PyTorch to classify handwritten digits from the **MNIST dataset**.

The model was trained on grayscale digit images (0–9) and achieved a final training accuracy of **98.30%**.

---

# Technologies Used

* PyTorch
* Pandas
* Matplotlib
* Scikit-learn
* Seaborn

---

# Project Pipeline

1. Loaded and processed MNIST CSV data
2. Converted data into PyTorch tensors
3. Reshaped and normalized images
4. Built a CNN architecture with:

   * Convolution layers
   * Max pooling
   * ReLU activation
   * Fully connected layers
5. Trained the model using Adam optimizer and CrossEntropyLoss
6. Evaluated performance using:

   * Accuracy curve
   * Loss curve
   * Confusion matrix
   * Prediction testing

---

# Model Performance

| Epochs | Final Accuracy |
| ------ | -------------- |
| 13     | 98.30%         |

Sample Prediction:

```python
PREDICTED: tensor([7, 2, 1, 0, 4, 1, 4, 9, 5, 9])
ACTUAL   : tensor([7, 2, 1, 0, 4, 1, 4, 9, 5, 9])
```

---

# Key Skills Demonstrated

* Deep Learning
* Computer Vision
* CNN Architecture
* PyTorch
* Data Preprocessing
* Model Evaluation
* Neural Network Training

---

# Run the Project

```bash
pip install torch pandas matplotlib seaborn scikit-learn
```

```bash
python mnist_cnn.py
```

---

# Author

**Obiaeli Chika**
Machine Learning & Deep Learning Enthusiast

* [LinkedIn](https://www.linkedin.com?utm_source=chatgpt.com)
* [GitHub](https://github.com?utm_source=chatgpt.com)

