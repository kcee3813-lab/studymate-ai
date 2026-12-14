# StudyMate AI

A mobile-first learning platform prototype for Nigerian WAEC and JAMB candidates.

## Current status

This is the frontend foundation (v0.1.0). It includes a responsive dashboard, navigation, subject selection, a sample practice question, and a study planner preview. It does **not** yet include real authentication, a database, an AI API, or verified past-question content.

## Run locally

Requires Node.js 20.19+ or 22.12+.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. To create a production build:

```bash
npm run build
```

## Project structure

```text
studymate-ai/
├── index.html
├── package.json
├── .env.example
├── .gitignore
└── src/
    ├── main.jsx
    ├── App.jsx
    └── styles.css
```

## Product principles

- Build for low-bandwidth mobile use.
- Align learning materials with current official examination syllabuses.
- Label generated practice questions clearly; never present AI-generated content as official past questions.
- Keep private API keys on a secure backend, never in browser code.
- Protect student accounts and personal data.

## Planned milestones

1. Frontend foundation and onboarding.
2. Supabase authentication and student profiles.
3. Verified syllabus and question content.
4. Secure AI tutor backend.
5. Practice tests and progress tracking.
6. PWA and Android packaging.
