ENERGY EFFICIENCY PREDICTIONS IN BUILDINGS - WEEK 2

This project analyzes building architectural features to predict energy efficiency (heating and cooling loads) using classic machine learning regression models.

Project Overview

Predicts energy efficiency (heating and cooling loads) for buildings Uses Python with pandas, scikit-learn, matplotlib, and seaborn Implements Linear Regression, Decision Tree Regressor, and Random Forest Regressor Evaluates models using RMSE and R² metrics

📊 Dataset

Features: Wall area, roof area, surface area, glazing area, orientation, etc.

Target variables: Heating load (Y1), Cooling load (Y2)

The dataset is loaded and briefly explored within the notebook

Getting Started Requirements

Python 3.6+ pandas numpy matplotlib seaborn scikit-learn

Project Structure

Energy-Efficiency-Prediction-in-Buildings-Week-2-Task.ipynb: Main notebook with data loading, preprocessing, modeling, and evaluation

dataset.xlsx: Raw data (make sure to provide or download as needed)

Results

Provides exploratory data analysis and feature importances Compares regression model performances Best model (Random Forest) gives the highest accuracy for energy predictions

Acknowledgements

Dataset and framework inspired by classic energy efficiency research and similar projects on energy use in buildings
