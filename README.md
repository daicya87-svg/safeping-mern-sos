# SafePing – Emergency Contacts & SOS Alert Tracker

SafePing lets a user save trusted emergency contacts, send an SOS alert with an optional message and GPS location, and review or close past alerts. Built with the MERN stack for the Frigga Cloud Software Developer Intern challenge.

## Problem it solves
In an emergency there is no time to call people one by one. SafePing keeps a list of trusted contacts and records every SOS (time, message, location, who was notified), so the user can see which alerts are still open and mark them safe afterwards.

## Features
- Register and log in with JWT authentication (passwords hashed with bcrypt)
- Emergency contacts: add, edit, delete (max 10 per user, phone and email validation)
- Send an SOS with an optional message; browser location is attached if the user allows it
- Two-step confirmation before sending, to prevent accidental alerts
- SOS is blocked until at least one contact exists
- Alert history with Active / Resolved filter, "Mark safe", delete, and a map link
- Each user can only see and change their own data

## Technologies used
- MongoDB with Mongoose
- Express.js
- React 18 (Vite, React Router, Axios)
- Node.js
- JWT, bcryptjs, express-validator, Helmet
- Jest and Supertest for testing

## Application architecture
```
safeping/
├── server/
│   ├── src/
│   │   ├── config/db.js            # MongoDB connection
│   │   ├── models/                 # User, Contact, Alert schemas
│   │   ├── controllers/            # business logic
│   │   ├── routes/                 # URLs + validation rules
│   │   ├── middleware/             # auth (JWT), validate, error handler
│   │   ├── app.js                  # Express app (importable for tests)
│   │   └── server.js               # connects DB and starts server
│   └── tests/api.test.js           # Jest + Supertest tests
└── client/
    └── src/
        ├── api.js                  # Axios instance + error helper
        ├── context/AuthContext.jsx # login state
        ├── pages/                  # Login, Register, Dashboard
        └── components/             # SosPanel, ContactsPanel, AlertHistory
```

Request flow: React → Axios (`/api`, JWT header) → Express route → validator → `protect` middleware → controller → Mongoose → MongoDB. Errors go to one central handler that returns JSON `{ message }`.

### API endpoints
| Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/auth/register | Create account |
| POST | /api/auth/login | Sign in |
| GET | /api/auth/me | Current user |
| GET / POST | /api/contacts | List / add contact |
| PUT / DELETE | /api/contacts/:id | Edit / delete contact |
| GET / POST | /api/alerts | List (`?status=active`) / send SOS |
| PATCH | /api/alerts/:id/resolve | Mark alert safe |
| DELETE | /api/alerts/:id | Delete alert |

## Setup and installation
Requirements: Node.js 18+ and MongoDB (local install or a MongoDB Atlas connection string).

```bash
git clone https://github.com/daicya87-svg/safeping-mern-sos.git
cd safeping-mern-sos
```

**Backend**
```bash
cd server
npm install
cp .env.example .env
```
Open `.env` and set:
```
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/safeping
JWT_SECRET=any_long_random_string
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:5173
```

**Frontend**
```bash
cd ../client
npm install
```

## Running the application
Open two terminals.

```bash
# Terminal 1 – API on http://localhost:5000
cd server
npm run dev

# Terminal 2 – React app on http://localhost:5173
cd client
npm run dev
```
Open http://localhost:5173, register an account, add a contact, then send an SOS.

## Testing
```bash
cd server
npm test
```
Tests use `mongodb-memory-server`, so no real database is needed (the first run downloads a MongoDB binary).

Covered: registration and login, validation errors, duplicate email, protected routes, contact CRUD, blocking access to another user's data, SOS blocked with no contacts, alert create / filter / resolve / delete, and coordinate validation.

## Screenshots
![Login](docs/login.png)
![Dashboard](docs/dashboard.png)
![Alert history](docs/history.png)

Demo video: ADD_YOUR_LINK_HERE

## Known limitations
- SOS delivery is simulated: the alert is saved with the list of contacts that would be notified, but no real SMS or email is sent. A production version would add a service such as Twilio.
- Location uses the browser Geolocation API and needs the user's permission.
- The JWT is stored in localStorage; httpOnly cookies would be safer against XSS.
- No password reset or email verification.
- No rate limiting on login attempts.

## AI development experience – Code0
I used the Code0 VS Code extension during development. For each task below I checked the output myself before keeping it.

| # | Task | What I asked Code0 | What I verified myself | Outcome |
|---|------|--------------------|------------------------|---------|
| 1 | WRITE_TASK | WRITE_PROMPT | WRITE_WHAT_YOU_CHECKED | WRITE_RESULT |
| 2 | WRITE_TASK | WRITE_PROMPT | WRITE_WHAT_YOU_CHECKED | WRITE_RESULT |
| 3 | WRITE_TASK | WRITE_PROMPT | WRITE_WHAT_YOU_CHECKED | WRITE_RESULT |
| 4 | WRITE_TASK | WRITE_PROMPT | WRITE_WHAT_YOU_CHECKED | WRITE_RESULT |

## Author
Daicy Mariya A – B.Tech Artificial Intelligence and Data Science
