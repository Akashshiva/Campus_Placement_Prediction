# Campus Placement Prediction

A Streamlit application that estimates a student's placement outcome from academic history, work experience, employability-test score, and MBA specialization.

## Overview

This project demonstrates an end-to-end supervised machine-learning workflow for a campus-placement prediction use case. The included application gathers student attributes, transforms them with a saved preprocessing pipeline, and uses a trained Support Vector Classifier (SVC) to generate a placement prediction.

## Features

- Interactive Streamlit interface
- Input fields for secondary, higher-secondary, undergraduate, and employability-test performance
- Categorical inputs for education background, work experience, and MBA specialization
- Serialized preprocessing pipeline and trained model
- Docker and Elastic Beanstalk deployment configuration

## Technology Stack

Python · Streamlit · scikit-learn · Pandas · NumPy · Docker

## Project Structure

```text
.
├── Campus_Placement_Prediction.ipynb  # Exploration and model development
├── app.py                             # Streamlit application
├── model_pkl                          # Serialized classifier
├── pipeline.pkl                       # Serialized preprocessing pipeline
├── requirements.txt                   # Runtime dependencies
├── docker-compose.yml                 # Container configuration
└── Dockerrun.aws.json                 # Elastic Beanstalk configuration
```

## Getting Started

### Installation

```bash
git clone https://github.com/Akashshiva/Campus_Placement_Prediction.git
cd Campus_Placement_Prediction
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate
pip install -r requirements.txt
```

### Run Locally

```bash
streamlit run app.py
```

Open the local URL shown by Streamlit, complete the form, and select **Predict Placement**.

## Input Variables

The model uses student information including gender, school and college percentages, education boards and specialization, work experience, employability-test score, and MBA specialization.

## Important Notes

- This is an educational project; it should not be used as the sole basis for hiring or academic decisions.
- Predictions reflect the dataset and modeling choices used during training and may not generalize to other institutions or populations.

## License

No license has been specified. Add a license before using or distributing this project beyond personal or educational purposes.
