# 🔥 FocusForge

> A focus tracker with rule-based burnout detection and weekly insights.

FocusForge is a full-stack MERN application that helps users track focus sessions, analyze their work patterns, and detect burnout risk through a set of clear rules. I built it in the third year of my B.Tech in CSE at Invertis University, Bareilly.

---

## ✨ What It Does

Beyond saving and listing sessions, FocusForge looks at how you work over time:

- **Streak tracking** counts consecutive days of focus.
- **Burnout risk engine** uses a 6-rule scoring system to detect overworking patterns and surface *transparent reasoning*.
- **Weekly insights** are computed via MongoDB aggregation pipelines — peak focus hour, peak day-of-week, abandonment rate, daily breakdown.

Every burnout score comes with the reasons behind it.

---

## 🛠️ Tech Stack

| Layer            | Technology                           |
|------------------|--------------------------------------|
| Frontend         | React 19, Vite, React Router, Axios  |
| Backend          | Node.js, Express                     |
| Database         | MongoDB Atlas (cloud) + Mongoose ODM |
| Authentication   | JWT + bcrypt password hashing        |
| State management | React Context + Hooks                |
| Styling          | Vanilla CSS (custom design system)   |

---

## 🏗️ Architecture

```
React frontend (Vite, port 5173)
  pages -> components -> service layer (Axios)
        |
        |  HTTP + JWT
        v
Express backend (port 5000)
  routes -> middleware -> controllers -> services -> models (Mongoose)
        |
        v
MongoDB Atlas
```

The backend follows a **layered architecture**:

- **Routes** handle HTTP wiring.
- **Middleware** handles cross-cutting concerns (auth, error handling).
- **Controllers** parse requests and orchestrate responses.
- **Services** hold pure business logic (insights engine).
- **Models** define schemas and validation rules.

Keeping the scoring rules in a service means they can change without touching the routes. There are no automated tests yet.

---

## 📂 Project Structure

```
focusforge/
├── backend/
│   ├── config/         database connection
│   ├── controllers/    auth, sessions, insights
│   ├── middleware/     auth check, error handler
│   ├── models/         User, Session
│   ├── routes/         URL to controller mapping
│   ├── services/       insightsEngine.js, the scoring and report logic
│   ├── utils/          JWT helper
│   └── server.js       entry point
└── frontend/
    └── src/
        ├── components/ reusable UI
        ├── context/    AuthContext
        ├── pages/      Login, Register, Dashboard
        ├── services/   API clients (Axios)
        ├── utils/      browser notifications
        └── App.jsx     routes
```

---

## 🚀 Setup Instructions

### Prerequisites

- Node.js v18+ and npm
- MongoDB Atlas account (free tier works)

### 1. Clone the repository

```bash
git clone https://github.com/MohammadSaqlain124/focusforge.git
cd focusforge
```

### 2. Backend setup

```bash
cd backend
npm install
```

Create a `.env` file in `backend/` with:

```
PORT=5000
MONGO_URI=mongodb+srv://<user>:<password>@<cluster>.mongodb.net/focusforge?retryWrites=true&w=majority
JWT_SECRET=your_secret_key_here
JWT_EXPIRES_IN=7d
NODE_ENV=development
```

Start the backend:

```bash
npm run dev
```

You should see `Server running on port 5000 in development mode`, followed by the MongoDB connection message.

### 3. Frontend setup

In a **second terminal**:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

---

## 📡 API Reference

All endpoints are prefixed with `/api`. Authenticated routes require a `Bearer <token>` Authorization header.

### Authentication

| Method |     Endpoint     |       Description         | Auth |
|--------|------------------|---------------------------|------|
| POST   | `/auth/register` | Create a new user account | No   |
| POST   | `/auth/login`    | Log in and receive JWT    | No   |
| GET    | `/auth/me`       | Get current user info     | Yes  |

### Sessions

| Method | Endpoint              | Description                                 | Auth |
|--------|-----------------------|---------------------------------------------|------|
| POST   | `/sessions/start`     | Start a new focus session                   | Yes  |
| GET    | `/sessions`           | List user's sessions (filters + pagination) | Yes  |
| GET    | `/sessions/:id`       | Get a single session by ID                  | Yes  |
| PATCH  | `/sessions/:id/end`   | End an active session                       | Yes  |
| PATCH  | `/sessions/:id/break` | Log a break (count only)                    | Yes  |
| POST   | `/sessions/:id/break/start` | Start a timed break                   | Yes  |
| PATCH  | `/sessions/:id/break/end`   | End the current break                 | Yes  |

### Insights

