# Bullet Journal — Full-Stack Digital Journal

A full-stack digital bullet journal web application built with **React**, **Express**, and **MongoDB**, designed with a clean notebook aesthetic for organizing tasks, habits, events, finances, goals, wishlists, and notes in one authenticated workspace.

- **Live Demo:** https://bullet-journal-app-2026.onrender.com/
- **Repository:** https://github.com/samarthgh345-jpg/bullet-journal

---

## Features & Modules

### Core Journal Views
1. **Dashboard** — Quick overview cards showing task completion progress, tracked habit count, net financial balance, and wishlist progress, plus quick toggles for today's tasks and habits (top 5 items).
2. **Monthly Planner** — Interactive monthly calendar grid with month navigation and a jump-to-today control. Supports date-specific items typed as `event`, `deadline`, or `reminder`, alongside monthly goals.
3. **Weekly Planner** — Day-by-day task planner organized across `monday` through `sunday` with completion toggles, deletion, and a dedicated weekly goals list.
4. **Habit Tracker** — Weekly habit grid for `daily` and `weekly` habits with per-day completion toggles stored by date key and habit removal.
5. **Task Manager** — Separate pending and completed task views with priority selection (`low`, `medium`, `high`), optional due dates, inline editing, completion toggles, and deletion.
6. **Finance Tracker** — Income and expense ledger with live summary totals and net balance across categories (`food`, `travel`, `shopping`, `college`, `subscription`, `salary`, `other`). Formats currency using the selected preference (`INR`, `USD`, `EUR`, `GBP`).
7. **Wishlist** — Categorized list organized into `buy`, `learn`, `experience`, `build`, and `general` items with completion toggles and deletion.
8. **Notes** — Split-pane note editor with creation, live search across titles and contents, optimistic UI updates with 500 ms debounced saving, and deletion.

### Settings, Data Management & Auth
- **Appearance & Preferences** — Configurable theme (`paper`, `warm`, `dark`), display currency (`INR`, `USD`, `EUR`, `GBP`), and first day of week (`monday`, `sunday`) persisted in `localStorage`.
- **JSON Export & Import** — Export all user journal collections and preferences to a timestamped `.json` backup, and import previously exported backups back into the authenticated account.
- **Clear Journal Data** — Confirmation-gated (`CLEAR`) wipe that deletes all journal collections for the current user via `DELETE /api/journal/clear` and removes legacy browser storage keys.
- **Authentication & Route Protection** — Account registration and login backed by `bcryptjs` password hashing and JWT Bearer tokens, with protected frontend routes (`ProtectedRoute`) and protected API endpoints (`protect` middleware).

---

## Tech Stack

| Layer | Technology | Responsibility |
| :--- | :--- | :--- |
| **Frontend** | React `^19.2.8` & React DOM `^19.2.8` | Component-based UI rendering and state management |
| | React Router DOM `^7.18.2` | Client-side routing and protected route navigation |
| | Vite `^8.2.0` & `@vitejs/plugin-react` `^6.0.4` | Fast development server with HMR and production static bundling |
| | Oxlint `^1.75.0` | JavaScript/React linting |
| **Backend** | Node.js & Express `^5.2.1` | REST API server, routing, middleware, and production static file serving |
| | CORS `^2.8.6` | Cross-origin access control between frontend and API |
| | `dotenv` `^17.4.2` | Environment variable loading from `server/.env` |
| | Nodemon `^3.1.14` (`server` devDependency) | Automatic server restart during local backend development |
| **Database** | MongoDB & Mongoose `^9.9.2` | Document persistence, schema validation, and user-scoped data modeling |
| **Authentication** | `bcryptjs` `^3.0.3` | Password hashing (10 salt rounds) and verification |
| | `jsonwebtoken` `^9.0.3` | Signing and verifying 7-day JWT Bearer tokens |

---

## Architecture Overview

```mermaid
flowchart LR
    UI["React SPA (src/pages)"] --> API["API Client (src/services/api.js)"]
    API -->|"HTTP JSON + Bearer JWT"| EXP["Express 5 Server (server/server.js)"]
    EXP --> AUTH["Auth Middleware (protect)"]
    AUTH --> CTRL["Controllers (server/controllers)"]
    CTRL --> MOD["Mongoose Models (server/models)"]
    MOD --> DB[("MongoDB")]
    EXP -->|"NODE_ENV=production & !VERCEL"| DIST["Static Bundle (dist/)"]
```

