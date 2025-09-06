# Machine Learning-Based Insider Threat Detection System

## Overview

This project implements a comprehensive machine learning-based system for detecting insider threats using user activity logs. The system analyzes behavioral patterns from the CERT Insider Threat Dataset v5.2 to identify malicious activities by trusted individuals within an organization.

## 🎯 Key Features

- **Efficient Processing**: Optimized for low memory usage and standard laptop deployment
- **Multiple ML Models**: Baseline (Logistic Regression) and advanced (Random Forest) implementations
- **Comprehensive Analysis**: Feature engineering, model evaluation, and interpretability insights
- **Real-world Dataset**: Uses preprocessed CERT Insider Threat Dataset v5.2 from Carnegie Mellon University
- **Plug-in Architecture**: Easy dataset replacement capability

## 📊 Dataset

The project uses a preprocessed subset of the CERT Insider Threat Dataset v5.2, featuring:
- **Size**: 693,649 records with 830 features
- **Features**: Daily aggregated user behavioral data including:
  - Logon/logoff patterns
  - File access activities
  - Email communications
  - Device connections
  - HTTP activities
- **Labels**: Binary classification (normal vs. insider threat)

## 🚀 Quick Start

### Prerequisites
```bash
pip install pandas numpy scikit-learn matplotlib seaborn requests
```

### Running the Analysis
1. Clone this repository
2. Open `logs-threat-detection-system.ipynb` in Jupyter Notebook/Lab
3. Run all cells to execute the complete pipeline

The notebook automatically downloads the required dataset (~50MB) on first run.

## 🔬 Methodology

### 1. Data Preprocessing
- Memory optimization through type downcasting
- Missing value imputation using median
- Feature standardization
- Binary label encoding

### 2. Feature Engineering
- USB file access ratios
- External email communication patterns
- Unusual working hour detection
- Behavioral anomaly indicators

### 3. Model Training
- **Baseline**: Logistic Regression with liblinear solver
- **Advanced**: Random Forest (100 estimators, depth=10)
- 80/20 train-test split with stratification

### 4. Evaluation Metrics
- Accuracy, Precision, Recall, F1-Score
- ROC-AUC analysis
- Confusion matrix visualization
- Feature importance analysis

## 📈 Results

The system demonstrates effective insider threat detection with:
- **Random Forest**: Superior ROC-AUC performance
- **Key Indicators**: File access anomalies and email volume patterns
- **Interpretability**: Clear feature importance rankings
- **Efficiency**: Low resource consumption suitable for production deployment

## 🛠️ Technical Architecture

### Memory Optimization
- Pandas datatype optimization
- Efficient data handling for large datasets
- Streamlined preprocessing pipeline

### Scalability Features
- Plug-in dataset architecture
- Configurable model parameters
- Modular evaluation framework

## 📁 Project Structure

```
Logs-Threat-Detection-Stem/
├── logs-threat-detection-system.ipynb  # Main analysis notebook
├── README.md                          # This file
├── .gitignore                         # Git ignore rules
└── day-r5.2.csv.gz                   # Dataset (auto-downloaded)
```

## 🔍 Key Insights

1. **File Access Patterns**: Unusual USB file operations strongly indicate insider threats
2. **Communication Anomalies**: High external email volumes correlate with data exfiltration attempts
3. **Temporal Patterns**: Activities outside normal working hours show elevated risk
4. **Model Performance**: Random Forest provides superior threat detection capabilities

## 🚀 Future Enhancements

- Real-time log streaming integration
- Deep learning anomaly detection models
- Extended CERT dataset analysis
- Production deployment optimization
- Interactive dashboard development

## 📄 License

This project is for educational and research purposes, using publicly available academic datasets.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for improvements and suggestions.

## 📚 References

- CERT Insider Threat Dataset v5.2, Carnegie Mellon University
- Scikit-learn Machine Learning Library
- Pandas Data Analysis Library