| Method | Endpoint                  | Description                           | Auth |
|--------|---------------------------|---------------------------------------|------|
|  GET   | `/insights/streak`        | Current consecutive-day streak        | Yes  |
|  GET   | `/insights/burnout-check` | 24-hour burnout risk analysis         | Yes  |
|  GET   | `/insights/weekly`        | 7-day stats via aggregation pipelines | Yes  |

### Sample Request: start a session

```http
POST /api/sessions/start
Authorization: Bearer <token>
Content-Type: application/json

{
  "goal": "Study sorting algorithms",
  "plannedDuration": 45,
  "tags": ["DSA", "deep-work"]
}
```

### Sample Response: burnout check

```json
{
  "success": true,
  "data": {
    "riskLevel": "medium",
    "score": 5,
    "reasons": [
      "You've focused for 280 minutes today (over 4 hours)",
      "Only 1 break in 4.7 hours of focus"
    ],
    "recommendation": "Consider a 15-minute break before your next session.",
    "sessionsAnalyzed": 6,
    "windowHours": 24
  }
}
```

---

## 🧠 How the Burnout Score Works

The burnout check looks at the last 24 hours and applies six rules. Each rule that matches adds to the score, and the score maps to a risk level.

| Rule                | Trigger                        | Score |
|---------------------|--------------------------------|-------|
| Heavy focus day     | > 4 hours focused today        |   +3  |
| Extreme focus day   | > 6 hours focused today        |   +2  |
| Insufficient breaks | < 0.5 breaks per hour (1h+)    |   +2  |
| Recent abandonment  | Last session was abandoned     |   +2  |
| Late-night session  | Session started 11 PM – 5 AM   |   +2  |
| Fragmented work     | 3+ sessions averaging < 15 min |   +2  |

| Total Score | Risk Level |
|-------------|------------|
|     0–2     |     Low    |
|     3–5     |   Medium   |
|      6+     |    High    |

The rules and weights are starting points, not based on medical research, and the score is not a health diagnosis.

---

## 📊 MongoDB Aggregation Pipelines

The weekly insights endpoint uses four aggregation pipelines:

1. **Totals pipeline** — `$match` recent sessions, `$group` with `$sum` and conditional accumulators.
2. **Daily breakdown** — `$dateToString` formats dates, `$group` by date string.
3. **Hourly breakdown** — `$hour` operator extracts hour-of-day, used to find peak focus hour.
4. **Day-of-week breakdown** — `$dayOfWeek` operator finds peak productive day.

The grouping happens inside MongoDB, so the API receives only the summary and does not load every session.

Hours and dates are grouped in UTC. For a user in India, the peak hour is therefore shown 5 hours 30 minutes earlier than local time.

---

## 🖼️ Screenshots

### Login & Registration
![Login](https://github.com/user-attachments/assets/8be89397-0ef5-44f5-8907-628e9f388d43)

![Register](https://github.com/user-attachments/assets/c41647a1-15a4-4336-84ed-fcb285214148)

### Dashboard
![Empty dashboard](https://github.com/user-attachments/assets/17291b5b-495d-4796-a5ea-fe20d2048359)
![Active session](https://github.com/user-attachments/assets/d43c26dc-2933-46aa-a5a5-30d532cd6bef)

### Insights & History
![Weekly stats](https://github.com/user-attachments/assets/0ca7fc56-c403-4d53-8232-036cf790965c)

### API Test (Postman)
![Weekly insights endpoint](https://github.com/user-attachments/assets/4eba61fb-90f8-40a5-9e66-b1faa19bd7ec)

---

## 🔐 Security Considerations

- **Password hashing** with bcrypt (salt rounds: 10).
- **JWT-based stateless authentication** — no server-side session storage.
- **Per-user data scoping** — every protected endpoint verifies ownership before returning data.
- **Schema-level validation** via Mongoose enums and required fields.
- **Centralized 401 handling** — expired tokens trigger automatic logout on the frontend.
- **Environment variables** for secrets (`.env` is git-ignored).

---

## 🚧 Future Improvements

- Email verification on registration
- Password reset flow
- User-configurable timezone (currently UTC)
- Real-time session sync across devices via WebSocket
- Pomodoro timer mode
- Export weekly reports as PDF
- Mobile-first redesign
- Automated tests
- Break-end notifications that work when the tab is in the background, which needs a Service Worker

---

## 👨‍💻 Author

**Mohd Saqlain Hussain**
B.Tech Computer Science Engineering, Invertis University, Bareilly

---

## 📜 License

Built as an academic project. The code is here for learning and reference.
