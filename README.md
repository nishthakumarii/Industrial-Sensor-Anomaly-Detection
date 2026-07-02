# Industrial Sensor Anomaly Detection using Machine Learning

## Overview

This project detects anomalous industrial sensor readings using machine learning techniques. It simulates sensor data from industrial equipment and identifies abnormal operating conditions that may indicate equipment malfunction or system failure.

## Business Problem

Industrial plants continuously monitor equipment through sensors. Detecting abnormal sensor readings early helps reduce downtime, maintenance costs, and unexpected equipment failures.

## Dataset

Simulated industrial sensor dataset containing:

- Temperature
- Pressure
- Vibration
- Humidity
- Voltage
- Current
- RPM

Target:
- 0 = Normal
- 1 = Anomaly

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Machine Learning Models

- Isolation Forest
- Random Forest

## Evaluation

Models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

## Key Findings

- Successfully identified abnormal sensor behavior.
- Feature importance highlighted the most influential sensor variables.
- Demonstrated how anomaly detection can support predictive maintenance.

## Future Improvements

- Use real industrial sensor data.
- Deploy the model using Flask or FastAPI.
- Stream live sensor data for real-time monitoring.
