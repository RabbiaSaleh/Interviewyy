#  Interviewy — AI-Powered Technical Interview Practice Platform
 
Interviewy is a full-stack web application that simulates technical interviews using AI. It generates field-specific questions based on the candidate's major, degree level, and chosen difficulty, evaluates answers in real time, and delivers a detailed performance report with personalized feedback and resources.
 
---
 
##  Features
 
- **AI-Generated Questions** — 10 tailored technical questions per session powered by Groq (LLaMA 3.3 70B)
- **Real-Time Grading** — Each answer is scored from 0.0–1.0 with AI-generated feedback
- **Chat Interface** — Conversational interview experience with typing, voice input (Web Speech API), and text-to-speech
- **Anti-Cheating Detection** — Tab-switch and focus-loss monitoring with automatic disqualification after repeated violations
- **Session Timer** — Countdown timer per interview session
- **Results Dashboard** — Score breakdown, model answers, and personalized feedback
- **PDF Report** — Auto-generated performance report emailed to the candidate via Gmail SMTP
- **Recommended Resources** — Curated learning links based on performance gaps
---
 
##  Project Structure
 
```
interviewy/
│
├── app.py              # Flask backend — API routes, Groq integration, DB, PDF, email
├── static/
│   ├── index.html      # Landing page
│   ├── home.html       # Interview setup form (name, major, degree, difficulty)
│   ├── int.html        # Live chat-based interview interface
│   └── result.html     # Results page with score, breakdown & report download
```
 
---
 
##  Tech Stack
 
| Layer      | Technology                          |
|------------|-------------------------------------|
| Backend    | Python, Flask, Flask-CORS           |
| AI / LLM   | Groq API (LLaMA 3.3 70B Versatile)  |
| Database   | MySQL (via mysql-connector-python)  |
| PDF        | ReportLab                           |
| Email      | Gmail SMTP (smtplib)                |
| Frontend   | HTML, CSS, Bootstrap 5, Tailwind CSS|
| Fonts/Icons| Google Fonts, Material Icons        |
 
---
 
##  Setup & Installation
 
### 1. Clone the repository
```bash
git clone https://github.com/your-username/interviewy.git
cd interviewy
```
 
### 2. Install dependencies
```bash
pip install flask flask-cors mysql-connector-python groq reportlab
```
 
### 3. Configure credentials
 
Open `app.py` and fill in the following:
 
```python
GROQ_API_KEY = "your_groq_api_key"
 
DB_CONFIG = {
    'host': 'localhost',
    'user': 'your_mysql_user',
    'password': 'your_mysql_password'
}
 
GMAIL_SENDER = "your_gmail@gmail.com"
GMAIL_PASSWORD = "your_gmail_app_password"
```
 
> **Note:** Use a [Gmail App Password](https://support.google.com/accounts/answer/185833), not your regular Gmail password.
 
### 4. Start MySQL and run the app
 
Make sure MySQL is running, then:
 
```bash
python app.py
```
 
The app auto-creates the `interviewy_db` database and all required tables on first run.
 
### 5. Open in browser
 
Place all HTML files inside the `static/` folder (or configure Flask accordingly), then visit:
 
```
http://127.0.0.1:5000/home.html
```
 
---
 
##  API Endpoints
 
| Method | Endpoint                    | Description                             |
|--------|-----------------------------|-----------------------------------------|
| POST   | `/api/start_interview`      | Creates a new interview session         |
| GET    | `/api/get_questions`        | Returns generated questions for session |
| POST   | `/api/answer_question`      | Grades a submitted answer               |
| POST   | `/api/skip_question`        | Records a skipped question              |
| POST   | `/api/save_interview_history` | Saves the full chat log               |
| GET    | `/api/interview_result`     | Returns score, feedback & resources     |
| POST   | `/api/generate_pdf`         | Generates PDF report and emails it      |
 
---
 
##  Database Schema
 
**`interviews`** — Stores candidate info and overall score  
**`questions`** — Stores per-question text, model answer, user answer, and points  
**`chatlog`** — Stores full chat history per session
 
---
 
##  Requirements
 
- Python 3.8+
- MySQL 8.0+
- A valid [Groq API key](https://console.groq.com/)
- Gmail account with App Password enabled
---
 
##  Future Improvements
 
- User authentication and interview history dashboard
- Support for behavioral / HR interview questions
- Real-time speech-to-text via Whisper API
- Dark/light theme toggle
- Docker support for easy deployment
---
 
