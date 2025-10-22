# Career Predictor

A machine learning web application that predicts suitable career paths based on user resumes. The app integrates a Flask backend, MongoDB database, and a JavaScript-based frontend for an interactive and responsive user experience.

---


### Overview

The Career Predictor analyzes user resumes to provide personalized career recommendations. It leverages NLP-based machine learning models to extract skills, experience, and education from uploaded resumes, then matches them against an internal dataset of job titles and skill patterns.


----

### Features

- ML-powered predictions — Recommends suitable career paths using trained machine learning models.

- User-friendly interface — Built with HTML, CSS, and JavaScript for a responsive and accessible UI.

- Backend API — Flask-based REST API for communication between frontend and database.

- Data storage — MongoDB for managing user input and prediction data.

- Secure input handling — Prevents code injection and ensures safe file uploads.

- Documentation support — User stories and requirement traceability matrix maintained for transparency.

----

### Tech Stack


| Layer | 	Technology |
|---------|------------|
| Frontend |	HTML5, CSS3, JavaScript |
| Backend | Python (Flask) |
| Database |	MongoDB |
| ML Model |	Scikit-learn / TensorFlow |
| Deployment	| Localhost |

----

### Installation

- Clone the Repository

  ```
  git clone https://github.com/yourusername/Career-Predictor.git
  cd Career-Predictor
  ```

- Set up the Backend

  ```
  pip install -r requirements.txt
  
  python app.py
  ```

The backend should now be running at `http://127.0.0.1:5000/`


---

### Usage

- Upload or paste your resume text.

- The model analyzes your skills, experience, and education.

- Get your career prediction results instantly.

- Review recommendations and explore potential job paths.

---

### ML Pipeline

- Resume Parsing — Extracts structured text from PDFs or text files.

- Feature Engineering — Tokenizes and vectorizes the text.

- Model Prediction — Classifies career category (e.g., Data Science, Web Dev, UX Design).

- Result Storage — Saves the results to MongoDB for analysis and improvement.
  

---

### Project Structure


```
Career-Predictor/
│
├── backend/
│   ├── app.py
│   ├── model/
│   ├── requirements.txt
│   └── templates/
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── dataset/
│   └── careers.csv
│
└── README.md
```
