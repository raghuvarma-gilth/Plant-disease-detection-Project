# Plant Disease Detection

A Flask web application for identifying plant leaf diseases and returning basic care guidance. The app loads a TensorFlow/Keras image classification model and accepts a leaf image through a browser interface.

## Features

- Upload a leaf image from the browser
- Predict disease or healthy status
- Return prediction confidence
- Display actionable disease-care steps
- Cover pepper, potato, and tomato disease classes

## Tech Stack

- Python
- Flask
- TensorFlow and Keras
- NumPy
- HTML and CSS

## Getting Started

### Prerequisites

- Python 3.10 or compatible TensorFlow environment
- pip

### Installation

```bash
python -m venv .venv
source .venv/bin/activate
pip install flask tensorflow numpy
python app.py
```

Open `http://localhost:5000`.

## Model File

The application currently expects `plant_disease_model.h5` in the repository root. Ensure the model file is present before starting the server.

## Important Note

Predictions and suggested treatments are educational guidance only. Consult an agricultural specialist or qualified extension service before applying chemicals or making crop-management decisions.