- **Frontend API Client** (`src/services/api.js`): Uses `http://localhost:5000/api` in development and `/api` in production, automatically attaching `Authorization: Bearer <token>` from `localStorage` (`bulletJournalToken`).
- **Auth State** (`src/context/AuthContext.jsx`): Manages `user`, `token`, `login`, `register`, `logout`, and `isAuthenticated`.
- **Single-Origin Production Serving**: When `NODE_ENV === "production"` and `VERCEL` is not set, `server/server.js` serves the built React app from `../dist` and falls back unmatched routes to `dist/index.html`.
- **Serverless Export**: `server/server.js` skips `app.listen()` when `process.env.VERCEL` is set and exports `app` for Vercel serverless deployment.

---

## API Route Groups

All routes are mounted under `/api` in `server/server.js`. Protected routes require a valid `Authorization: Bearer <token>` header and operate strictly on the authenticated user's records (`req.userId`).

| Prefix | Endpoints | Auth | Purpose |
| :--- | :--- | :--- | :--- |
| `/api/auth` | `POST /register`, `POST /login` | Public | Create user account or sign in and receive a JWT |
| `/api/tasks` | `GET /`, `POST /`, `PUT /:id`, `DELETE /:id` | Protected | Manage main tasks |
| `/api/weekly-tasks` | `GET /`, `POST /`, `PUT /:id`, `DELETE /:id` | Protected | Manage day-specific weekly tasks |
| `/api/habits` | `GET /`, `POST /`, `PUT /:id`, `POST /:id/toggle`, `DELETE /:id` | Protected | Manage habits and toggle completion dates |
| `/api/events` | `GET /`, `POST /`, `PUT /:id`, `DELETE /:id` | Protected | Manage calendar events, deadlines, and reminders |
| `/api/finance` | `GET /`, `POST /`, `DELETE /:id` | Protected | Manage income and expense transactions |
| `/api/goals` | `GET /`, `POST /`, `PUT /:id`, `DELETE /:id` | Protected | Manage `monthly` and `weekly` goals |
| `/api/notes` | `GET /`, `POST /`, `PUT /:id`, `DELETE /:id` | Protected | Create, update, and delete notes |
| `/api/wishlist` | `GET /`, `POST /`, `PUT /:id`, `DELETE /:id` | Protected | Manage categorized wishlist items |
| `/api/journal` | `DELETE /clear` | Protected | Delete all journal collections for the current user |
| `/api/test` | `GET /protected` | Protected | Verify JWT authentication middleware |

---

## Database Models

All 9 Mongoose schemas live in `server/models/` and include `timestamps: true`. Every journal collection references `User` via the `user` `ObjectId` field.

| Model | Key Fields |
| :--- | :--- |
| `User` | `name`, `email` (unique, lowercase), `password` (hashed, minlength `6`) |
| `Task` | `user`, `title`, `completed`, `priority` (`low`, `medium`, `high`, `normal`, `important`, `urgent`), `dueDate` |
| `WeeklyTask` | `user`, `text`, `completed`, `day` (`monday`–`sunday`) |
| `Habit` | `user`, `name`, `frequency` (`daily`, `weekly`), `color`, `completedDates` (`[String]`) |
| `Event` | `user`, `title`, `date`, `description`, `type` (`event`, `deadline`, `reminder`) |
| `Finance` | `user`, `description`, `amount` (`min: 0`), `type` (`expense`, `income`), `category`, `date` |
| `Goal` | `user`, `text`, `completed`, `scope` (`monthly`, `weekly`) |
| `Note` | `user`, `title`, `content` |
| `Wishlist` | `user`, `text`, `category` (`buy`, `learn`, `experience`, `build`, `general`), `completed` |

---

## Project Structure

