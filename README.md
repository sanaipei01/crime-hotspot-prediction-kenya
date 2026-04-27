# Crime Hotspot Detection and Prediction System

## Overview

This project is a Machine Learning and Graph Neural Network (GNN)-based system for detecting, predicting, and visualizing crime hotspots in Nairobi, Kenya. The system analyzes crime data, identifies high-risk locations, generates hotspot maps, and proposes optimized patrol routes and resource allocation strategies for law enforcement agencies.

The project combines:

* Exploratory Data Analysis (EDA)
* Feature Engineering
* Graph Construction
* Graph Neural Network (GNN) Modeling
* Crime Hotspot Prediction
* Patrol Route Optimization
* Resource Allocation Visualization

---

## Problem Statement

Urban crime rates in Kenya continue to rise, creating safety challenges for citizens and law enforcement agencies. Traditional crime monitoring methods are often reactive rather than predictive.

This project aims to develop an intelligent crime hotspot prediction system capable of identifying high-risk areas and assisting security agencies in proactive patrol planning and resource deployment.

---

## Objectives

### Main Objective

To develop a Machine Learning-based crime hotspot detection and prediction system using Graph Neural Networks.

### Specific Objectives

* Analyze crime patterns in Nairobi
* Identify crime hotspots
* Build predictive crime models using GNNs
* Visualize hotspot regions on maps
* Generate optimized patrol routes
* Improve security resource allocation

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* PyTorch
* PyTorch Geometric (GNN)
* Folium
* NetworkX

---

## Project Structure

```text
CRIME-HOTSPOT-DETECTION/
│
├── .venv/
├── nairobi_crime_hotspot_detection/
│
├── NairobiCrime_datasetFINAL.csv
├── best_gnn_model.pth
│
├── crime_eda.png
├── training_history.png
├── confusion_matrix.png
├── hotspot_map_static.png
├── patrol_route.png
├── resource_allocation.png
├── crime_hotspot_map.html
│
├── README.md
```

---

## Workflow

1. Data Loading
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Graph Construction
6. Graph Neural Network Training
7. Model Evaluation
8. Crime Hotspot Prediction
9. Patrol Route Optimization
10. Resource Allocation Visualization

---

## Dataset

The project uses the following dataset:

```text
NairobiCrime_datasetFINAL.csv
```

The dataset contains crime-related information used for hotspot detection and predictive analysis.

---

## Model Training

The system uses a Graph Neural Network (GNN) model for crime hotspot prediction.

Training includes:

* Graph-based feature learning
* Node classification
* Pattern recognition in crime locations

The trained model is saved as:

```text
best_gnn_model.pth
```

---

## Generated Outputs

### Exploratory Data Analysis

* `crime_eda.png`

### Model Training Visualization

* `training_history.png`

### Model Evaluation

* `confusion_matrix.png`

### Hotspot Visualization

* `hotspot_map_static.png`
* `crime_hotspot_map.html`

### Patrol Optimization

* `patrol_route.png`

### Resource Allocation

* `resource_allocation.png`

---

## How to Run the Project

### Step 1: Clone the Repository

```bash
git clone <repository-link>
cd CRIME-HOTSPOT-DETECTION
```

### Step 2: Create Virtual Environment

```bash
python -m venv .venv
```

### Step 3: Activate Virtual Environment

#### Windows

```bash
.venv\Scripts\activate
```

#### Linux/Mac

```bash
source .venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Run the Project

```bash
python nairobi_crime_hotspot_analysis.py
```

---

## Results

The system successfully:

* Performed crime data analysis
* Detected crime hotspots
* Trained a GNN prediction model
* Generated hotspot maps
* Created patrol route visualizations
* Produced resource allocation recommendations

---

## Future Improvements

* Real-time crime data integration
* Deployment as a web application
* Live hotspot monitoring dashboard
* Integration with GIS systems
* Advanced route optimization algorithms

---

