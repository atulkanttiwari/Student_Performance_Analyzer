# Student Performance Analyzer - ML

## Overview
This is an end-to-end machine learning project that predicts student math scores based on various factors such as gender, race/ethnicity, parental level of education, lunch type, test preparation course, reading score, and writing score. The project includes data exploration, model training, and a Flask web application for real-time predictions.

## Features
- **Exploratory Data Analysis (EDA)**: Comprehensive analysis of student performance data with visualizations.
- **Model Training**: Trains multiple ML models (Random Forest, Decision Tree, Gradient Boosting, CatBoost, AdaBoost) and selects the best performing model.
- **Web Application**: Flask-based web app with a user-friendly interface for predicting math scores.
- **Prediction Pipeline**: Handles data preprocessing and prediction in production.
- **Modular Code Structure**: Organized into components for data ingestion, transformation, training, and prediction.

## Tech Stack
- **Programming Language**: Python
- **Web Framework**: Flask
- **Machine Learning Libraries**: scikit-learn, CatBoost, XGBoost
- **Data Processing**: Pandas, NumPy
- **Visualization**: Matplotlib, Seaborn
- **Other**: Dill (for object serialization)

## Installation
1. Clone the repository:
   ```
   git clone <repository-url>
   cd student-performance-analyzer-ml
   ```

2. Create a virtual environment:
   ```
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

4. Run the application:
   ```
   python application.py
   ```

5. Open your browser and go to `http://127.0.0.1:5000/` to access the web app.

## Usage
1. Navigate to the home page.
2. Fill in the student details: gender, race/ethnicity, parental education, lunch type, test preparation course, reading score, and writing score.
3. Click "Predict your Maths Score" to get the predicted math score.

## Project Structure
```
├── artifacts/                 # Trained model and preprocessor
├── catboost_info/             # CatBoost training logs
├── logs/                      # Application logs
├── mlproject.egg-info/        # Package info
├── notebook/                  # Jupyter notebooks for EDA and training
│   ├── 1. EDA STUDENT PERFORMANCE.ipynb
│   └── 2. MODEL TRAINING.ipynb
├── src/                       # Source code
│   ├── components/            # ML pipeline components
│   │   ├── data_ingestion.py
│   │   ├── data_transformation.py
│   │   └── model_trainer.py
│   ├── pipeline/              # Prediction and training pipelines
│   │   ├── predict_pipeline.py
│   │   └── train_pipeline.py
│   ├── exception.py           # Custom exceptions
│   ├── logger.py              # Logging utilities
│   └── utils.py               # Helper functions
├── templates/                 # HTML templates for Flask app
│   ├── home.html
│   └── index.html
├── application.py             # Flask app entry point
├── requirements.txt           # Python dependencies
├── setup.py                   # Package setup
└── README.md                  # Project documentation
```

## Model Details
- **Target Variable**: Math Score
- **Features**: Gender, Race/Ethnicity, Parental Level of Education, Lunch, Test Preparation Course, Reading Score, Writing Score
- **Preprocessing**: One-hot encoding for categorical features, standard scaling for numerical features
- **Models Evaluated**: Random Forest, Decision Tree, Gradient Boosting, CatBoost, AdaBoost
- **Best Model Selection**: Based on R² score (threshold > 0.6)

## Contributing
Contributions are welcome! Please fork the repository and submit a pull request.

## License
This project is licensed under the MIT License.
