# NIEC PTE Practice

The basic PTE practice website for NIEC: sign up, log in and practise five core PTE task types with instant scoring. It uses the NIEC logo and colours, works on phones and installs as an app.

The advanced features (mock tests, AI feedback, study tools, courses, community, teacher mode) are in [PTE Mastery](../pte-mastery/README.md).

## Run it

```powershell
cd C:\Users\Acer\PTE\niec-pte-practice
npm install
npm run dev
```

- Website: http://localhost:5173
- API: http://localhost:4000

The demo login is in `database/seeds/demo-users.json`. It exists only in development.

## What's included

| Area | What learners get |
| --- | --- |
| Account | Sign up and log in with email and password or Google, *Remember me*, show password, password reset by email, Terms and Privacy pages |
| Dashboard | Attempts, questions practised, average score and day streak, plus a card for each task type |
| Practice | Read Aloud and Repeat Sentence (microphone and speech recognition), Multiple Choice, Fill in the Blanks (drop-downs) and Write from Dictation, each scored instantly |
| History | Every past answer with its score |
| Profile | Name, target score, change or add a password, log out |

## Folders

| Folder | What's inside |
| --- | --- |
| `frontend/src/pages/` | Landing, login, sign-up, password reset, dashboard, practice, question, history, profile |
| `frontend/src/features/practice/` | The task screens: speaking, choice, blanks and dictation |
| `frontend/public/` | NIEC logo (`niec-logo.png`), mark (`niec-mark.png`), app icons and the PWA files |
| `frontend/src/index.css` | Brand colours (NIEC blue and orange) and fonts |
| `backend/src/` | API routes, login sessions, scoring and the database connection |
| `database/` | SQL migration and seed questions; see [database/README.md](database/README.md) |

## Commands (run in `niec-pte-practice/`)

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the API and the website with live reload |
| `npm run build` | Build both for production |
| `npm start` | Run the built API, which also serves the website, on port 4000 |
| `npm run typecheck` | Check all TypeScript |
| `npm run db:migrate` · `db:seed` · `db:reset` | Database commands. Stop the app before `db:reset` |

## Settings and keys

All settings live in `backend/.env`; `backend/.env.example` explains each line. Restart the app after a change.

| Setting | What it does |
| --- | --- |
| `GOOGLE_CLIENT_ID` | Shows *Continue with Google* on the login and sign-up pages |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `MAIL_FROM` | Sends password-reset emails. Without them, the reset link is printed in the API window |
| `DATABASE_URL` | Use a real PostgreSQL server. Empty means the embedded database in `database/data/` |
| `JWT_SECRET` | Signs login sessions. Already set to a random value; required in production |
| `CLIENT_URL`, `CORS_ORIGINS`, `PORT` | Site address for reset links, extra allowed origins, API port |

This app does not use an AI key; its scoring is built in.

## Adding questions

Add questions to `database/seeds/questions.json` (each with a new unique `slug`), then run `npm run db:seed`. The format is described in [database/README.md](database/README.md).

## On phones

The site adapts to phone screens and installs to the home screen as an app. Read Aloud and Repeat Sentence need the microphone, which browsers only allow on `https://` sites or `localhost`.
