# Architecture (v1.0)

StudyMatch is a standard three-part web app: a front end that runs in the browser, an API server and a database.

![StudyMatch system architecture](images/fig_architecture.png)

## Parts of the system

| Layer | Technology | Why we chose it |
|---|---|---|
| Front end | React 18, TypeScript, Vite, React Router, PWA plug-in | One codebase for phone and desktop. TypeScript caught a lot of mistakes early. |
| API | Node.js 20, Express 4, Zod for input checks | Simple, well documented, and the same language as the front end. |
| Real-time chat | Socket.IO 4 | Handles reconnects and fallbacks on weak mobile connections. |
| Database | PostgreSQL 16 with Prisma ORM | Users, units, groups and sessions fit relational tables well. Prisma gives safe queries and migrations. |
| Scheduled jobs | node-cron | Sends reminders and re-runs matching every night. |
| Email | Nodemailer through Brevo SMTP | The free tier is enough for a trial. |
| Hosting and CI | Vercel, Render, GitHub Actions | Free tiers and automatic deploys from `main`. |

The front end is hosted on Vercel. The API, the Socket.IO server and the scheduled jobs run as one service on Render, with a managed PostgreSQL database alongside it. The only outside services are Brevo for email and the iCalendar (.ics) file format for calendar export. We chose a downloadable .ics file over a calendar API such as Google Calendar because a calendar API would need extra permissions from each student, while the file works with every calendar app.

## Why a web app and not a native app

We compared three options with a weighted scoring matrix, scoring each from 1 (poor) to 5 (strong). Ten weeks was our hardest limit, so delivery time carried the most weight.

| Criterion (weight) | Native iOS and Android | React Native app | Installable web app (PWA) |
|---|---|---|---|
| Deliverable in 10 weeks (30%) | 1 | 3 | 5 |
| Reaches any student device (25%) | 3 | 4 | 4 |
| Fits the team's skills (20%) | 2 | 3 | 5 |
| Cost, no app store fees (15%) | 2 | 3 | 5 |
| Easy to maintain (10%) | 1 | 3 | 4 |
| **Weighted score out of 5** | **1.85** | **3.25** | **4.65 (chosen)** |

The trade-off is that iPhone support for installed web apps is weaker, for example for push notifications. That's why v1.0 uses email reminders and in-app reminders rather than native notifications.

## Data model

The database has twelve tables. The main ones and how they link:

![Simplified data model](images/fig_datamodel.png)

| Table | Purpose |
|---|---|
| User | Login details: email, first name, hashed password, verified flag and role (student or admin) |
| Profile | Study style, goals, a short bio and the private-until-accepted visibility setting |
| UserUnit | Links each student to the units they're taking |
| Availability | Free time as day and half-hour slots |
| Match and MatchMember | A suggested group, its score, and each member's accept or decline response |
| Group and GroupMember | An accepted group for one unit, and who's in it |
| Message | Chat messages in a group |
| Session and CheckIn | Booked study sessions, and whether each member checked in afterwards |
| BoardPost | Posts on the unit board |
| Report | Reports of messages, posts or profiles, with a status for the admin queue |

The full schema is in `server/prisma/schema.prisma`.

## How matching works

Matching runs when a student saves their profile and again every night. For each unit it looks at the students who aren't already in a group for that unit, and scores every pair:

- **Same unit** is a filter, not a score. Students are only matched within a unit.
- **Availability overlap** compares the hours both students marked free. A match needs at least two hours of shared free time a week.
- **Study style** scores higher when the styles are the same or close.
- **Study goals** score higher when they share at least one goal.

Pairs above the threshold are grouped into suggestions of two to four students, keeping the group whose members share the most free time.

The weights changed during the project. In version 1 (Sprint 2), study style counted the most. In the Sprint 2 review, testers told us that a perfect style match was useless if they could never meet, so in version 2 (Sprint 4) availability became the biggest factor.

![Match score weights in version 1 and version 2](images/fig_weights.png)

During stress testing, a full matching run for 1,000 test profiles took 6.8 seconds once the availability index was added (see the [test report](test-report.md)).
