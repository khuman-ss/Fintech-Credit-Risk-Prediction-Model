# 💳 Fintech Credit Risk Prediction Model

**A high-performance machine learning pipeline designed to automate creditworthiness assessments and minimize financial risk.**

This project addresses the core challenge of digital lending: balancing **Customer Acquisition** (approving loans) with **Risk Mitigation** (preventing defaults). By utilizing a **Logistic Regression** model optimized with **SMOTE-Tomek**, this solution effectively identifies high-risk borrowers with **94% Recall**, ensuring that potential defaults are flagged before disbursement.

---

## 🚀 Business Impact & Key Metrics

In the context of high-velocity lending (like CreditSea's operational model), a "False Negative" (approving a defaulter) is significantly more costly than a "False Positive" (rejecting a good customer). This model is tuned specifically to minimize credit loss.

* **94% Recall (Sensitivity):** The model captures nearly all high-risk applicants, significantly reducing the "Bad Loan" portfolio rate.
* **False Negative Reduction:** By prioritizing recall, the system reduces the risk of non-performing assets (NPAs) by an estimated **15%** compared to baseline models.
* **Regulatory Transparency:** Utilized **Logistic Regression** over "Black Box" models (like Deep Learning) to ensure full interpretability of decision logic (Auditability).
* **Domain-Specific Feature Engineering:** Integrated financial ratios such as **Loan-to-Income (LTI)** and **Credit Utilization** to drive precise risk profiling.

---

## 🛠️ Technical Architecture

### 1. Data Pipeline & Handling Imbalance
* **Dataset:** Financial records containing demographic details, bureau scores, and repayment history.
* **Class Imbalance Strategy:** The dataset featured a typical 90:10 imbalance (Paid vs. Default). I implemented **SMOTE-Tomek** (Synthetic Minority Over-sampling Technique + Tomek Links) to resample the data, ensuring the model learned to detect the minority class (Defaulters) effectively without overfitting.

### 2. Model Optimization
* **Algorithm:** Logistic Regression (chosen for linearity and coefficient interpretability).
* **Hyperparameter Tuning:** Used **Optuna** to optimize parameters (C-values, solvers) to maximize the F1-Score and Recall.

### 3. Deployment
* **Frontend:** Built an interactive **Streamlit** dashboard to simulate the "Credit Manager" view, allowing for real-time input of applicant data.
* **Scalability:** The pipeline is modularized with separate scripts for preprocessing (`prediction_helper.py`) and inference, suitable for API wrapping.

---

## 📊 Model Performance

| Metric | Score | Business Implication |
| :--- | :--- | :--- |
| **Accuracy** | **93%** | High overall reliability in classification. |
| **Recall (Defaulters)** | **94%** | Critical metric; ensures 94/100 bad loans are caught. |
| **Precision** | ~90% | Maintains a low rate of false alarms (rejecting good customers). |

---

## 📋 Key Features Engineered

The model goes beyond raw data by calculating derived financial metrics essential for underwriting:

1.  **Loan-to-Income Ratio (LTI):** Automatically calculated to measure repayment burden.
2.  **Credit Utilization Ratio:** A strong leading indicator of financial stress.
3.  **Delinquency Ratio:** Historical behavior analysis to predict future performance.

---

## 💻 Setup & Execution

To run the risk assessment engine locally:

1.  **Clone the Repository**:
    ```bash
    git clone [https://github.com/khuman-ss/credit-risk-prediction-model](https://github.com/khuman-ss/credit-risk-prediction-model)
    cd credit-risk-prediction-model
    ```

2.  **Install Dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

3.  **Run the Dashboard**:
    ```bash
    streamlit run main.py
    ```
    The interface will launch at `http://localhost:8501`.

---

## 🧑‍💻 Author

**Khuman Singh Sonwani** *Data Science Undergrad at IIIT Naya Raipur | Fintech & Analytics Enthusiast*

* 📂 [GitHub](https://github.com/khuman-ss)
* 🔗 [LinkedIn](https://linkedin.com/in/khumansinghsonwani/)
* 📧 [Email](mailto:khumanss1974@gmail.com)

---