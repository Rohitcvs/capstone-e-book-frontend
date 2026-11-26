# Personalized E-Book: Frontend Prototype

Frontend prototype for an Arizona State University capstone project: an e-book that adapts math lessons to each student. During onboarding a student marks which topics feel easy or hard and answers a short learning-style questionnaire; the app uses those answers to generate lesson pages pitched at that student.

This repository holds the clickable UI prototype, built with plain HTML and CSS.

## User flow

```
Landing ──► Sign up ──► Strong points ──► Weak points ──► Questionnaire ──► All set ──► Folders
   └──────► Log in ─────────────────────────────────────────────────────────────────────┘
```

| Screen | File | Purpose |
|---|---|---|
| Landing | `index.html` | Entry point with Get Started and Log In |
| Sign up / Log in | `signup.html`, `login.html` | Account details (name, email, school, grade) |
| Strong points | `strong-points.html` | Student picks topics they find easy (e.g. Algebra, Linear Equations) |
| Weak points | `weak-points.html` | Student picks topics they find hard (e.g. Differentiation, Integrals) |
| Questionnaire | `questionnaire.html` | 0–9 ratings on learning style, such as proofs vs. practical analogies |
| All set | `final.html` | Confirms setup and starts learning |
| Folders | `folder.html` | Organize generated pages into folders and create new pages |

## Lesson page format

Each generated topic page is designed to follow the same six-part structure:

1. **Fact:** the prerequisites (for an equation: what a variable is, what a number is)
2. **Strategy:** how those facts connect to what the student is learning
3. **Procedure:** a step-by-step method for solving problems with that strategy
4. **Rationale:** a summary of why the method works
5. **Sample questions:** five worked examples with answers
6. **Short exam:** a 15-minute, five-question multiple-choice quiz with results

## Run it

No build step. Open `frontend/src/index.html` in a browser, or serve the folder:

```bash
cd frontend/src
python -m http.server 8000   # then visit http://localhost:8000
```

## Status

UI prototype only: forms and buttons navigate between screens but don't save data yet.

## Tech stack

HTML5, CSS3
