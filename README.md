# Fuel Efficiency Predictor

## Overview
This project implements a Machine Learning (ML) model to predict fuel efficiency for Indian market vehicles. The model is trained on a dataset containing various features related to vehicles, such as engine displacement, horsepower, weight, acceleration, and fuel efficiency measured in kilometers per liter (km/l). By leveraging this data, the model can make predictions about the fuel efficiency of a vehicle based on its characteristics.

## Features
* Predicts fuel efficiency (kilometers per liter) of Indian market vehicles
* Built on top of state-of-the-art machine learning algorithms (Linear Regression)
* Compares multiple models (weight-based and horsepower-based predictions)
* Comprehensive data visualization and exploratory data analysis
* Model evaluation with multiple metrics (MSE, RMSE, MAE, R² Score)

## Dataset
The dataset (`auto-mpg.data`) contains information about 120 Indian market vehicles with the following features:
- **km_per_liter**: Fuel efficiency in kilometers per liter
- **cylinders**: Number of engine cylinders
- **displacement**: Engine displacement (cc)
- **horsepower**: Engine horsepower (HP)
- **weight**: Vehicle weight (kg)
- **acceleration**: 0-100 km/h acceleration time (seconds)
- **model_year**: Model year
- **origin**: Origin code
- **car_name**: Vehicle name/model

## Getting Started

### Prerequisites
Before you begin, ensure you have the following dependencies installed:
* Python 3.x
* Jupyter Notebook (for running the provided notebook)
* Required Python libraries: NumPy, Pandas, Scikit-Learn, Matplotlib

### Installation

1. Clone or download this repository to your local machine

2. Install the required Python libraries:
```bash
pip install numpy pandas scikit-learn matplotlib
```

### Running the Project

1. Open the Jupyter Notebook:
```bash
jupyter notebook Fuel_efficency_predictor.ipynb
```

2. Run all cells in the notebook to:
   - Load and preprocess the data
   - Perform exploratory data analysis
   - Train the fuel efficiency prediction models
   - Evaluate model performance
   - Visualize results

## Model Details

### Models Implemented
1. **Weight-based Linear Regression Model**: Predicts fuel efficiency based on vehicle weight
2. **Horsepower-based Linear Regression Model**: Predicts fuel efficiency based on engine horsepower

### Model Evaluation Metrics
The models are evaluated using:
- **Mean Squared Error (MSE)**: Measures the average squared difference between predicted and actual values
- **Root Mean Squared Error (RMSE)**: Square root of MSE, in the same units as the target variable
- **Mean Absolute Error (MAE)**: Average absolute difference between predictions and actual values
- **R² Score**: Coefficient of determination, measures how well the model explains the variance in the data

### Data Preprocessing
- Removes invalid data (electric vehicles with zero fuel efficiency values)
- Handles missing values in horsepower data
- Converts data types appropriately for analysis

## Results
The project provides:
- Scatter plots showing relationships between features and fuel efficiency
- Model performance comparisons
- Visualizations of actual vs predicted fuel efficiency
- Statistical analysis of model accuracy

## Project Structure
```
Fuel-Efficiency-main/
├── Fuel_efficency_predictor.ipynb  # Main Jupyter notebook with analysis
├── auto-mpg.data                   # Dataset file
├── README.md                       # This file
└── test.ipynb                      # Additional test notebook (if present)
```

## Notes
* The dataset focuses on Indian market vehicles with fuel efficiency measured in km/l (kilometers per liter)
* Electric vehicles are excluded from the analysis as they don't have fuel efficiency in km/l
* The models use simple linear regression, suitable for baseline predictions

## License
This project is for educational purposes.
