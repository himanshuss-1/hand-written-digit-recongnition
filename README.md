# Handwritten Digit Recognition using Artificial Neural Networks (ANN)

## 📌 Project Overview

This project implements a **Handwritten Digit Recognition System** using **Artificial Neural Networks (ANN)** on the **MNIST dataset**. Multiple neural network architectures are designed, trained, and evaluated to identify the best-performing model for handwritten digit classification.

The project compares different combinations of hidden layers, neurons, and activation functions while analyzing their accuracy, generalization ability, and computational efficiency.

---

## 🚀 Features

- Load and preprocess the MNIST handwritten digit dataset
- Normalize image pixel values
- Build multiple ANN architectures using TensorFlow/Keras
- Compare different activation functions:
  - Sigmoid
  - ReLU
- Train and validate multiple models
- Evaluate performance using:
  - Test Accuracy
  - Validation Accuracy
  - Confusion Matrix
  - Learning Curves
  - Generalization Gap
- Save the best-performing trained model

---

## 🛠️ Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn

---

## 📂 Project Structure

```
Handwritten-Digit-Recognition/
│
├── handwritten-digit-recognition.ipynb
├── README.md
└── saved_model/ (optional)
```

---

## 📊 Dataset

The project uses the **MNIST Handwritten Digit Dataset**, which contains:

- 60,000 training images
- 10,000 testing images
- Image size: **28 × 28 pixels**
- Classes: **Digits 0–9**

---

## 🧠 Models Implemented

Four ANN architectures were developed and compared.

| Model | Hidden Layers | Neurons | Activation |
|--------|--------------|---------|------------|
| Model 1 | 2 | 16 | Sigmoid |
| Model 2 | 2 | 16 | ReLU |
| Model 3 | 2 | 64 | Sigmoid |
| Model 4 | 2 | 64 | ReLU |

All models use:

- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Output Activation: Softmax

---

## 📈 Evaluation Metrics

The models are evaluated using:

- Training Accuracy
- Validation Accuracy
- Test Accuracy
- Generalization Gap
- Confusion Matrix
- Learning Curves

---

## 📷 Results

The experimental analysis showed that:

- Increasing the number of neurons improved performance.
- ReLU activation generally performed better than Sigmoid.
- The best model achieved high classification accuracy on the MNIST test dataset.
- The generalization gap remained very small, indicating minimal overfitting.
- Learning curves confirmed stable training and validation performance.

---

## 💾 Model Saving

The best-performing model is saved for future inference and deployment.

---

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/your-username/Handwritten-Digit-Recognition.git
```

### 2. Navigate to the project directory

```bash
cd Handwritten-Digit-Recognition
```

### 3. Install dependencies

```bash
pip install tensorflow numpy pandas matplotlib seaborn
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```
handwritten-digit-recognition.ipynb
```

Run all cells.

---

## 📌 Future Improvements

- Implement Convolutional Neural Networks (CNN)
- Hyperparameter tuning
- Data augmentation
- Deploy as a web application
- Real-time handwritten digit recognition
- Convert the model to TensorFlow Lite for mobile deployment

---

## 🎯 Learning Outcomes

Through this project, I learned:

- Data preprocessing for image classification
- Building ANN models using TensorFlow/Keras
- Hyperparameter comparison
- Model evaluation techniques
- Confusion matrix analysis
- Detecting overfitting using learning curves and generalization gap

---

## 👨‍💻 Author

**Himanshu Sharma**

B.Tech Student | AI & Machine Learning Enthusiast | Embedded Systems & IoT Learner

---

## 📜 License

This project is open-source and available under the **MIT License**.
