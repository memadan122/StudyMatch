# API reference (v1.0)

The API follows REST conventions and returns JSON. The base address is `http://localhost:4000` locally and the Render service address in production.

Every route except the two sign-in routes needs a login token in the header:

```
Authorization: Bearer <token>
```

Tokens expire after seven days. Inputs are checked with Zod. A request that fails the checks gets `400` with a list of the problems, a missing or expired token gets `401`, and a route the student isn't allowed to use (for example another group's messages) gets `403`.

## Routes

| Method and route | What it does |
|---|---|
| `POST /api/auth/request-code` | Sends a six-digit code to an allowed university email |
| `POST /api/auth/verify` | Checks the code and creates the account or signs in |
| `GET /api/profile` | Reads the current student's profile, units and availability |
| `PUT /api/profile` | Updates the profile, units and availability (this also triggers matching) |
| `GET /api/matches` | Lists current match suggestions |
| `POST /api/matches/:id/respond` | Accepts or declines a suggestion |
| `GET /api/groups/:id` | Group details and members (members only) |
| `GET /api/groups/:id/messages` | Message history, 50 at a time |
| `POST /api/groups/:id/sessions` | Books a session for the group |
| `GET /api/sessions/:id/ics` | Downloads the session as a calendar file |
| `POST /api/sessions/:id/checkin` | Records a check-in after the session |
| `GET /api/units/:code/board` | Reads the unit board |
| `POST /api/units/:code/board` | Adds a post to the unit board |
| `POST /api/reports` | Reports a message, post or profile |

## Examples

### Request a sign-in code

```http
POST /api/auth/request-code
Content-Type: application/json

{ "email": "student@student.example.edu.au" }
```

Response `202`: `{ "sent": true }`. An email outside the allowed domains gets `400`. This route is rate limited to five requests per address every 15 minutes.

### Verify the code

```http
POST /api/auth/verify
Content-Type: application/json

{ "email": "student@student.example.edu.au", "code": "482913" }
```

Response `200`: `{ "token": "<jwt>", "isNewUser": true }`. A wrong or expired code gets `401`.

### Respond to a match

```http
POST /api/matches/9c1e.../respond
Authorization: Bearer <token>
Content-Type: application/json

{ "accept": true }
```

Response `200`: `{ "status": "waiting" }` while others still need to answer, or `{ "status": "group_created", "groupId": "..." }` once everyone has accepted.

### Book a session

```http
POST /api/groups/41ad.../sessions
Authorization: Bearer <token>
Content-Type: application/json

{ "startsAt": "2026-11-26T05:00:00Z", "durationMinutes": 90, "place": "Library room 2.14" }
```

Response `201` with the new session. If another member booked an overlapping session at the same moment, the second booking gets `409` (this fixed the double-booking bug found in the trial).

## Real-time events (Socket.IO)

The client connects with the same token, sent in the connection's `auth` field.

| Event | Direction | Payload |
|---|---|---|
| `join-group` | client → server | `{ groupId }`. Joins the group's room (members only). |
| `message:new` | both ways | `{ groupId, text }` from the client; the saved message, with its id and time, to everyone in the room |
| `typing` | both ways | `{ groupId }`, shown as "… is typing" for three seconds |
| `session:booked` | server → client | The new session, sent to the whole group |

When a connection drops, Socket.IO reconnects automatically and the client fetches any messages it missed.
