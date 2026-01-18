# End-to-End SVM Classifier Application

A comprehensive Streamlit application demonstrating the complete machine learning pipeline for Support Vector Machine (SVM) classification, using the Iris dataset as an example.

**🚀 [Live Demo](https://svm-pred.streamlit.app/)** | **📦 [GitHub Repository](https://github.com/SaiSrikar0/SVM-project)**

![App Screenshot](images/app-screenshot.png)

## Overview

This project implements a full machine learning workflow including:
- **Data Ingestion**: Download or upload datasets
- **Exploratory Data Analysis (EDA)**: Visualize and understand your data
- **Data Cleaning**: Handle missing values with various strategies
- **Data Preprocessing**: Feature scaling and encoding
- **Model Training**: SVM classifier with configurable hyperparameters
- **Model Evaluation**: Performance metrics and visualizations

## Features

- **Interactive UI**: Built with Streamlit for easy interaction
- **Flexible Data Input**: Download the Iris dataset or upload your own CSV file
- **Configurable SVM Parameters**:
  - Kernel selection (linear, rbf, poly, sigmoid)
  - Regularization parameter (C)
  - Gamma selection (scale, auto)
- **Comprehensive Metrics**: Confusion matrix, classification report, and accuracy
- **Automated Logging**: Timestamp-based logging for monitoring execution

## Project Structure

```
svm project/
├── app.py                    # Main Streamlit application
├── requirements.txt          # Python dependencies
├── README.md                 # This file
└── data/
    ├── raw/                  # Raw datasets
    │   └── iris.csv
    └── cleaned/              # Processed datasets
        └── cleaned_iris_*.csv
```

## Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/SaiSrikar0/SVM-project.git
   cd SVM-project
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

Run the Streamlit application:

```bash
streamlit run app.py
```

The application will open in your default web browser at `http://localhost:8501`.

### Workflow Steps

1. **Step 1 - Data Ingestion**: 
   - Choose to download the Iris dataset or upload your own CSV file

2. **Step 2 - EDA**:
   - View dataset statistics (shape, missing values)
   - Visualize correlations with a heatmap

3. **Step 3 - Data Cleaning**:
   - Handle missing values using Mean, Median, or Drop Rows strategy

4. **Step 4 - Model Training**:
   - Configure SVM hyperparameters via the sidebar
   - Train the model on your data

5. **Step 5 - Model Evaluation**:
   - View confusion matrix
   - Analyze classification metrics (precision, recall, F1-score)
   - Check overall accuracy

## Dependencies

- **streamlit**: Interactive web framework
- **pandas**: Data manipulation and analysis
- **numpy**: Numerical computing
- **scikit-learn**: Machine learning models and preprocessing
- **matplotlib**: Plotting library
- **seaborn**: Statistical data visualization

## Configuration

### SVM Hyperparameters (Sidebar)

- **Kernel**: Type of kernel function (linear, rbf, poly, sigmoid)
- **C**: Regularization parameter controlling margin violations (0.01 - 10.0)
- **Gamma**: Kernel coefficient for rbf, poly, sigmoid kernels

## Output

The application generates:
- Cleaned datasets saved in `data/cleaned/` with timestamps
- Visualizations (correlation heatmap, confusion matrix)
- Classification metrics and model performance reports

## Notes

- The application uses session state to track data cleaning progress
- All operations are logged with timestamps for debugging and monitoring
- Data files are automatically organized in the `data/` directory structure

## Author

AI/ML Data Science Project - Week 11

---

For questions or improvements, please refer to the logged messages in the console output.
