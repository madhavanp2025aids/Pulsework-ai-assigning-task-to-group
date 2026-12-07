# PulseWorks AI — Team Collaboration & Task Workspace (MERN)

A beginner-friendly, full-stack MERN application for team task management, real-time chat and notifications, cloud file attachments, and AI-powered task summarization.

## Tech Stack

- **Frontend:** React 19, Vite, React Router DOM, Axios, Tailwind CSS, Lucide Icons, Socket.IO Client
- **Backend:** Node.js, Express.js, Mongoose (MongoDB), Socket.IO
- **Auth & Security:** `bcryptjs`, `jsonwebtoken` (HttpOnly cookies), Helmet, CORS, `express-rate-limit`, Zod validation, Winston logging
- **File Storage:** Multer + Cloudinary (HTTPS URLs stored in MongoDB)
- **AI Integration:** Google Gemini API (`@google/generative-ai`)

---

## Project Structure

```text
pulseworks-ai/
├── backend/
│   ├── src/
│   │   ├── config/         # MongoDB & Cloudinary config
│   │   ├── controllers/    # Route handlers (auth, users, tasks, uploads, ai, chat, notifications)
│   │   ├── middleware/     # JWT protect, RBAC authorize, rate limiters, Multer, Zod, error handler
│   │   ├── models/         # Mongoose schemas (User, Task, Notification, Message, ActivityFeed)
│   │   ├── routes/         # Express API routes
│   │   ├── sockets/        # Authenticated Socket.IO real-time chat, presence & notifications
│   │   ├── utils/          # Winston logger, Zod schemas, JWT cookie helpers, seed script
│   │   └── server.js       # Express + Socket.IO entry point
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── components/     # ProtectedRoute
│   │   ├── context/        # AuthContext, SocketContext
│   │   ├── layouts/        # AppLayout (sidebar + top bar)
│   │   ├── pages/          # Login, Register, Dashboard, Tasks, TaskForm, TaskDetail, Users, Chat, Profile, Settings
│   │   ├── services/       # Axios instance (withCredentials: true)
│   │   └── utils/          # Date, size, and badge formatters
│   └── .env.example
└── README.md
```

---

## Quick Setup Instructions

### 1. Configure Backend Environment Variables

Copy `backend/.env.example` to `backend/.env` and fill in your values:

```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://127.0.0.1:27017/pulseworks_ai
JWT_SECRET=your_super_secret_jwt_key_change_this
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:5173

# Cloudinary (for task attachments)
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Google Gemini API (for AI task summaries)
GEMINI_API_KEY=your_gemini_api_key
```

> **Tip:** You can use either a local MongoDB instance or a free MongoDB Atlas connection string for `MONGODB_URI`.

### 2. Configure Frontend Environment Variables

Copy `frontend/.env.example` to `frontend/.env`:

```env
VITE_API_URL=http://localhost:5000/api
VITE_SOCKET_URL=http://localhost:5000
```

### 3. Install & Run

**Backend:**
```bash
cd backend
npm install
# Optional: seed demo Admin & Member accounts + sample tasks
npm run seed
# Start backend dev server
npm run dev
```

**Frontend (in a second terminal):**
```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

---

## Demo Accounts (after `npm run seed`)

- **Admin:** `admin@pulseworks.ai` / `Password123!`
- **Member:** `alex@pulseworks.ai` / `Password123!`
- **Member:** `priya@pulseworks.ai` / `Password123!`

*(If you don't run the seed script, the very first user you register via `/register` automatically becomes the Workspace Admin.)*

---

## Key Features & RBAC Summary

| Feature | Admin | Member |
| :--- | :---: | :---: |
| Register / Login / Logout (HttpOnly JWT) | Yes | Yes |
| View Dashboard & Live Activity Feed | All workspace tasks | Assigned / created tasks |
| Create & Update Tasks | Yes | Yes (own/assigned tasks) |
| Delete Tasks | Yes | No (blocked on backend) |
| Assign Tasks & Manage Users | Yes | No (blocked on backend) |
| Upload Task Attachments (Cloudinary, max 5 MB) | Yes | Yes (on authorized tasks) |
| AI Task Summarization (Gemini API) | Yes | Yes (on authorized tasks) |
| Real-time 1-on-1 Chat & Notifications (Socket.IO) | Yes | Yes |
