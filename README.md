# Air Quality Classification Using Linear Machine Learning Models

## Project Overview

This project explores the implementation and evaluation of two linear classification algorithms using historical air-quality measurements collected across Beijing, China.

The analysis focuses on two custom machine learning implementations:

- **Perceptron:** Evaluated through its ability to converge on datasets with different levels of class separation.
- **Adaline (Adaptive Linear Neuron):** Evaluated through gradient descent, mean squared error, and the effects of different learning rates.

The objective is to understand how these algorithms behave when classifying daily air pollution measurements into clean-air and severe-pollution categories.

## Dataset

**Beijing Multi-Site Air Quality Data**

- Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/501/beijing+multi+site+air+quality+data)
- Collection period: March 2013 – February 2017
- Monitoring stations: 12
- Original observations: 420,768 hourly records

The hourly measurements are aggregated into daily averages to support the classification experiments.

## Methodology

The project follows these stages:

1. Acquire and prepare the historical air-quality dataset.
2. Aggregate hourly measurements into daily observations.
3. Perform exploratory data analysis.
4. Select CO and NO2 as model input features.
5. Define binary classification targets using PM2.5 thresholds.
6. Implement and evaluate custom Perceptron and Adaline classifiers.
7. Compare model convergence, training accuracy, and loss.

## Experimental Results

| Model | Experiment | Training Accuracy |
|---|---|---:|
| Perceptron | Wide-gap dataset | 100.00% |
| Perceptron | Narrow-gap dataset | 97.03% |
| Adaline | Learning rate 0.001 | 77.13% |
| Adaline | Learning rate 0.1 | 94.57% |

All reported accuracy values represent training performance, not evaluation on unseen data.

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Requests
- Google Colab
- Git and GitHub

## Repository Structure

```text
air-quality-classification/
├── notebooks/
│   └── air_quality_classification.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Running the Project

1. Clone this repository.
2. Install the required Python dependencies using `requirements.txt`.
3. Open the notebook in Google Colab or a compatible Jupyter environment.
4. Execute the notebook cells sequentially.

The notebook downloads the dataset directly from the UCI Machine Learning Repository.

## Limitations

- Model accuracy is evaluated using training data.
- Only CO and NO2 are used as input features.
- The classification thresholds are experimental choices, not official air-quality or public-health categories.
- Both algorithms are linear models and cannot represent nonlinear decision boundaries.

## Project Scope

This is an exploratory machine learning project focused on understanding foundational linear classification algorithms, gradient descent, model convergence, and evaluation.

It is not intended to provide operational air-quality forecasts or public-health assessments.