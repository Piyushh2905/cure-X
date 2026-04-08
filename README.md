🏥 CureX — AI-Powered Medical Web Application

CureX is an AI-driven medical assistant web application built with Django. It combines Large Language Model (LLM) capabilities with practical clinical tools to help users understand symptoms, check drug interactions, receive AI-generated medical guidance, and stay informed with the latest medical news — all within a single, unified platform.

📑 Table of Contents
Overview
Features
Tech Stack
Project Structure
Getting Started
Usage
Disclaimer
Contributing
License
🔍 Overview

CureX is designed to make preliminary medical information more accessible to users through an intelligent and interactive web platform. It integrates multiple modules such as a conversational AI chatbot, disease prediction system, drug interaction checker, community forum, and medical news aggregator into a single Django-based application.

The goal of CureX is to provide users with quick, understandable, and helpful health-related insights while promoting awareness and early understanding of symptoms.

⚠️ Note: This application is intended for educational and informational purposes only and does not replace professional medical advice.

✨ Features
🤖 AI Medical Chat
Conversational chatbot powered by LLM
Answers medical queries in natural language
Explains symptoms and provides guidance
🧪 Disease Predictor
Machine learning-based symptom checker
Predicts possible diseases based on user input
Uses trained models stored in ml_models
💊 Drug Interaction Checker
Checks interactions between multiple medicines
Alerts users about harmful combinations
📰 Medical News Feed
Displays latest healthcare and medical updates
Uses external APIs for real-time news
👥 Community Forum
Users can ask questions and share experiences
Peer-to-peer discussions on health topics
👤 User Accounts
Registration and login system
Profile management
Chat history tracking
🖼️ Media Support
Upload and process medical images
Enhances AI interaction capability
⚙️ Tech Stack
Layer	Technology
Backend	Django (Python)
Frontend	HTML, CSS, JavaScript
AI / LLM	LLM API Integration
Machine Learning	Scikit-learn / Custom Models
Database	SQLite (default), PostgreSQL (optional)
Static Handling	Django staticfiles
🏗️ Project Structure
curex-ai-medical-app/
|
|-- accounts/           
|-- community/          
|-- conversation/       
|-- core/               
|-- drug_interaction/   
|-- llm/                
|-- media/              
|-- mediai/             
|-- medical_news/       
|-- ml_models/          
|-- predictor/          
|-- static/             
|-- templates/          
|-- utils/              
|-- manage.py           
|-- requirements.txt    
🚀 Getting Started
📌 Prerequisites
Python 3.9+
pip
Git
Virtual environment (venv/conda)
⚙️ Installation
git clone https://github.com/mynkchn/curex-ai-medical-app.git
cd curex-ai-medical-app
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py collectstatic
🔐 Environment Variables

Create a .env file:

SECRET_KEY=your_secret_key
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1

LLM_API_KEY=your_llm_api_key
NEWS_API_KEY=your_news_api_key
▶️ Run the App
python manage.py runserver

👉 Open: http://127.0.0.1:8000/

🧑‍💻 Usage
Register or login
Ask medical questions via chatbot
Enter symptoms for disease prediction
Check medicine interactions
Read medical news
Participate in community discussions
⚠️ Disclaimer

CureX is not a substitute for professional medical advice, diagnosis, or treatment. Always consult a qualified healthcare provider. AI-generated responses may not always be accurate.

🤝 Contributing
Fork the repository
Create a branch
Commit changes
Push to GitHub
Open a pull request
📄 License

This project is open source. Refer to the repository for license details.
