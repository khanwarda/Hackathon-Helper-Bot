🤖 Hackathon Helper Web Bot
An AI-Powered Q&A Assistant for the Hacktoberfest Karachi Guide

This project was created for Hacktoberfest Hackathon 2025 under the Open Source & AI theme.
It uses a Retrieval-Augmented Generation (RAG) architecture powered by the Gemini API and Gradio UI to answer questions directly and accurately from the official event guide only.

The main purpose of this bot is to provide participants with instant and reliable information about the event’s rules, agenda, and location.

🚀 Live Demo & Deployment

This application is deployed serverlessly on Google Cloud Run, ensuring it remains online and accessible at all times.

🔗 LIVE DEMO LINK: [Paste your permanent Cloud Run URL here]

✨ Key Features

RAG Implementation:
The bot uses the gemini-2.5-flash model to generate answers strictly from a combined knowledge base containing the Hackathon General Rules and Karachi Event Agenda.

Intuitive UI/UX:
A clean, simple, and user-friendly web interface built using Gradio.

Event-Specific Responses:
The answers include details such as the event location, timetable (lunch, workshops), and facilitator (Najmus) information.

🛠️ Setup and Run Instructions

To run the project locally, follow the steps below:

Dependencies
google-genai  
gradio

API Key

You’ll need a Google AI Studio / Gemini API Key.
Set it as an environment variable before running the app:

export GEMINI_API_KEY="YOUR_API_KEY"

Local Run Steps

Clone the repository:

git clone https://github.com/your-username/hackathon-helper-bot.git
cd hackathon-helper-bot


Install dependencies:

pip install -r requirements.txt


Run the application:

python app.py


Open in browser:

http://127.0.0.1:7860/

🎯 Performance Against Judging Criteria
Criteria	How It Was Achieved
Use of AI Platform	Implemented a functional RAG system using the gemini-2.5-flash model.
Completeness	Includes full-stack functionality — AI logic, web UI, and complete documentation.
UI and UX	Clean and responsive design powered by Gradio.
Impact	Solves a real problem by providing instant access to event information for participants.
💡 Future Enhancements

Multi-event support for other city hackathons.

Add conversation memory and chat history.

Enable voice-based Q&A interaction.

👩‍💻 Developer

Warda Khan
AI & Data Science Enthusiast | Hackathon 2025 Participant