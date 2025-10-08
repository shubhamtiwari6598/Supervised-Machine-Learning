# Supervised-Machine-Learning
### 🧠 **1. Supervised Machine Learning (ML)**

Supervised ML is a type of machine learning where the model is trained using **labeled data** — meaning the input data already has the correct output (target).

* **Goal:** Learn a mapping from inputs (features) to outputs (labels).
* **Examples:** Predicting house prices, spam detection, disease diagnosis.
* **Types:**

  * **Regression:** Predict continuous values (e.g., price, temperature).
  * **Classification:** Predict discrete categories (e.g., spam or not spam, malignant or benign tumor).

**Steps:**

1. Collect and preprocess data
2. Split into training and testing sets
3. Train model on training data
4. Evaluate on test data using metrics (accuracy, F1-score, etc.)

---

### 📈 **2. Logistic Regression**

Despite its name, **Logistic Regression** is used for **classification**, not regression.

* **Purpose:** Predict the probability that a given input belongs to a certain class (usually binary: 0 or 1).
* **How it works:**

  * Uses the **sigmoid function** to convert linear outputs into probabilities between 0 and 1.
  * Decision boundary:
    [
    P(Y=1|X) = \frac{1}{1 + e^{-(b_0 + b_1X_1 + ... + b_nX_n)}}
    ]
  * If probability > 0.5 → class = 1, else → class = 0.

**Advantages:**

* Simple and interpretable
* Works well for linearly separable data

---

### 🧬 **3. Breast Cancer Detection Project (Using Supervised ML)**

**Objective:** Predict whether a breast tumor is **benign (non-cancerous)** or **malignant (cancerous)** using labeled medical data.

**Dataset Example:**

* Commonly used dataset: **Breast Cancer Wisconsin Dataset** (available in `sklearn.datasets`)
* Features: Radius, texture, smoothness, compactness, etc.
* Target: 0 (benign) or 1 (malignant)

**Workflow:**

1. **Data Loading:** Import dataset from sklearn or CSV file.
2. **Data Preprocessing:** Handle missing values, normalize/scale features.
3. **Split Data:** Train-test split (e.g., 80%–20%).
4. **Model Training:** Train Logistic Regression or other classifiers (e.g., SVM, Random Forest).
5. **Evaluation:** Measure accuracy, precision, recall, F1-score, ROC curve.
6. **Prediction:** Use the model to predict tumor type on new data.

**Outcome:**
The trained supervised model classifies whether a patient’s tumor is malignant or benign — helping early cancer detection.

---

