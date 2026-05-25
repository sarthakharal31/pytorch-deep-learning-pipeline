# PyTorch Deep Learning Pipeline

This project is a simple implementation of an end-to-end deep learning pipeline built using PyTorch.

## Overview

While learning deep learning, I wanted to understand how models actually work instead of just using high-level libraries.  
So I built this pipeline step by step, covering everything from data preprocessing to training and evaluation.

## Model Performance

![Model Performance](model_performance.png)

## Pipeline Overview

![Pipeline](model_pipeline.png)

## Training Loop

![Training Loop](training_loop.png)

## Pipeline Steps

- Data preprocessing (scaling and encoding)
- Custom Dataset and DataLoader
- Neural Network model
- Training loop (forward pass and backpropagation)
- Model evaluation

## Dataset

Breast Cancer Dataset  

The dataset is loaded directly within the notebook using scikit-learn, so no separate CSV file is included.

## Results

- Accuracy: 96%
- Loss: 0.001422

## Project Structure

- `pytorch_training_pipeline.ipynb` — main notebook  
- `model_performance.png` — model results  
- `model_pipeline.png` — pipeline overview  
- `training_loop.png` — training loop snippet  

## Tech Stack

- Python  
- PyTorch  
- NumPy  
- Pandas  
- scikit-learn  

## How to Run

1. Clone the repository  
2. Open the notebook in Jupyter Notebook or Google Colab  
3. Run all cells  

---

This project is part of my learning journey in deep learning.
