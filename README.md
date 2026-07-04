# 🚀 MockStar AI

An AI-Powered Mock Interview Platform that helps users prepare for technical interviews through AI-generated interview questions, voice responses, coding challenges, and intelligent AI evaluation.

---

## 📖 Overview

MockStar AI is a full-stack AI interview platform built using the MERN Stack, FastAPI, Ollama, and Whisper.

The platform simulates real technical interviews by generating role-specific interview questions, accepting voice and coding responses, evaluating answers using a local Large Language Model (LLM), and providing detailed AI-generated feedback.

Unlike cloud-based AI interview platforms, MockStar AI runs locally using Ollama, making it private, cost-effective, and easy to customize.

---

## ✨ Current Features

### 🔐 Authentication

- User Registration
- User Login
- Google Sign-In
- JWT Authentication
- Protected Routes
- User Profile Management

---

### 🎯 AI Interview Generation

- AI-generated interview questions
- Multiple Job Roles
- Experience Levels
  - Junior
  - Mid-Level
  - Senior
- Interview Types
  - Oral Interview
  - Coding + Oral Interview
- Custom Question Count

---

### 🎤 Voice Interview

- Record voice responses
- Speech-to-Text transcription using OpenAI Whisper
- Audio upload support
- Automatic transcription

---

### 💻 Coding Interview

- Coding challenge questions
- Code submission
- AI code evaluation

---

### 🤖 AI Evaluation

- Technical Score
- Confidence Score
- AI Feedback
- Ideal Answer Generation
- Automatic Answer Evaluation

---

### 📊 Dashboard

- Create New Interview Session
- View Interview History
- Delete Interview Sessions
- Resume Existing Sessions

---

### ⚡ Real-Time Features

- Socket.IO Integration
- Live Interview Status Updates
- Real-Time Question Generation Progress
- Live AI Evaluation Updates

---

### 🎨 User Interface

- Responsive Design
- Modern Dashboard
- Tailwind CSS
- Loading Indicators
- Toast Notifications
- Clean User Experience

---

## 🏗 Tech Stack

### Frontend

- React
- Redux Toolkit
- React Router DOM
- Axios
- Tailwind CSS
- Socket.IO Client
- React Toastify
- Google OAuth

---

### Backend

- Node.js
- Express.js
- MongoDB Atlas
- Mongoose
- JWT Authentication
- Multer
- Socket.IO

---

### AI Service

- Python
- FastAPI
- Ollama
- llama3.2:3b
- Whisper
- Pydub

---

## 📂 Project Structure

```
MockStar-AI/
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── config/
│   └── server.js
│
├── ai-service/
│   ├── main.py
│   ├── requirements.txt
│   └── venv/
│
├── README.md
└── .gitignore
```

---

## 🚀 Installation

### Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/MockStar-AI.git

cd MockStar-AI
```

---

## Install Frontend

```bash
cd frontend

npm install

npm run dev
```

---

## Install Backend

```bash
cd backend

npm install

npm run dev
```

---

## Install AI Service

```bash
cd ai-service

python -m venv venv

venv\Scripts\activate

pip install -r requirements.txt

python -m uvicorn main:app --reload
```

---

## Ollama Setup

Install Ollama from:

https://ollama.com

Pull the required model:

```bash
ollama pull llama3.2:3b
```

Run Ollama:

```bash
ollama serve
```

---

## Environment Variables

### Frontend (.env)

```env
VITE_API_URL=http://localhost:5000/api

VITE_GOOGLE_CLIENT_ID=YOUR_GOOGLE_CLIENT_ID
```

---

### Backend (.env)

```env
PORT=5000

NODE_ENV=development

MONGO_URI=YOUR_MONGODB_URI

JWT_SECRET=YOUR_SECRET_KEY

AI_SERVICE_URL=http://localhost:8000
```

---

### AI Service (.env)

```env
AI_SERVICE_PORT=8000

OLLAMA_MODEL_NAME=llama3.2:3b
```

---

## 🔄 Current Workflow

1. User logs in using Email or Google.
2. User selects:
   - Interview
3. Backend requests AI Service.
4. Ollama generates interview questions.
5. User answers using:
   - Voice
   - Code
6. Whisper converts speech to text.
7. Ollama evaluates the response.
8. Scores and AI feedback are stored in MongoDB.
9. User can review completed interview sessions.