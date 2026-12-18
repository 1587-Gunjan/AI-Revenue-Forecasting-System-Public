AI Revenue Forecasting System
An end-to-end machine learning project for forecasting streaming revenue across multiple countries using historical sample data.

Project Overview
The AI Revenue Forecasting System uses machine learning models to estimate revenue based on country, date, subscriber count, and marketing spend. It provides REST API endpoints through FastAPI for country-specific and all-country predictions.

Note: The included dataset is synthetic sample data created for educational and demonstration purposes. It does not represent actual company revenue.

Key Features

Data ingestion and preprocessing
Exploratory Data Analysis (EDA) with visualizations
Comparison of multiple machine learning models
Baseline versus best-model performance visualization
Country-specific revenue predictions
Predictions for all supported countries
FastAPI-based REST API
Unit tests for API, model, and logging
Performance monitoring
Docker support

Technology Stack

Python
Pandas and NumPy
Scikit-learn
FastAPI
Pytest
Matplotlib and Seaborn
Docker

Supported Countries

India
USA
UK
Canada
Australia

Project Structure

revenue-forecasting-system/
├── api/
├── data/
│   ├── raw/
│   └── processed/
├── src/
├── tests/
├── visualizations/
├── Dockerfile
├── requirements.txt
├── run_tests.bat
├── run_tests.sh
└── README.md

Installation and Setup

git clone https://github.com/subash1625be23-dotcom/AI-Revenue-Forecasting-System.git
cd AI-Revenue-Forecasting-System/revenue-forecasting-system

Create and activate a virtual environment:

python -m venv venv

Windows PowerShell:
.\venv\Scripts\Activate.ps1

Install dependencies:
pip install -r requirements.txt

Run the API
uvicorn api.main:app --reload

Project Purpose

This project demonstrates an end-to-end machine learning workflow, from data ingestion and model training to API deployment, testing, and performance monitoring.