```text
bullet-journal/
├── index.html                  # App entry HTML
├── package.json                # Root (frontend + production start) scripts and deps
├── vercel.json                 # Vercel builds and API/SPA rewrite config
├── vite.config.js              # Vite configuration
├── server/
│   ├── package.json            # Backend CommonJS package & scripts
│   ├── server.js               # Express entry point, middleware, routes, static serving
│   ├── config/
│   │   └── db.js               # MongoDB connection via Mongoose
│   ├── middleware/
│   │   └── authMiddleware.js   # JWT Bearer verification middleware (protect)
│   ├── models/                 # Mongoose schemas (User, Task, Habit, Event, etc.)
│   ├── controllers/            # Request handlers for each resource
│   └── routes/                 # Express routers mounted under /api/*
└── src/
    ├── main.jsx                # React root bootstrap
    ├── App.jsx                 # App shell, sidebar navigation, and routes
    ├── App.css                 # Layout and component styling
    ├── index.css               # Global theme tokens and base styles
    ├── components/
    │   ├── Header.jsx
    │   ├── ProtectedRoute.jsx  # Auth guard for private routes
    │   └── Sidebar.jsx
    ├── context/
    │   ├── AuthContext.jsx     # Auth state and token persistence
    │   └── JournalContext.jsx
    ├── hooks/
    │   └── useLocalStorage.js
    ├── pages/                  # Dashboard, Monthly, Weekly, Habits, Tasks,
    │                           # Finance, Wishlist, Notes, Settings, Login, Register
    ├── services/
    │   └── api.js              # Centralized fetch wrapper for all API endpoints
    └── utils/
        ├── calendar.js         # Monthly calendar grid helper
        ├── date.js             # Date key formatting helper
        └── week.js             # Current week dates helper
```

---

## Prerequisites & Local Setup

### Prerequisites
- **Node.js** (v18 or newer recommended)
- **npm**
- A **MongoDB** database (local instance or MongoDB Atlas URI)

### 1. Clone the Repository
```bash
git clone https://github.com/samarthgh345-jpg/bullet-journal.git
cd bullet-journal
```

### 2. Install Dependencies
Install both root (frontend) and `server/` (backend) dependencies:
```bash
npm install
cd server && npm install
cd ..
```

### 3. Configure Environment Variables
Create `server/.env` with your own values (never commit this file to Git):

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_signing_secret
NODE_ENV=development
FRONTEND_URL=http://localhost:5173
```

| Variable | Required | Description |
| :--- | :---: | :--- |
| `PORT` | No | Express server port (defaults to `5000`) |
| `MONGODB_URI` | Yes | MongoDB connection string used by `server/config/db.js` |
| `JWT_SECRET` | Yes | Secret used to sign and verify JWT tokens |
| `NODE_ENV` | No | Set to `production` to serve `dist/` and enable production CORS origin |
| `FRONTEND_URL` | Production | Allowed CORS origin when `NODE_ENV=production` |

### 4. Run Locally
Start the backend API server (from `server/`):
```bash
cd server
npm run dev
```

In a separate terminal at the repository root, start the Vite dev server:
```bash
npm run dev
```

- Frontend: `http://localhost:5173`
- Backend API: `http://localhost:5000/api`

---

## Available Scripts

### Root `package.json`

| Command | Script | Purpose |
| :--- | :--- | :--- |
| `npm run dev` | `vite` | Start the Vite frontend dev server |
| `npm run build` | `vite build` | Build the production frontend bundle into `dist/` |
| `npm run lint` | `oxlint` | Run Oxlint across the project |
| `npm run preview` | `vite preview` | Preview the production `dist/` build locally |
| `npm start` | `node server/server.js` | Start the Express server (serves `dist/` when `NODE_ENV=production`) |
| `npm run heroku-postbuild` | `npm run build && cd server && npm install` | Build frontend and install backend dependencies |

### `server/package.json`

| Command | Script | Purpose |
| :--- | :--- | :--- |
| `npm start` | `node server.js` | Run the Express server |
| `npm run dev` | `nodemon server.js` | Run the Express server with auto-reload |

---

## Deployment

- **Render (Live Deployment):** Hosted at https://bullet-journal-app-2026.onrender.com/.
  - Build command builds the frontend (`npm run build`) and installs server dependencies.
  - Start command runs `npm start` (`node server/server.js`) with `NODE_ENV=production`, serving both `/api/*` endpoints and the static React build from `dist/`.
  - Required Render environment variables: `MONGODB_URI`, `JWT_SECRET`, `NODE_ENV=production`, and `FRONTEND_URL`.
- **Vercel (`vercel.json`):** Configured with `@vercel/node` for `server/server.js` and `@vercel/static-build` for the frontend, rewriting `/api/(.*)` to `/server/server.js` and all other paths to `/index.html`.

---

## Security Notes

- Never commit `.env` files, MongoDB credentials, or `JWT_SECRET` values to version control.
- Passwords are stored exclusively as `bcryptjs` hashes, never in plain text.
- All journal resource endpoints enforce JWT authentication via `server/middleware/authMiddleware.js` and scope queries to the authenticated user.
