# Heart Attack Prediction Project

## Project Overview

This project is a Heart Attack Prediction Web Application developed using:

* Python
* Flask
* Machine Learning
* Scikit-learn
* HTML/CSS

The application predicts whether a person has a higher or lower chance of a heart attack based on medical input values.

---

# Project Structure

```text
HeartAttackProject/
│
├── app.py
├── train_model.py
├── heart_attack.csv
├── df.pkl
│
├── index.html
│
└── style.css
```

---

# Step 1 — Clone the Project

Open terminal or command prompt.

```bash
git clone <repository-url>
```

Move into project folder:

```bash
cd HeartAttackProject
```

---

# Step 2 — Create Virtual Environment

## Windows

```bash
python -m venv venv
```

Activate virtual environment:

```bash
venv\Scripts\activate
```

---

## Mac/Linux

```bash
python3 -m venv venv
```

Activate virtual environment:

```bash
source venv/bin/activate
```

---

# Step 3 — Install Required Libraries

Install all dependencies:

```bash
pip install flask pandas numpy scikit-learn
```

Optional:

Create requirements file:

```bash
pip freeze > requirements.txt
```

Install from requirements:

```bash
pip install -r requirements.txt
```

---

# Step 4 — Train the Model

Run:

```bash
python train_model.py
```

After successful execution:

```text
df.pkl
```

will be generated.

---


# Step 5 — Run Flask Application

Run:

```bash
python app.py
```

You will see:

```text
Running on http://127.0.0.1:5000/
```

Open browser:

```text
http://127.0.0.1:5000/
```

---

# How the Project Works

## Training Phase

```text
CSV Dataset
    ↓
Train Machine Learning Model
    ↓
Generate df.pkl
```

---

## Prediction Phase

```text
User Inputs Data
    ↓
Flask Receives Data
    ↓
ML Model Predicts
    ↓
Display Result
```

---

# Technologies Used

* Python
* Flask
* HTML
* CSS
* Machine Learning
* Scikit-learn
* Pandas
* NumPy

---

# Machine Learning Algorithm Used

```python
RandomForestClassifier()
```

This algorithm is used to classify whether the patient has:

* More chance of heart attack
* Less chance of heart attack

---

# Future Improvements

* Add login system
* Deploy using Heroku or Render
* Add database integration
* Improve UI design
* Add charts and analytics
* Use Deep Learning models

---
