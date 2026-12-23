# InterviewReady AI

> Interview-preparation platform that analyses your resume and portfolio, runs mock interviews and technical evaluations, and scores your overall readiness using Google Gemini.

**Live demo:** https://resumescore-2-xur5.onrender.com/  |  **Demo video:** [Google Drive](https://drive.google.com/file/d/1N5QhJgFbRGOMOr7FtZqx9nF8nAafILJg/view?usp=drive_link)

![React](https://img.shields.io/badge/React-TypeScript-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Gemini](https://img.shields.io/badge/Google-Gemini-8E75B2?logo=googlegemini&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)

## Features

- **Resume Analyzer**: scores and critiques a resume
- **Portfolio Reviewer**: feedback on projects and portfolio links
- **Mock Interview**: AI-driven interview practice
- **Technical Evaluator**: skill and communication-gap assessment
- **Readiness Assessment**: combined interview-readiness score on a dashboard
- Onboarding, user profile and authentication (Firebase and an optional Express/MongoDB API)

## Architecture

```mermaid
flowchart LR
    UI[React + Vite UI] --> Gemini[(Google Gemini API)]
    UI --> FB[(Firebase Auth + Firestore)]
    UI -.optional.-> API[Express server.js]
    API --> Mongo[(MongoDB)]
```

## Project structure

```
resumescore/
├── src/
│   ├── components/    # Dashboard, ResumeAnalyzer, MockInterview, PortfolioReviewer, ...
│   ├── context/       # AuthContext
│   ├── services/      # gemini.ts (AI calls)
│   ├── lib/           # firebase.ts, utils
│   └── constants/     # dataset.ts
├── data/              # reference datasets
├── server.js          # optional Express + MongoDB auth API
├── firestore.rules
├── vite.config.ts
└── .env.example
```

## Getting started

**Prerequisites:** Node.js 20+

```bash
git clone https://github.com/venu-822006/resumescore.git
cd resumescore
npm install

cp .env.example .env.local        # add your GEMINI_API_KEY
npm run dev                       # http://localhost:3000
```

Optional auth API (needs MongoDB and `MONGODB_URI`, `JWT_SECRET`):

```bash
npm run server
```

## Configuration

| Variable | Purpose |
|---|---|
| `GEMINI_API_KEY` | Google Gemini API key |
| `MONGODB_URI` | MongoDB connection (optional server) |
| `JWT_SECRET` | JWT signing key (optional server) |

> **Heads-up:** `vite.config.ts` injects `GEMINI_API_KEY` into the browser bundle, so anyone who opens the deployed site can extract it. For production, move Gemini calls behind your own backend endpoint or restrict the key by HTTP referrer in Google AI Studio.
