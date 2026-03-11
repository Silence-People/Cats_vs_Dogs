# Cats vs Dogs Image Classification using CNN (PyTorch)

This project implements a **Convolutional Neural Network (CNN)** using **PyTorch** to classify images of **cats and dogs**.

The model learns visual features from images and predicts whether an image belongs to a **cat or a dog**.

---

# Dataset

The dataset contains images organized into two folders:

* **Cats**
* **Dogs**

Total images:

* **12,500 Cat images**
* **12,500 Dog images**

Images are split into **training and testing datasets** for model evaluation.

---

# Technologies Used

* Python
* PyTorch
* Torchvision
* NumPy
* Matplotlib

---

# Model Architecture

The CNN consists of multiple convolution and fully connected layers:

```text
Input Image (3 × 64 × 64 or 128 × 128)
↓
Convolution Layer + ReLU
↓
MaxPooling
↓
Convolution Layer + ReLU
↓
MaxPooling
↓
Convolution Layer + ReLU
↓
MaxPooling
↓
Fully Connected Layer
↓
Output Layer (1 neuron for binary classification)
```

---

# Training Details

* **Loss Function:** BCEWithLogitsLoss
* **Optimizer:** Adam
* **Batch Size:** 64
* **Activation for prediction:** Sigmoid

---

# Evaluation

The model predicts the probability of an image being a **dog or cat** using a sigmoid activation function and converts it to a class using a threshold of **0.5**.

Example:

```python
probs = torch.sigmoid(outputs)
preds = (probs > 0.5).int()
```

---

# Key Learning Outcomes

* Implementing **CNN architectures in PyTorch**
* Working with **image datasets using ImageFolder**
* Binary classification using **BCEWithLogitsLoss**
* Understanding **training, validation, and model evaluation**
