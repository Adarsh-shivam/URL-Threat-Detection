# URL Threat Detection

A machine learning-based system for identifying and classifying potentially malicious and phishing URLs using multiple URL, domain, webpage, and HTML-based features.

---

## Overview

URL Threat Detection is a machine learning–based cybersecurity system designed to identify and classify phishing, malicious, and legitimate URLs. The project focuses on extracting discriminative characteristics from URLs and associated webpage metadata to detect potential threats using data-driven classification techniques.

The system implements an end-to-end URL threat classification pipeline, including data preprocessing, feature engineering, exploratory data analysis (EDA), feature selection, model training, and performance evaluation. Multiple machine learning algorithms are developed and benchmarked to analyze their effectiveness in distinguishing malicious URLs from legitimate web resources.

Key aspects of the project include URL-based feature extraction, statistical analysis, classification modeling, and comparative evaluation using standard machine learning metrics. The overall objective is to develop a scalable and systematic approach for automated phishing and malicious URL detection, with an emphasis on model performance, feature importance, and reliable threat classification.

---

## Key Features

* **URL Feature Extraction**

  * Extracts structural and lexical characteristics from URLs.
  * Analyzes properties such as URL length, special characters, suspicious patterns, and other URL-based indicators.

* **Domain & Webpage Analysis**

  * Incorporates domain-related and webpage-level characteristics.
  * Uses HTML and page-based attributes to identify potentially malicious websites.

* **Exploratory Data Analysis**

  * Performs statistical analysis and visualization of the dataset.
  * Examines feature distributions, relationships, correlations, and class characteristics.

* **Multiple Machine Learning Models**

  * Implements and evaluates several classification techniques.
  * Compares models using consistent evaluation metrics.

* **Performance Evaluation**

  * Evaluates models using:

    * Accuracy
    * Precision
    * Recall
    * F1-Score
  * Compares the strengths and weaknesses of different approaches.

---

## Machine Learning Approaches

### Support Vector Machine (SVM)

SVM-based classifiers are explored with different configurations and kernels to determine their effectiveness in distinguishing legitimate and malicious URLs.

### Decision Tree & Ensemble Models

Decision-tree-based approaches are implemented for interpretable classification, along with ensemble techniques to improve predictive performance.

The project explores approaches including:

* ID3
* C4.5
* CART
* Random Forest
* Bagging Classifier

### K-Nearest Neighbors (KNN)

Multiple KNN-based approaches are evaluated, including:

* Fuzzy KNN
* Weight Adjusted KNN
* Hassanat KNN
* Ensemble KNN

---

## Project Workflow

```text
                    URL / Website Data
                           │
                           ▼
                  Feature Extraction
                           │
                           ▼
                Data Preprocessing
                           │
                           ▼
               Exploratory Data Analysis
                           │
                           ▼
                 Feature Preparation
                           │
                           ▼
              ┌────────────┼────────────┐
              │            │            │
              ▼            ▼            ▼
             SVM       Decision Tree    KNN
              │            │            │
              └────────────┼────────────┘
                           ▼
                  Model Evaluation
                           │
                           ▼
                 Performance Comparison
```

---

## Dataset

The project uses a preprocessed dataset containing features associated with legitimate and phishing URLs.

The dataset is processed and prepared for machine learning through feature extraction, preprocessing, and exploratory analysis.

---

## Results

The implemented models are evaluated using standard classification metrics:

| Metric    | Purpose                              |
| --------- | ------------------------------------ |
| Accuracy  | Overall classification correctness   |
| Precision | Reliability of positive predictions  |
| Recall    | Ability to identify threats          |
| F1-Score  | Balance between precision and recall |

The results are used to compare different machine learning techniques and determine their effectiveness for URL threat detection.

---

## Repository Structure

```text
URL-Threat-Detection/
│
├── data_preprocessing.ipynb
├── svm-url-detection.ipynb
├── decision-trees.ipynb
├── knn-algorithms.ipynb
├── Preprocessed_data.csv
├── requirements.txt
└── README.md
```

---

## Getting Started

### Clone the Repository

```bash
gh repo clone Adarsh-shivam/URL-Threat-Detection
cd URL-Threat-Detection
```

Alternatively:

```bash
git clone https://github.com/Adarsh-shivam/URL-Threat-Detection.git
cd URL-Threat-Detection
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Project

The notebooks can be executed individually based on the required workflow:

1. Run the data preprocessing and analysis notebook.
2. Explore the processed dataset.
3. Run the SVM, Decision Tree, or KNN implementations.
4. Compare model performance using the generated evaluation metrics and visualizations.

---

## Technologies Used

* **Python**
* **Jupyter Notebook**
* **Scikit-learn**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Seaborn**
* **Machine Learning**
* **Cybersecurity / Phishing Detection**

---

## Project Goals

The primary goals of the project are to:

* Identify meaningful characteristics associated with malicious URLs.
* Apply machine learning techniques to URL threat classification.
* Compare different classification algorithms.
* Analyze model performance using multiple evaluation metrics.
* Explore approaches that can contribute to automated phishing and malicious URL detection.

---

## Contributors

This project was developed collaboratively as a **group project**, with contributions spanning data preprocessing, feature analysis, machine learning implementation, experimentation, and evaluation.

---

## License

This project is intended for **educational and research purposes**.
