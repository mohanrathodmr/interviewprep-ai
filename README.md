# InterviewPrep AI

Live voice interview practice for students. An AI HR asks questions by voice for 10–12 minutes, and you answer by speaking — no typing, like a real interview.

**Live demo:** https://mohanrathodmr.github.io/interviewprep-ai/

## Features

- Choose your interviewer: Priya Sharma (female HR) or Arjun Mehta (male hiring manager)
- 6 categories: Software Engineer, Frontend Developer, AI Video Creator, Data Science / AI-ML, HR Round, English Speaking
- Paste your resume — questions are personalized from your skills and projects
- Voice-only answers with live captions (English + Hindi), HR reactions and follow-up questions
- Additional HR questions: strengths, failure, teamwork, why hire you, 5-year plan, relocation, salary
- Anti-cheating: camera preview, tab-switch warnings (3 ends the interview), copy-paste/right-click blocked, integrity score
- Score report out of 100: communication, technical, confidence, English — with per-question feedback, mistakes and better answers in English + Hindi
- Practice history saved on your device

## How to use

1. Open the live link in **Chrome** (voice works best there).
2. Choose your HR, enter your name, pick a category, paste your resume.
3. Allow camera & mic when asked.
4. Speak your answers. Tap **Done speaking** or pause and the answer is sent.

Camera and mic run only inside your browser. Nothing is recorded or uploaded.

## Tech

Single-file HTML/CSS/JavaScript. Web Speech API (`speechSynthesis` + `SpeechRecognition`), `getUserMedia`, localStorage. No backend, no build step.

## Run locally

Open `index.html` in Chrome, or serve the folder:

```bash
npx serve .
```

Note: camera/mic need a secure context (https or localhost).

## Author

Built by **Mohan Rathod** — final-year B.E. CSE (AI & ML), SSPMCOE Kankavli.
GitHub: https://github.com/mohanrathodmr
