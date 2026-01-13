AI Resume Screening & Job Matching System

(NLP & Transformer-Aware Resume Ranking Web Application)

📌 Overview

The AI Resume Screening & Job Matching System is a Flask-based web application that analyzes resumes and matches them against one or multiple job descriptions using Natural Language Processing (NLP) techniques.

The system is designed to be lightweight by default, while being extendable to Transformer-based models (such as BERT) for semantic similarity and advanced matching.

✨ Features

Upload multiple resumes at once (PDF/DOCX)

Match resumes against multiple job descriptions

Skill extraction from resume text

Experience weighting for better candidate ranking

Resume classification (IT / Non-IT)

Explainable AI – see why a resume matched

Animated UI with progress bars

Transformer-ready architecture (BERT / Sentence Transformers can be plugged in)

Lightweight NLP for low-resource systems

🛠️ Technologies Used

Backend: Python, Flask

Frontend: HTML, CSS, Bootstrap 5, Animate.css

NLP:

TF-IDF (Scikit-learn)

NLTK

Transformers (BERT-ready design)

Resume Parsing: pdfplumber, python-docx

📂 Project Structure
AI_Resume_Screening_System/
│
├── app.py
├── requirements.txt
├── README.md
│
├── templates/
│   └── index.html
│
├── utils/
│   ├── resume_parser.py
│   ├── text_preprocessing.py
│   ├── matcher.py
│   ├── skill_extractor.py
│   ├── experience_weighting.py
│   └── resume_classifier.py
│
├── data/
│   └── resumes/
│
├── sample_job_descriptions/
│   ├── jd_ml.txt
│   ├── jd_backend.txt
│   └── jd_fullstack.txt
│
└── screenshots/
    ├── homepage.png
    └── top_candidates.png

⚙️ Setup Instructions
1️⃣ Clone Repository
git clone https://github.com/your-username/AI_Resume_Screening_System.git
cd AI_Resume_Screening_System

2️⃣ Create Virtual Environment
python -m venv venv
source venv/bin/activate

3️⃣ Install Dependencies
pip install -r requirements.txt

4️⃣ Run Application
python app.py

5️⃣ Open Browser
http://127.0.0.1:5000

🧪 How It Works

Resume text is extracted and cleaned

Skills are identified using keyword-based NLP

Experience is weighted using rule-based heuristics

Resume–job similarity is computed using TF-IDF

(Optional) Transformers such as BERT can be integrated for semantic similarity

Candidates are ranked and displayed with animated progress bars

🎯 Use Cases

Resume shortlisting for HR teams

Applicant Tracking System (ATS) prototype

Internship & campus placement screening

NLP & AI portfolio project

🔮 Future Enhancements

Full Transformer-based semantic matching (BERT)

Resume skill gap analysis

Recruiter dashboard

Cloud deployment

Resume recommendation engine
