# StudyMatch

**Making the first step to studying together easier.**

StudyMatch is a web app that helps university students find a study group. You sign in with your university email, add the units you're taking, mark when you're free and say how you like to study. The app suggests a small group of students in the same unit who are free at the same time. Once everyone accepts, the group can chat and book a study session.

It was built over five two-week Scrum sprints (weeks 3 to 12, 2026) by a team of six students for ITC404 IT Project Management at SAE University.

| | |
|---|---|
| **Current version** | 1.0.0, released 4 December 2026 ([change log](CHANGELOG.md)) |
| **Project tracking** | Jira Software, space key `SM` |
| **Licence** | [MIT](LICENSE) |

## Features (v1.0)

- Sign-up with a university email address and a six-digit code
- Profiles with units, a tap-to-select weekly availability grid, study style and goals
- Matching within each unit, weighted mainly on shared free time
- Private until accepted: before a match, others see only your first name, shared units and a study-style tag
- Groups of two to four, with real-time group chat
- Session booking at times when everyone is free, with calendar (.ics) export
- Reminder emails, in-app reminders and post-session check-ins
- A unit board for small units where there aren't enough students to match
- A report button and an admin report queue

## Tech stack

| Layer | Technology |
|---|---|
| Front end | React 18, TypeScript, Vite, React Router, PWA plug-in |
| API | Node.js 20, Express 4, Zod |
| Real-time chat | Socket.IO 4 |
| Database | PostgreSQL 16 with Prisma ORM |
| Scheduled jobs | node-cron |
| Email | Nodemailer through Brevo SMTP |
| Hosting and CI | Vercel, Render, GitHub Actions |

See [docs/architecture.md](docs/architecture.md) for how the parts fit together.

## Repository structure

```
StudyMatch/
├── client/                 React + TypeScript front end (Vite, PWA)
├── server/                 Node.js + Express API, Prisma schema, Socket.IO chat
├── e2e/                    End-to-end tests (Playwright)
├── docs/                   User guide, API reference, architecture, test and security reports
├── project/                Project plan, pitch and final slides, final documentation, Jira files
├── .github/workflows/      CI (lint, test, build on every pull request)
├── docker-compose.yml      Local PostgreSQL database
├── CHANGELOG.md
└── README.md
```

## Getting started (local)

You need Node.js 20 or later, Git, and PostgreSQL 16 (Docker Desktop is the easiest way to run it).

```bash
git clone https://github.com/memadan122/StudyMatch.git
cd StudyMatch
docker compose up -d

cp server/.env.example server/.env
cp client/.env.example client/.env

cd server && npm install && npx prisma migrate deploy && npm run seed
cd ../client && npm install
```

Then start both parts in two terminals:

```bash
cd server && npm run dev   # API on http://localhost:4000
cd client && npm run dev   # app on http://localhost:5173
```

With `EMAIL_MODE=console` in `server/.env`, the sign-in code is printed in the server terminal instead of being emailed, so you can try the app without an email account. The seed script creates 120 test students across four units. Sign in as `marker@student.test` to see a profile that already has matches.

Full installation steps, the environment settings and cloud deployment are in [docs/installation.md](docs/installation.md).

## Documentation

| Document | What it covers |
|---|---|
| [User guide](docs/user-guide.md) | Sign-up to a finished study session, plus FAQs |
| [Installation](docs/installation.md) | Local set-up, environment settings, deploying to Render and Vercel, troubleshooting |
| [Architecture](docs/architecture.md) | System design, data model and how matching works |
| [API reference](docs/api.md) | REST routes and Socket.IO events |
| [Test report](docs/test-report.md) | Testing approach and results for v1.0, including stress testing |
| [Security review](docs/security-review.md) | OWASP Top 10 check, findings and fixes |

## How the work was tracked

The project was managed in Jira Software with Scrum. The backlog holds 6 epics and 42 user stories (`SM-4` to `SM-51`), and the risk register holds 10 risks (`SM-52` to `SM-61`). Each story was built on its own branch named after the Jira key, for example `feature/SM-41-availability-grid`. Pull requests needed passing CI and a review from another team member before merging into `main`.

The Jira import files and the set-up guide are in [project/jira](project/jira).

| Sprint | Dates (2026) | Goal | Points done |
|---|---|---|---|
| Sprint 0 | 28 Sep – 9 Oct | Discovery and set-up | 8 |
| Sprint 1 | 12 Oct – 23 Oct | Accounts and profiles | 18 |
| Sprint 2 | 26 Oct – 6 Nov | Matching and privacy | 21 |
| Sprint 3 | 9 Nov – 20 Nov | Groups, chat and booking | 24 |
| Sprint 4 | 23 Nov – 4 Dec | Trial, quality and release | 22 |

## Team

| Name | Role |
|---|---|
| Priya Sharma | Product owner |
| Madan Bastakoti | Scrum Master and project lead |
| Liam Nguyen | Back-end developer (API and matching) |
| Aisha Rahman | Front-end developer (UI and accessibility) |
| Chloe Martin | UX designer and user research |
| Daniel Okafor | Tester (testing and CI) |

Thanks to our facilitator, Yeesh Hosanne, and to the twelve students who tested StudyMatch in weeks 11 and 12.
