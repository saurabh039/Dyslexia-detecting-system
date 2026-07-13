<p align="center">
  <img src="assets/screenshots/home-page.png" width="95%" alt="AI-Powered Dyslexia Screening Platform">
</p>

<h1 align="center">
🧠 AI-Powered Dyslexia Screening & Handwriting Analysis Platform
</h1>

<p align="center">
Early Dyslexia Risk Assessment using Cognitive Testing, Handwriting Analysis, Deep Learning & OCR
</p>

<p align="center">

![Python](https://img.shields.io/badge/Python-3.13-blue?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.1-black?logo=flask)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.20-orange?logo=tensorflow)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer_Vision-green)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange)
![Docker](https://img.shields.io/badge/Docker-Ready-blue?logo=docker)
![License](https://img.shields.io/badge/License-MIT-success)

</p>

---

# 📖 Overview

Dyslexia is one of the most common learning disorders affecting reading, writing, spelling, and language processing. Early identification enables timely intervention, significantly improving learning outcomes and educational support.

This project presents an **AI-powered web application** designed to assist in the **early screening of dyslexia** through a combination of **cognitive assessment**, **deep learning-based handwriting analysis**, and **OCR-powered handwriting text extraction**.

Unlike conventional screening applications, this platform provides an **interactive multi-stage assessment experience**, allowing users to complete cognitive tests, upload handwriting samples, analyze writing patterns, and receive structured AI-generated screening results through an intuitive web interface.

The application follows a modular backend architecture built with **Flask**, **TensorFlow/Keras**, **OpenCV**, and **Scikit-learn**, enabling scalable AI inference, secure REST APIs, and clean separation between business logic, validation, and model services.

> ⚠️ **Disclaimer**
>
> This application is developed **for educational and research purposes only**. It provides AI-assisted dyslexia **screening insights** and **does not constitute a medical diagnosis**. Individuals should consult qualified healthcare professionals for clinical assessment and diagnosis.

---

# 📑 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Project Workflow](#-project-workflow)
- [Project Highlights](#-project-highlights)
- [System Architecture](#-system-architecture)
- [AI Processing Pipeline](#-ai-processing-pipeline)
- [Application Screenshots](#-application-screenshots)
- [Project Structure](#-project-structure)

---

# ✨ Features

## 🧠 Cognitive Assessment Module

The application includes a **seven-stage interactive cognitive assessment** designed to evaluate multiple behavioural indicators associated with dyslexia.

### Assessment Parameters

- 📖 Reading Speed
- 🔤 Rapid Naming (RAN)
- ✍️ Spelling Accuracy
- 🗣️ Phonemic Awareness
- 📝 Writing Errors
- 🧩 Cognitive Score
- ⏱️ Response Time

These cognitive indicators are processed by a machine learning model to estimate dyslexia risk.

---

## ✍️ AI-Based Handwriting Analysis

The handwriting module enables users to upload handwritten samples for AI analysis.

Features include:

- Image Upload
- OpenCV Image Preprocessing
- Deep Learning Inference using TensorFlow/Keras
- Confidence Score Generation
- Dyslexia Risk Prediction

---

## 📄 OCR-Based Text Extraction

The application includes an OCR module for extracting handwritten text.

Current capabilities include:

- Image Enhancement
- OCR Text Recognition
- Text Cleaning
- Handwritten Text Digitization

> **Note:** The OCR module is currently used for handwritten text extraction and preprocessing. It is independent of the dyslexia prediction model and serves as a supporting analysis feature.

---

## 🌐 Interactive Web Application

The platform provides a responsive and intuitive interface featuring:

- Modern Landing Page
- Gamified Assessment Roadmap
- Interactive Dashboard
- Prediction Reports
- Explainable AI Results
- Handwriting Upload Interface

---

## 🔒 Backend Features

- Modular Flask Architecture
- REST API Design
- Input Validation
- Secure File Upload
- CORS Support
- Rate Limiting
- Centralized Configuration
- Docker Deployment Support
- Production-ready WSGI Server

---

# 🚀 Project Workflow

```text
                    User
                      │
                      ▼
             Home Landing Page
                      │
        ┌─────────────┴─────────────┐
        ▼                           ▼
 Cognitive Assessment      Handwriting Upload
        │                           │
        ▼                           ▼
 Machine Learning         TensorFlow CNN Model
 Prediction                     │
        │                        ▼
        └─────────────┬──────────┘
                      ▼
            Dyslexia Risk Dashboard
                      │
                      ▼
       Recommendations & Detailed Analysis
```

---

# 🚀 Project Highlights

- 🧠 Multi-modal dyslexia screening platform
- 📊 Seven-stage cognitive assessment
- 🤖 Machine Learning-based risk prediction
- ✍️ Deep Learning handwriting analysis
- 📄 OCR-powered handwriting text extraction
- 🌐 Flask REST API backend
- 🐳 Docker-ready architecture
- 📈 Explainable prediction dashboard
- 🔒 Secure backend with validation and rate limiting
- 🎯 Modular and scalable application design

---

# 🏗 System Architecture

```mermaid
flowchart TD

A[User]

A --> B[Flask Web Application]

B --> C[Cognitive Assessment]

B --> D[Handwriting Analysis]

B --> E[OCR Text Extraction]

C --> F[Machine Learning Model]

D --> G[TensorFlow CNN]

E --> H[Tesseract OCR]

F --> I[Risk Prediction]

G --> I

H --> J[Extracted Text]

I --> K[Prediction Dashboard]

J --> K
```

---

# 🧠 AI Processing Pipeline

## Cognitive Assessment Pipeline

```text
User Responses
      │
      ▼
Input Validation
      │
      ▼
Feature Extraction
      │
      ▼
Scikit-Learn Prediction Model
      │
      ▼
Risk Probability
      │
      ▼
Prediction Dashboard
```

---

## Handwriting Analysis Pipeline

```text
Handwriting Image
      │
      ▼
Image Upload
      │
      ▼
OpenCV Preprocessing
      │
      ▼
TensorFlow / Keras Model
      │
      ▼
Prediction Score
      │
      ▼
Confidence Analysis
      │
      ▼
Result Dashboard
```

---

## OCR Processing Pipeline

```text
Handwritten Image
      │
      ▼
Image Enhancement
      │
      ▼
Tesseract OCR
      │
      ▼
Text Extraction
      │
      ▼
Text Cleanup
      │
      ▼
Display Extracted Text
```

---

# 📸 Application Screenshots

## 🏠 Home Page

Modern landing page introducing dyslexia awareness and providing access to AI-powered screening modules.

![Home Page](assets/screenshots/home-page.png)

---

## 🧠 Cognitive Assessment Roadmap

Interactive roadmap guiding users through the complete seven-stage cognitive screening process.

![Roadmap](assets/screenshots/roadmap-assessment.png)

---

## 📊 Prediction Dashboard

Displays dyslexia probability, confidence score, personalized observations, and recommendations.

![Prediction Dashboard](assets/screenshots/prediction-dashboard.png)

---

## 📈 Detailed AI Analysis

Provides normalized feature scores, assessment breakdown, and personalized insights.

![Detailed Analysis](assets/screenshots/detailed-analysis.png)

---

## ✍️ Handwriting Analysis

Deep learning-powered handwriting assessment with confidence-based interpretation.

![Handwriting](assets/screenshots/handwriting-result.png)

---

## 📄 Unified Image Analysis

Integrated handwriting upload supporting OCR text extraction and handwriting screening.

![OCR](assets/screenshots/unified-image-analysis.png)

---

# 📂 Project Structure

```text
Dyslexia-Detection-System
│
├── assets/
│   └── screenshots/
│
├── src/
│   └── main/
│       └── webapp/
│           ├── api/
│           ├── services/
│           ├── static/
│           ├── templates/
│           ├── utils/
│           ├── app.py
│           ├── config.py
│           └── wsgi.py
│
├── tests/
├── Dockerfile
├── requirements.txt
├── README.md
└── .env.example
```

---

# 💻 Technology Stack

| Category | Technologies |
|----------|--------------|
| **Programming Language** | Python 3.13 |
| **Backend Framework** | Flask |
| **Machine Learning** | TensorFlow, Scikit-learn |
| **Computer Vision** | OpenCV |
| **OCR Engine** | Tesseract OCR |
| **Frontend** | HTML5, CSS3, JavaScript, Bootstrap |
| **Deep Learning** | TensorFlow / Keras |
| **Database** | SQLite |
| **Deployment** | Docker, Gunicorn |
| **Data Processing** | NumPy, Pandas |
| **Version Control** | Git, GitHub |

---

# 📊 Project Statistics

| Metric | Details |
|---------|---------|
| 🎯 Project Type | AI + Machine Learning Web Application |
| 🧠 Assessment Parameters | 7 Cognitive Indicators |
| 🤖 Machine Learning Models | Cognitive Risk Prediction + Handwriting CNN |
| 📄 OCR Engine | Tesseract OCR |
| 🌐 Backend Framework | Flask REST API |
| 🐳 Deployment | Docker Ready |
| 💻 Programming Language | Python |
| 📈 AI Modules | Cognitive Assessment, Handwriting Analysis, OCR |

---

# ⚙️ Installation

## Prerequisites

Before running the project, ensure the following software is installed:

- Python 3.13+
- Git
- Tesseract OCR
- Docker *(Optional)*

---

## Clone Repository

```bash
git clone https://github.com/saurabh039/Dyslexia-Detection-System.git

cd Dyslexia-Detection-System
```

---

## Create Virtual Environment

```bash
python -m venv venv
```

---

## Activate Virtual Environment

### Windows

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
source venv/bin/activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Configure Environment Variables

Create a `.env` file from `.env.example`.

Example:

```env
FLASK_ENV=development

SECRET_KEY=your_secret_key

API_TOKENS=your_api_token

HANDWRITING_MODEL_PATH=models/final_model.keras

DYSLEXIA_MODEL_PATH=models/dyslexia_reg_model.pkl
```

---

## Run Application

```bash
python -m src.main.webapp.app
```

---

# 🚀 Running the Project

Once the server starts successfully, open your browser:

```
http://127.0.0.1:5000
```

The platform provides:

- 🧠 Cognitive Assessment
- ✍️ Handwriting Analysis
- 📄 OCR Text Extraction
- 📊 Prediction Dashboard
- 📈 Detailed AI Analysis

---

# 🔌 REST API Endpoints

| Method | Endpoint | Purpose |
|---------|----------|----------|
| POST | `/predict` | Predict dyslexia risk using cognitive assessment |
| POST | `/handwriting-analysis` | Analyze uploaded handwriting image |
| POST | `/image-analysis-upload` | OCR-based handwriting text extraction |
| GET | `/ready` | Health check for AI models |

---

# 📈 Future Enhancements

- 🌍 Deploy on AWS / Azure / Google Cloud
- 📱 Develop Android & iOS application
- 🧠 Improve CNN accuracy using larger handwriting datasets
- 📄 Replace heuristic OCR analysis with NLP-powered writing assessment
- 👁️ Integrate Eye Tracking module into the primary workflow
- 📊 Assessment History Dashboard
- 👤 User Authentication & Profile Management
- 📥 Export assessment reports as PDF
- 🌐 Multi-language support
- 🤖 LLM-powered recommendation assistant

---

# 📷 Demo

> *Demo video and deployment link will be added in a future release.*

---

# 🤝 Contributing

Contributions are welcome!

If you'd like to improve this project:

1. Fork the repository
2. Create your feature branch

```bash
git checkout -b feature/NewFeature
```

3. Commit your changes

```bash
git commit -m "Add new feature"
```

4. Push to your branch

```bash
git push origin feature/NewFeature
```

5. Open a Pull Request

---

# 👨‍💻 Author

## Saurabh Nichit

**Final Year Undergraduate**  
Artificial Intelligence & Data Science

### Connect with me

- GitHub: https://github.com/saurabh039
- LinkedIn: https://www.linkedin.com/in/saurabh-nichit-514911307

---

# 📄 License

This project is licensed under the **MIT License**.

Feel free to use, modify, and distribute this project for educational and research purposes.

---

# 🙏 Acknowledgements

This project was developed as part of an academic initiative to explore the application of Artificial Intelligence in educational healthcare.

Special thanks to:

- TensorFlow
- Flask
- OpenCV
- Scikit-learn
- Tesseract OCR
- Bootstrap

for providing the open-source technologies that made this project possible.

---

<div align="center">

### ⭐ If you found this project useful, consider giving it a star!

Made with ❤️ by **Saurabh Nichit**

</div>