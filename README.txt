# Early Sepsis Prediction using LSTM-GAT

This repository contains the code used in the manuscript:

Khorram et al., Early Detection of Sepsis using Temporal Graph Attention Networks.

## Overview

We developed deep learning models to predict sepsis onset using 10-hour windows of ICU clinical data.
The main architecture combines LSTM temporal modeling with Graph Attention Networks (GAT) to capture inter-feature relationships.

## Repository Structure

01_preprocessing_and_windowing.ipynb  
- Data preprocessing  
- Forward-fill imputation  
- MICE numerical imputation  
- Window generation

02_train_eval_lstm_gat.ipynb  
- Model training and evaluation  
- Utility score calculation  
- SHAPGradient feature attribution  
- Temporal interval analysis  

## Requirements

Python 3.10+

Key packages:
- torch
- torch_geometric
- scikit-learn
- pandas
- numpy
- shap

Install with:

pip install -r requirements.txt

## Data Availability

PhysioNet Challenge dataset and MIMIC-III dataset were used.
Due to licensing restrictions, raw data are not included.
Users must obtain access separately.

## Reproducibility Notes

- Paths must be updated locally before running notebooks.
- Utility score, SHAP analysis, and temporal evaluation are provided as supplementary analyses.
