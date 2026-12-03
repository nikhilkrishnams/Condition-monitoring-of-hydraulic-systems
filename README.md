# Condition-monitoring-of-hydraulic-systems

A machine learning project that uses an Artificial Neural Network (ANN) to classify the cooling condition of a hydraulic system from pressure, flow, and temperature sensor measurements

PROJECT OVERVIEW

Monitoring cooler performance is important for the reliable operation of hydraulic equipment. This project develops a supervised classification model to identify three operating conditions from historical sensor data

Cooler condition                                   Class label

Near failure (3% cooling efficiency)                    0
Reduced efficiency (20% cooling efficiency)             1
Full efficiency (100% cooling efficiency)               2

The project covers exploratory data analysis, preprocessing, ANN training, evaluation, comparison with a Logistic Regression baseline, and saving model outputs


DATASET

The project uses cooling_system_real_sensor_data.csv, a processed version of the UCI Condition Monitoring of Hydraulic Systems dataset. 

RESULTS

The uploaded notebook records the following results on its held-out test split

MODEL                               TEST ACCURACY

Logistic Regression                    98.87%
Artificial Neural Network              99.77%


LIMITATIONS AND FUTURE WORK

Although the model achieved good accuracy, there are still some areas that can be improved.

- The model currently uses an existing dataset rather than live sensor readings from a hydraulic system.
- It uses average sensor values, so sudden changes or fluctuations in pressure, flow, and temperature may not be fully captured.
- Since the data was randomly divided for training and testing, some similar readings may appear in both sets. Testing with completely new data would help confirm how well the model performs.
- The project mainly focuses on predicting the cooling condition of a hydraulic system rather than identifying every possible system fault.
- In the future, the model could be improved by using more detailed sensor data, testing it on different hydraulic systems, and connecting it to live sensors for real-time condition monitoring.

PROJECT SCOPE 

This is an educational machine learning classification project. It is not a validated safety-critical fault detection or automatic equipment shutdown system
