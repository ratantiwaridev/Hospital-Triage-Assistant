🏥 Symptom-Based Patient Triage System using LangGraph & Gemini

This project demonstrates a symptom-based patient triage system built with LangGraph, LangChain, and Google Gemini 1.5 Flash.
It classifies patient symptoms into categories (General, Emergency, Mental Health) and routes them to the correct department.

📌 Features

Uses Gemini 1.5 Flash (ChatGoogleGenerativeAI) for classification.

Routes patients based on symptom category:

✅ General → General Ward

🚨 Emergency → Emergency Ward

🧠 Mental Health → Counseling

Implements a state machine graph using LangGraph.

Secure API key handling with getpass.

⚙️ Installation

Clone the repository and install dependencies:

pip install -qU google-generativeai==0.8.5 google-ai-generativelanguage==0.6.15 \
langgraph langchain langchain-google-genai

🔑 API Key Setup

The system requires a Google Gemini API key.
You can get one from Google AI Studio
.

During runtime, you’ll be prompted to enter it securely:

import os, getpass
os.environ['GOOGLE_API_KEY'] = getpass.getpass("Enter the gemini api key:")

🚀 How It Works
1. User enters symptoms
Welcome to Hospital. Enter Your Symptom: I have fever

2. Gemini classifies the symptom
LLM classifies the symptom as: General

3. Patient is routed accordingly
Final Output:
'I have fever' : seems general : directing you to general ward for consulting a doctor

📂 Project Workflow

Input Node (get_symptom) → Takes symptom input from user.

Classification Node (classify_symptom) → Uses Gemini to classify into General, Emergency, Mental Health.

Router (route_patient) → Routes to the correct node.

Category Nodes:

general_node() → Direct to General Ward

emergency_node() → Immediate Emergency Help

mental_health_node() → Refer to Counselor

Graph Execution → LangGraph compiles and executes the workflow.

🛠 Example Run
$ python main.py
Welcome to Hospital. Enter Your Symptom: chest pain
LLM classifies the symptom as: Emergency
Final Output:
'chest pain' : It is a medical emergency : seeking immediate help

📌 Future Improvements

Add doctor recommendations based on hospital database.

Support multiple symptoms at once.

Integrate with a Streamlit UI for better patient interaction.

📜 License

This project is for educational/demo purposes only and should not be used as a substitute for professional medical advice.
