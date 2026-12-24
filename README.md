 # 🌱 PlantCare AI – Plant Disease Detection

## About the Project
PlantCare AI is an AI-based web application that detects plant leaf diseases using Deep Learning. It uses a Convolutional Neural Network (CNN) model trained with TensorFlow to identify plant diseases from uploaded leaf images.

## Features
- Upload plant leaf images.
- AI-based plant disease detection.
- Predicts the disease name.
- Displays possible causes and cures.
- Simple and user-friendly web interface.

## Technologies Used
- Python
- Flask
- TensorFlow
- CNN (Convolutional Neural Network)
- HTML
- CSS
- Bootstrap
- JavaScript

## Project Structure
```text
PlantCare-AI/
├── static/
├── templates/
├── models/
│   └── plant_disease_recog_model_pwp.keras
├── app.py
└── plant_disease.json
```

## Trained Model Download

The trained model is available on Google Drive.

[Download Plant Disease Recognition Model](https://drive.google.com/file/d/1v2TnNFV5QxwPWd-xtr3PdgJyIwe7uKr2/view?usp=sharing)

After downloading, place the model inside the `models` folder with this exact filename:

`plant_disease_recog_model_pwp.keras`

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python packages:
   ```bash
   pip install flask numpy tensorflow
   ```
3. Download the trained model from the Google Drive link.
4. Place the model inside the `models` folder.
5. Run the application:
   ```bash
   python app.py
   ```
6. Open your browser and visit:
   `http://127.0.0.1:5000/`

## Project Goal
To help identify plant diseases through AI-based image recognition and provide useful information about their causes and possible treatments.

---

**Project Name:** PlantCare AI  
**Domain:** Artificial Intelligence and Machine Learning  
**Model:** CNN using TensorFlow
