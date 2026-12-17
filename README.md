# Intelligent Air Quality Prediction and Environmental Monitoring System

## Project Overview
This project uses Machine Learning techniques to predict high carbon monoxide (CO) levels based on environmental data from the UCI Air Quality dataset.

## Objective
To develop a machine learning-based system that predicts whether the carbon monoxide level exceeds a defined threshold using environmental measurements.

## Dataset
- UCI Air Quality Dataset
- Original dataset: 9471 rows and 17 columns
- Prepared dataset: 7674 rows and 20 columns
- Missing values were handled during preprocessing.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Flask
- HTML
- CSS

## Machine Learning Models
1. L1 Logistic Regression
2. Ridge Classifier

**Selected Model:** L1 Logistic Regression

## Methodology
1. Dataset inspection
2. Data cleaning and missing value handling
3. Data preprocessing
4. Feature engineering
5. Model training and comparison
6. Model evaluation
7. Flask web application development

## Application Features
- Single air quality prediction
- Batch prediction using CSV files
- Prediction result with high CO probability

## Model Performance
- Accuracy: 95.31%
- Precision: 72.50%
- Recall: 89.51%
- F1 Score: 0.8011
- ROC-AUC: 0.9854

## Project Structure
- `app.py` – Flask application
- `dataset/` – Original and prepared datasets
- `notebooks/` – Data inspection, preprocessing, feature engineering and model training scripts
- `results/` – Trained model and evaluation results
- `templates/` – Web application HTML template
- `requirements.txt` – Required Python libraries

## How to Run

1. Clone or download this repository.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Run the application:

```bash
python app.py
```

4. Open the local URL displayed in the terminal.

## Internship Details
- **Student:** Kotapati Sushmitha Reddy
- **Student Code:** DAS015518
- **Domain:** AI & Machine Learning
- **Internship ID:** 7191

## Conclusion
This project provided practical experience in data analysis, preprocessing, feature engineering, machine learning model development, evaluation, and Flask application development.
