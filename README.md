# CareerConnect AI – Smart Career & Placement Platform

A responsive React + Vite starter project for a student career and placement portal.

## Features included
- Student dashboard with career-readiness metrics and learning activity chart
- Job discovery with keyword search, match indicators, and saved jobs
- Resume text review with sample rule-based feedback
- Aptitude practice question with answer checking
- Coding challenge catalogue
- Mock interview preparation prompts
- Responsive sidebar and mobile layout

## Requirements
- Node.js 18+ (recommended)
- VS Code
- Internet connection for Google Fonts (optional)

## Run in VS Code
1. Extract `CareerConnect-AI.zip`.
2. Open the extracted `CareerConnect-AI` folder in VS Code.
3. Open Terminal → New Terminal.
4. Run:

   ```bash
   npm install
   npm run dev
   ```

5. Open the local URL printed by Vite (usually `http://localhost:5173`).

## Project structure
```
CareerConnect-AI/
├── index.html
├── package.json
├── vite.config.js
├── README.md
└── src/
    ├── main.jsx
    ├── App.jsx
    └── styles.css
```

## Important implementation note
This is a polished frontend project starter. The resume feedback is a local demonstration, not a connected AI model. Job listings and dashboard metrics are sample data. Login, persistent database storage, live AI services, code execution, and real job application submission are not connected yet. Add a secure backend and provider APIs before using it with real student data.

## Suggested next development phase
- Node.js + Express API
- MongoDB collections for users, resumes, jobs, quiz attempts, and saved jobs
- JWT authentication and role-based access
- An AI provider integration through a server-side API (never expose API keys in React)
- Admin panel for placement coordinators
"# careerConnect" 
