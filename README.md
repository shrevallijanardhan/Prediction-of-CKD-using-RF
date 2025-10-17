# Chronic Kidney Disease Prediction System

A Flask-based web application that uses machine learning to predict chronic kidney disease based on various medical parameters.

## Features

- **AI-Powered Prediction**: Uses a trained Random Forest classifier to predict chronic kidney disease
- **Beautiful Web Interface**: Modern, responsive UI with gradient backgrounds and smooth animations
- **Comprehensive Medical Parameters**: Collects 24 different medical parameters for accurate prediction
- **Confidence Scoring**: Provides confidence percentage for each prediction
- **Medical Recommendations**: Offers appropriate medical advice based on prediction results

## Project Structure

```
├── app.py                 # Main Flask application
├── templates/
│   └── index.html        # Web interface template
├── kidney.pkl            # Trained machine learning model
├── kidney_disease.csv    # Training dataset
├── requirements.txt      # Python dependencies
└── README.md            # This file
```

## Installation

1. **Clone or download the project files**

2. **Install Python dependencies:**
   ```bash
   pip3 install -r requirements.txt
   ```

3. **Ensure the model file exists:**
   - The `kidney.pkl` file should be present in the project root
   - This file contains the trained Random Forest classifier

## Usage

1. **Start the application:**
   ```bash
   python3 app.py
   ```

2. **Access the web interface:**
   - Open your browser and go to `http://localhost:5000`
   - Fill in the medical parameters form
   - Click "Get Prediction" to see the result

3. **For production deployment:**
   ```bash
   gunicorn -w 4 -b 0.0.0.0:5000 app:app
   ```

## Medical Parameters

The application collects the following parameters:

### Basic Information
- **Age**: Patient's age in years
- **Blood Pressure**: Systolic blood pressure (mm/Hg)

### Laboratory Values
- **Specific Gravity**: Urine specific gravity (1.005-1.025)
- **Albumin Level**: Albumin in urine (0-5 scale)
- **Sugar Level**: Sugar in urine (0-5 scale)
- **Blood Glucose Random**: Random blood glucose (mg/dl)
- **Blood Urea**: Blood urea nitrogen (mg/dl)
- **Serum Creatinine**: Serum creatinine level (mg/dl)
- **Sodium**: Serum sodium (mEq/L)
- **Potassium**: Serum potassium (mEq/L)
- **Hemoglobin**: Hemoglobin level (gms)
- **Packed Cell Volume**: Hematocrit percentage
- **Red Blood Cell Count**: RBC count (millions/cmm)
- **White Blood Cell Count**: WBC count (cells/cumm)

### Medical Conditions
- **Red Blood Cells**: Normal/Abnormal
- **Pus Cell**: Normal/Abnormal
- **Pus Cell Clumps**: Present/Not Present
- **Bacteria**: Present/Not Present
- **Hypertension**: Yes/No
- **Diabetes Mellitus**: Yes/No
- **Coronary Artery Disease**: Yes/No
- **Pedal Edema**: Yes/No
- **Appetite**: Good/Poor
- **Anemia**: Yes/No

## Model Information

- **Algorithm**: Random Forest Classifier
- **Features Used**: 18 selected features from the original 24 parameters
- **Output**: Binary classification (0 = No CKD, 1 = CKD)
- **Confidence**: Probability score for the prediction

## API Endpoints

### GET /
- **Description**: Serves the main web interface
- **Response**: HTML page with the prediction form

### POST /predict
- **Description**: Processes prediction request
- **Content-Type**: application/json
- **Request Body**: JSON object with all 24 medical parameters
- **Response**: JSON object with prediction results

#### Example Response:
```json
{
  "success": true,
  "result": "NO CHRONIC KIDNEY DISEASE",
  "confidence": 85.67,
  "prediction": 0,
  "recommendation": "Continue with regular health checkups and maintain a healthy lifestyle."
}
```

## Dependencies

- **Flask**: Web framework
- **NumPy**: Numerical computing
- **Pandas**: Data manipulation
- **Scikit-learn**: Machine learning library
- **Gunicorn**: WSGI server for production

## Important Notes

⚠️ **Medical Disclaimer**: This application is for educational and research purposes only. It should not be used as a substitute for professional medical advice, diagnosis, or treatment. Always consult with qualified healthcare professionals for medical decisions.

## Troubleshooting

1. **Model loading error**: Ensure `kidney.pkl` exists and is compatible with your scikit-learn version
2. **Port already in use**: Change the port by setting the `PORT` environment variable
3. **Dependencies issues**: Make sure all packages are installed correctly using `pip3 install -r requirements.txt`

## License

This project is for educational purposes. Please ensure you have appropriate permissions for any medical data used.