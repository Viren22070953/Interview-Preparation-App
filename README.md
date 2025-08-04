# 🧠 Interview Preparation App (MERN + Gemini AI)

A full-stack AI-powered web application to help job seekers prepare for interviews by generating personalized questions and model answers based on role and experience.

---

## 🚀 Features

- 🎯 Role-based interview questions (e.g., Developer, Analyst, Designer)
- 🤖 AI-generated answers powered by **Gemini (Google Generative AI)**
- 🧩 Organized by categories: Technical, HR, Behavioral
- 🔍 Smart search and filter functionality
- 📌 Bookmark questions and take personal notes
- 📈 Track preparation progress and revisit attempts

---

## 🧰 Tech Stack

| Layer      | Technology              |
|------------|--------------------------|
| Frontend   | React.js, TailwindCSS    |
| Backend    | Node.js, Express.js      |
| Database   | MongoDB                  |
| AI Engine  | Gemini AI (Google AI Studio) |
| Deployment | Vercel (Frontend), Render/Other (Backend) |

---

## 📸 Screenshots

> *Add your UI screenshots here using Markdown syntax or image links*

---

## 🛠️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/interview-prep-app.git

2. Setup Backend
cd backend
npm install
touch .env

3. Setup Frontend
bash
Copy
Edit
cd ../client
npm install
npm run dev

📦 Folder Structure
bash
Copy
Edit
interview-prep-app/
│
├── client/              # React Frontend
│   ├── components/
│   └── pages/
│
├── backend/             # Express Backend
│   ├── routes/
│   └── controllers/
│
├── .gitignore
├── README.md
└── package.json

🔐 Gemini AI Integration
Uses Gemini API to dynamically generate relevant questions and sample answers.

Make sure to keep your API key secure using environment variables (.env file).


