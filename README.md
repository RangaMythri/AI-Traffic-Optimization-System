# AI Traffic Optimization System

An AI-based traffic management project that combines vehicle detection, predictive traffic signal timing, congestion analysis, and alternative route identification.

## Project Overview

The **AI Traffic Optimization System** aims to demonstrate how Artificial Intelligence and computer vision can be used to analyze traffic conditions and support better traffic management decisions.

The project consists of three main modules.

## Modules

### 1. Vehicle Detection and Counting
- Uses YOLO11 Nano for vehicle detection.
- Uses ByteTrack to track detected vehicles.
- Identifies cars, motorcycles, buses, and trucks.
- Divides the video frame into four road sections (A, B, C, and D).
- Counts unique tracked vehicles in each section.

### 2. Predictive Traffic Signal Optimization
- Uses a Random Forest Regression model.
- Predicts suitable green signal durations based on vehicle count, queue length, and waiting time.
- Demonstrates signal timing predictions for four road sections.

### 3. Traffic Congestion Analysis and Alternative Route Detection
- Classifies traffic conditions as low, moderate, or high congestion.
- Uses a predefined road network with weighted connections.
- Applies congestion penalties to road connections.
- Uses Dijkstra's algorithm to identify an alternative route.

## Technologies Used

- Python
- Google Colab
- YOLO11 Nano
- OpenCV
- ByteTrack
- Scikit-learn
- Pandas
- NumPy
- Flowgorithm

## Project Workflow

1. Upload a traffic video.
2. Detect and track vehicles.
3. Count vehicles across four road sections.
4. Predict green signal timings.
5. Analyze congestion levels.
6. Identify an alternative route using Dijkstra's algorithm.

## How to Run

1. Open the Jupyter Notebook in Google Colab.
2. Run the cells in sequence.
3. Upload a traffic video when prompted.
4. View the vehicle counts, predicted signal timings, congestion levels, and alternative route.

## Installation

Install the required Python libraries:

```bash
pip install ultralytics opencv-python-headless scikit-learn pandas numpy
```

## Limitations

- The signal prediction model uses synthetic demonstration data.
- Traffic signal predictions are based on demonstration inputs.
- The road network and travel weights are predefined.
- The system does not directly control real traffic signals or access live traffic data.

## Future Enhancements

- Integrate real-time CCTV traffic feeds.
- Use actual traffic datasets for model training.
- Improve signal timing using real-time traffic conditions.
- Integrate live navigation and route information.

## Conclusion

This project demonstrates the potential of combining computer vision, machine learning, and graph algorithms to support intelligent traffic analysis and optimization.
