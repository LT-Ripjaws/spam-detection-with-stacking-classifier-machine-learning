<h1 align="center"> Spam Detection with Stacking Classifier </h1>

<p align="center">
   <img src="https://img.shields.io/badge/Contributors-1-brightgreen" alt="Contributors">
   <img src="https://img.shields.io/badge/Technologies-HTML%20%7C%20CSS%20%7C%20Python | ML | JavaScript-blue" alt="Technologies">
   <img src="https://img.shields.io/badge/Status-Done-green" alt="Status">
</p>

<p align="center">
  <img src="https://i.giphy.com/S0hxMGYFhEMzm.webp" alt="Intro" width="900" height="500" />
</p>


A sophisticated machine learning web application that detects spam messages using an ensemble stacking classifier. Built with FastAPI backend and a modern, responsive frontend.

## Features

- **Advanced ML Model**: Stacking classifier combining MultinomialNB, LinearSVC, SGDClassifier, and RandomForestClassifier
- **Optimized Performance**: RandomizedSearchCV hyperparameter tuning for best results
- **RESTful API**: FastAPI backend for fast, reliable predictions
- **Modern UI**: Professional, responsive web interface.
- **Real-time Analysis**: Instant spam detection with visual feedback
- **High Accuracy**: Optimized for recall to minimize false negatives

## Model Performance

- **Accuracy**: ~98%
- **Precision**: ~88%
- **Recall**: ~93%
- **F1 Score**: ~90%

*Note: Metrics based on test set evaluation*

## Screenshots
| Predicting SPAM |
|--------------|
![Spam](screenshots/spam.jpg) |

| Predicting HAM |
|-------------|
| ![Ham](screenshots/ham.jpg) |


## Project Structure

```
spam-detection-with-stacking-classifier-machine-learning/
│
├── data/
│   ├── spam_dataset.csv          # Original dataset
│
│── spam_classifier.pkl           # Trained model
├── notebooks/
│   ├── spam_detection.ipynb
│
│── main.py                       # FastAPI application
│── index.html                    # Frontend HTML/CSS/JS
│
│
├── .gitignore                    # Git ignore rules
├── README.md                     # This file
└── LICENSE                       # MIT License 
```

### Installation

1. **Clone the repository**
   ```bash
   git clone this repo
   cd spam-detection-with-stacking-classifier-machine-learning
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Run the application**
   ```bash
   uvicorn main:app --reload
   ```

4. **Access the web interface**
   Open your browser and navigate to `http://localhost:8000`

## Requirements

```
fastapi==0.104.1
uvicorn==0.24.0
scikit-learn==1.3.2
pandas==2.1.3
numpy==1.26.2
pydantic==2.5.2
nltk
```
##  Model Architecture

### Base Models
- **MultinomialNB**: Naive Bayes with Laplace smoothing
- **LinearSVC**: Support Vector Classification with balanced class weights
- **SGDClassifier**: Stochastic Gradient Descent with modified Huber loss
- **RandomForestClassifier**: Ensemble of decision trees with 200 estimators

### Meta-Learner
- **LogisticRegression**: Combines predictions from base models

### Feature Engineering
- **TfidfVectorizer**: N-gram based text vectorization
  - Max features: 8000
  - N-gram range: (1,1) to (1,3)
  - Sublinear TF scaling

##  Hyperparameter Tuning

RandomizedSearchCV was used with:
- **n_iter**: 100 iterations
- **cv**: 5-fold cross-validation
- **scoring**: Recall (to minimize false negatives)
- **n_jobs**: Parallel processing enabled

### Tuned Parameters

| Component | Parameter | Range |
|-----------|-----------|-------|
| TF-IDF | max_features | 3000-11000 |
| TF-IDF | ngram_range | (1,1) to (1,3) |
| MultinomialNB | alpha | 0.01-1.0 |
| LinearSVC | C | 0.1-2 |
| RandomForest | n_estimators | 50-300 |
| LogisticRegression | C | 0.01-5 |

## 🌐 API Endpoints

### POST `/predict`
Predicts whether a message is spam or not.

**Request:**
```json
{
  "text": "Your message here"
}
```

**Response:**
```json
{
  "prediction": "spam" | "not spam"
}
```

### GET `/`
Returns the web interface (HTML page).

### 📝 License
This project is licensed under the MIT License

## 👤 Author
*Chinmoy Guha*  

- GitHub: [@LT-Ripjaws](https://github.com/LT-Ripjaws)  
- Email: chinmoyguha676z@gmail.com
<p align="center">
  <img src="https://user-images.githubusercontent.com/74038190/242390524-0c7eb6ed-663b-4ce4-bfbd-18239a38ba1b.gif" alt="Profile Banner" width="70%" height = "50%" />
</p>
<p align="center"> <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=22&duration=3000&pause=1000&color=FF6B6B&center=true&vCenter=true&width=700&lines=Thanks+for+visiting!+👾;Drop+a+star+⭐+if+you+like+it;Let's+build+something+awesome+together!+🚀"> </p>
<p align="center">
<img src="https://octodex.github.com/images/daftpunktocat-thomas.gif" width="30%">
</p>
