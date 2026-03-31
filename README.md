# 📊 Data Normalization & Data type conversion using Python

## 🎯 Aim
To study and implement different data preprocessing techniques such as normalization and encoding using Python libraries.

---

## 🛠️ Tools Used
- Python  
- Pandas – Data manipulation and analysis  
- NumPy – Numerical operations  
- Scikit-learn – Encoding and preprocessing tools  
- Jupyter Notebook – Implementation environment  

---

## 📚 Theory

### 🔹 Data Normalization
Data normalization is a technique used to scale numerical data into a common range.
It is also used for improving the performance and accuracy of machine learning models.

#### Types of Normalization:

- **Min-Max Normalization**
  - Scales data between 0 and 1  
  - Formula:
    ```
    (x - min(x)) / (max(x) - min(x))
    ```

- **Z-Score Normalization**
  - Centers data around mean with standard deviation  
  - Formula:
    ```
    (x - mean) / std
    ```

- **Decimal Scaling**
  - Scales values by moving the decimal point  
  - Formula:
    ```
    x / 10^j
    ```

---

### 🔹 Data Encoding
Encoding converts categorical data into numerical form so that machine learning algorithms can process it.

#### Types of Encoding:

- **Label Encoding**
  - Assigns a unique integer to each category  
  - Example: Male → 1, Female → 0  

- **One-Hot Encoding**
  - Converts categories into binary columns  

- **Dummy Encoding**
  - Similar to one-hot encoding but removes one column to avoid redundancy  

---

### 🔹 Importance of Preprocessing
- Improves model accuracy  
- Ensures uniform data distribution  
- Helps algorithms converge faster  
- Removes bias due to scale differences  

---

## ✅ Advantages
- Improves performance of machine learning models  
- Helps in faster convergence during training  
- Makes data comparable across features  
- Handles categorical data effectively  
- Reduces chances of bias due to large values  

---

## ❌ Disadvantages
- May lead to loss of interpretability  
- Not all algorithms require normalization  
- Improper scaling can distort data  
- One-hot encoding can increase dimensionality  
- Requires additional preprocessing time  

---

## 📌 Conclusion
This experiment demonstrates the importance of data preprocessing in machine learning.  
Various normalization techniques and encoding methods were successfully implemented using Python libraries.  
These techniques help in improving model efficiency, accuracy, and reliability by transforming raw data into a suitable format.
