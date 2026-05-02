# Fake News Detection System

## Overview
A hybrid deep learning model combining LSTM and engineered features to classify news as real or fake.

## Models Used
- Logistic Regression (baseline)
- Naive Bayes (baseline)
- LSTM (final model)

## Evaluation Metrics
- Accuracy
- Precision, Recall, F1-score
- ROC-AUC

## Pipeline
Preprocessing → Feature Engineering → Model Training → Prediction

## Run
python src/train.py  
python src/predict.py