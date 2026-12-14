# Installation and deployment

## Requirements

### Students using the app

| Requirement | Minimum |
|---|---|
| Device | Any phone, tablet, laptop or desktop with a modern browser |
| Browser | Current Chrome, Edge, Firefox or Safari (Safari 16.4 or later to install on iPhone) |
| Internet | Any stable connection. Chat works on mobile data. |
| Account | A university email address that can receive a six-digit code |

### Developers running it locally

| Requirement | Version |
|---|---|
| Operating system | Windows 10 or 11, macOS 13 or later, or Ubuntu 22.04 or later |
| Node.js | 20 LTS or later (npm 10 or later) |
| PostgreSQL | 16, installed locally or through Docker Desktop |
| Git | 2.40 or later |
| Memory and disk | 8 GB RAM and about 1 GB of free disk space |

## Option A: run locally

1. Clone the repository and move into it.

   ```bash
   git clone https://github.com/memadan122/StudyMatch.git
   cd StudyMatch
   ```

2. Start a local PostgreSQL database. The easiest way is Docker:

   ```bash
   docker compose up -d
   ```

3. Copy the example settings files and fill in the values from the table below.

   ```bash
   cp server/.env.example server/.env
   cp client/.env.example client/.env
   ```

4. Install packages, create the database tables and load the test data.

   ```bash
   cd server
   npm install
   npx prisma migrate deploy
   npm run seed
   cd ../client
   npm install
   ```

5. Start both parts in two terminals, then open http://localhost:5173 in a browser.

   ```bash
   # terminal 1
   cd server && npm run dev      # API on http://localhost:4000

   # terminal 2
   cd client && npm run dev      # app on http://localhost:5173
   ```

> **Tip:** with `EMAIL_MODE=console`, the one-time sign-in code is printed in the server terminal instead of being emailed, so you can test without an email account.

## Environment settings

| Setting | File | What it is |
|---|---|---|
| `DATABASE_URL` | `server/.env` | PostgreSQL connection string, for example `postgresql://studymatch:studymatch@localhost:5432/studymatch` |
| `JWT_SECRET` | `server/.env` | A long random string used to sign login tokens |
| `ALLOWED_EMAIL_DOMAINS` | `server/.env` | Comma-separated list of university email domains allowed to sign up |
| `EMAIL_MODE` | `server/.env` | `console` for local testing, `smtp` for real email |
| `SMTP_HOST`, `SMTP_USER`, `SMTP_PASS` | `server/.env` | Email server details (only when `EMAIL_MODE=smtp`) |
| `CLIENT_URL` | `server/.env` | Address of the front end, used for CORS and email links |
| `VITE_API_URL` | `client/.env` | Address of the API, for example `http://localhost:4000` |

## Option B: deploy to the cloud

- **Database and API:** create a PostgreSQL database and a Web Service on Render. Point the service at the `server` folder, set the environment settings above, and use `npm run build` and `npm start` as the build and start commands. Render runs `prisma migrate deploy` on each release.
- **Front end:** import the repository into Vercel, set the root directory to `client`, and add `VITE_API_URL` pointing to the Render API.
- **Updates:** every merge into `main` deploys both parts automatically.

## Troubleshooting for developers

| Problem | Likely cause | Fix |
|---|---|---|
| Error `P1001` when running migrations | The database isn't running | Run `docker compose up -d` and check `DATABASE_URL`. |
| Port 4000 or 5173 already in use | Another program is using the port | Close it, or change `PORT` in `server/.env` and the Vite port in `client/vite.config.ts`. |
| Calendar file won't open | Old calendar app | Import the `.ics` file from your calendar's import menu. |
| First request after a while is slow on Render | Free-tier services sleep when idle | Expected on the free tier. A health-check ping keeps it awake during the day. |
