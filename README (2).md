# Prompt Quizzer — Mukul Tiwari

## Lab title
**Web Dev I — Lab Assignment 4: Prompt Quizzer – A Quiz Game**

## Project description
This is a browser-based quiz website inspired by the Lab 4 assignment. A participant first enters their full name, email address, roll number, and course/class. The quiz then displays 10 multiple-choice questions, checks each answer, updates the score, and displays a final result.

The assignment handout describes a console-based quiz using `prompt()` and `alert()` without HTML/DOM. This submission is a website adaptation because the requested deliverables include HTML and CSS. The core learning concepts from the handout are retained: an array of question objects, a `run`-style question flow, loops/iteration, conditionals, functions, `toLowerCase()`, `trim()`, score tracking, feedback, and a final score. The website version uses visible form controls instead of browser prompt dialogs.

## Files
- `index.html` — page structure and embedded JavaScript quiz logic.
- `style.css` — separate styling, responsive layout, and visual effects.
- `README.md` — project overview and instructions.

JavaScript is embedded in `index.html` so the project stays in the three requested files. No separate `quiz.js` is needed for this version.

## Features
- Participant registration: name, email, roll number, and course/class.
- 10 multiple-choice questions (the handout requires at least 5).
- Answer normalization using `toLowerCase()` and `trim()`.
- Immediate correct/incorrect feedback and correct answer display.
- Live score, progress bar, and final score.
- Restart quiz and print-result controls.
- Best score saved in browser `localStorage` by roll number.
- Responsive layout for desktop and mobile.

## How to run
1. Download `index.html` and `style.css` into the same folder.
2. Open `index.html` in Chrome, Edge, Firefox, or another modern browser.
3. Enter participant details and select **Start Quiz**.
4. Select an answer for each question, then click **Next Question**.
5. View the final score. Use **Try Again** to restart.

## Responsive behavior / breakpoints
- At **600px and below**, form fields and answer options become a single column and the header/footer stack vertically.
- Test at desktop width and with browser responsive tools at 768px, 600px, 480px, and 360px.

## Data and privacy note
This is a front-end demonstration only. Participant details are kept in page memory during the quiz; no server or database is connected, and the email address is not transmitted. Only the best score is saved in local browser storage, keyed by roll number. Do not enter sensitive personal information into a public demo.

## GitHub submission
1. Create a GitHub repository.
2. Upload `index.html`, `style.css`, and `README.md`.
3. Commit and push the files.
4. Share the repository link with your faculty.

---
Created by Mukul Tiwari for Web Dev I Lab Assignment 4.
