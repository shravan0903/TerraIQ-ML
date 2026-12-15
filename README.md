# TerraIQ – Agricultural Land Suitability & Comparative Analysis Using ML

## Project Overview

TerraIQ is a machine learning project designed to predict suitable crops and compare agricultural plots based on soil nutrients and environmental conditions.

## Project Objectives

- Analyze soil and environmental characteristics.
- Predict suitable crops using machine learning.
- Compare the performance of classification algorithms.
- Rank agricultural plots for a selected crop.

## Dataset

- Total records: 2,200
- Input features: 7
- Crop categories: 22
- Target variable: Crop label

### Input Features

- Nitrogen (N)
- Phosphorus (P)
- Potassium (K)
- Temperature
- Humidity
- Soil pH
- Rainfall

## Project Methodology

1. Data understanding and cleaning
2. Exploratory data analysis
3. Feature selection
4. Train-test splitting
5. Machine learning model training
6. Model evaluation and cross-validation
7. Feature importance analysis
8. Crop suitability prediction
9. Comparative land analysis

## Machine Learning Algorithms

- Decision Tree Classifier
- Random Forest Classifier

## Model Performance

| Model | Test Accuracy | CV Accuracy |
|---|---:|---:|
| Decision Tree | 97.95% | 98.52% |
| Random Forest | 99.55% | 99.32% |

### Best Model: Random Forest

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 99.55% |
| Precision | 99.57% |
| Recall | 99.55% |
| F1 Score | 99.55% |

Precision, recall and F1 score use macro averaging.

## Key Features

- Crop suitability prediction
- Agricultural data visualization
- ML model performance comparison
- Feature importance analysis
- Comparative agricultural land ranking

## Comparative Land Analysis

The project compares hypothetical agricultural plots using model-derived scores for a selected crop, extending conventional crop recommendation into comparative land evaluation.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## How to Run

1. Download the repository.
2. Install the required libraries using `pip install -r requirements.txt`.
3. Obtain the dataset and place it in the project folder.
4. Open `TerraIQ_ML_PROJECT.ipynb`.
5. Run all notebook cells.

## Limitations

Model scores represent estimated crop classification probabilities rather than scientifically validated land suitability measurements. Real-world agricultural decisions require additional field validation.

## Conclusion

TerraIQ demonstrates the application of machine learning in agriculture through crop recommendation, predictive analytics and comparative land evaluation.