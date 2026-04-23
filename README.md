# 🩺 Diabetes Progression Prediction using ANN

![Python](https://img.shields.io/badge/Python-3.9-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-DeepLearning-orange)
![Model](https://img.shields.io/badge/Model-ANN-green)
![Dataset](https://img.shields.io/badge/Dataset-Sklearn-blue)

A deep learning project focused on predicting the **progression of diabetes** using an **Artificial Neural Network (ANN)** model built on the **Scikit-learn Diabetes dataset**.

---

# 📘 Project Overview

This project aims to model how diabetes progresses over time based on various medical features.

The workflow includes:

* Data loading and preprocessing
* Exploratory Data Analysis (EDA)
* ANN model design and training
* Model evaluation
* Performance improvement through tuning

The model helps in understanding how different features impact diabetes progression.

---

# 🎯 Objective

The key objectives of this project are:

🔹 Predict diabetes progression using ANN
🔹 Understand relationships between medical features and target
🔹 Apply preprocessing techniques for better model performance
🔹 Evaluate regression performance metrics
🔹 Improve model using hyperparameter tuning

---

# 📂 Dataset Information

The dataset used is the **Diabetes dataset from Scikit-learn**.

### Dataset Details

| Feature      | Description                 |
| ------------ | --------------------------- |
| Samples      | 442                         |
| Features     | 10                          |
| Target       | Disease progression measure |
| Feature Type | Numerical                   |

---

# 🧹 Data Preprocessing

The following preprocessing steps were applied:

### ✔ Handling Missing Values

* Dataset checked for missing values (none present)

### ✔ Normalization

* Features scaled using StandardScaler / normalization techniques

### ✔ Train-Test Split

* Dataset split into training and testing sets (e.g., 80:20)

---

# 📊 Exploratory Data Analysis (EDA)

EDA was performed to understand the dataset:

* Distribution of features
* Correlation analysis
* Feature vs target relationship visualization

### Techniques Used:

✔ Histograms
✔ Scatter plots
✔ Heatmaps

---

# 🧠 ANN Model Architecture

A simple Artificial Neural Network was designed with:

### Architecture:

* Input Layer (10 features)
* Hidden Layer(s) with ReLU activation
* Output Layer (Linear activation for regression)

### Components Used:

✔ Dense Layers
✔ Activation Functions
✔ Loss Function

---

# ⚙ Model Training

The model was trained using the training dataset.

### Training Configuration:

* Loss Function: Mean Squared Error (MSE)
* Optimizer: Adam
* Epochs: 50–100
* Batch Size: 16 / 32

---

# 📊 Model Evaluation

The model performance was evaluated on test data.

### Metrics Used:

* Mean Squared Error (MSE)
* R² Score

---

# 🚀 Model Improvement

To enhance performance, the following experiments were conducted:
✔ Changing number of hidden layers
✔ Tuning number of neurons
✔ Trying different activation functions
✔ Adjusting learning rate and epochs

Performance improvements were recorded and compared.

---

# 🛠 Tech Stack

| Tool                 | Purpose                 |
| -------------------- | ----------------------- |
| Python               | Programming             |
| TensorFlow / Keras   | Deep Learning           |
| NumPy                | Numerical operations    |
| Pandas               | Data handling           |
| Matplotlib / Seaborn | Visualization           |
| Scikit-learn         | Dataset & preprocessing |

---

# 📁 Repository Structure

```
diabetes-ann-project/

│
├── Deep_Learning_Module_End.ipynb
├── README.md
└── Assignment_Document.pdf
```

---

# 🚀 How to Run the Project

### 1️⃣ Install Dependencies

```bash
pip install tensorflow numpy pandas matplotlib seaborn scikit-learn
```

### 2️⃣ Run the Notebook

* Load dataset
* Preprocess data
* Perform EDA
* Build ANN model
* Train model
* Evaluate performance

---

# 🧠 Key Learning Outcomes

✔ Understanding ANN for regression problems
✔ Data preprocessing and normalization
✔ Model training and evaluation
✔ Hyperparameter tuning
✔ Interpreting model performance

---

# 📌 Academic Submission

This project was developed as part of a **Deep Learning Module End Assignment**.
It demonstrates the implementation of an **Artificial Neural Network (ANN)** to predict **diabetes progression** using real-world medical data.
