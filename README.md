## MERN Authentication System — Full Project Guide

This repository contains a complete MERN application for user authentication and a travel booking platform API. It includes a Node/Express backend with MongoDB, and a React + Vite frontend. The system supports registration, login, email verification, password reset, role-based access (user/admin), travel packages, bookings, payments, and feedback.

Who this is for
- Non‑developers: quick overview, how to run locally, and what the app does
- Developers: architecture, API map, environment, and troubleshooting

What’s inside
- Backend: Express 5, Mongoose 8, JWT cookies, Nodemailer, modular routes/controllers/models
- Frontend: React 19 + Vite 7, axios client with credentials, route guards, pages and admin screens

Links
- Backend entry: server/server.js
- Frontend entry: client/client/src/main.jsx

---

Features
- Auth: register/login/logout, email verification via OTP, password reset via OTP
- Cookies: httpOnly, environment-aware `secure` and `sameSite`
- Roles: user and admin, protected routes, admin management endpoints
- Travel domain: packages CRUD, booking flow, payments, feedback with rating aggregation
- DX: Vite proxy, modular structure, clear API surface

Architecture
- Web: React + Vite serves the UI on port 5173
- API: Express serves REST API on port 4000
- DB: MongoDB via Mongoose
- Email: SMTP via Nodemailer (e.g., Gmail/SendGrid)

Folder Structure
```
server/                 Express API
  config/               DB + mail config
  controllers/          Route handlers
  middleware/           userAuth/adminAuth
  models/               Mongoose schemas
  routes/               Express routers
  server.js             App bootstrap

client/client/          React + Vite app
  src/config/api.js     Axios client + endpoints
  src/context/          Auth context
  src/components/       Route guards, layout
  src/pages/            Screens (user + admin)
```

Environment Variables
Create server/.env
```
PORT=4000
MONGODB_URI=your_mongodb_uri
JWT_SECRET=replace-with-strong-secret
FRONTEND_URL=http://localhost:5173
SENDER_EMAIL=your@email
SMTP_USER=your_smtp_user
SMTP_PASS=your_smtp_pass
ADMIN_SECRET_KEY=choose-strong-admin-secret
```

Local Setup
```
# Backend
cd server
npm install
npm run server

# Frontend (new terminal)
cd client/client
npm install
npm run dev
```
- Frontend: http://localhost:5173
- API check: http://localhost:4000 (Should show “GHUMMGHAMM API Working Fine”)

API Overview (high level)
- Auth: POST /api/auth/(register|login|logout|is-auth|send-verify-otp|verify-account|send-reset-otp|reset-password|register-admin)
- Users: GET /api/user/data; Admin: list/update-role/delete/stats
- Packages: list/search/featured/get-by-id; Admin: create/update/delete (soft)
- Bookings: create/list/cancel/get; Admin: list/update-status/stats
- Payments: initiate/verify/get; Admin: list/manual-verify/refund/stats
- Feedbacks: submit/my-feedbacks; public package feedback list; Admin moderation

Frontend Integration
- Axios client: client/client/src/config/api.js uses `/api` base with Vite proxy and `withCredentials:true`
- Auth context: client/client/src/context/AuthContext.jsx loads auth via `is-auth` then `user/data`
- Route guards: `ProtectedRoute` and `AdminRoute` wrap screens

Key Security Notes
- Cookies: httpOnly, secure in production, strict/none sameSite
- Auth middleware: decodes JWT and injects `req.body.userId`
- Admin middleware: enforces `role === 'admin'`
- Input checks across controllers; consider adding schema validation and rate limits for production

Troubleshooting
- “Blank page” on localhost: use http://localhost:5173, not bare `localhost`
- Cookies not set: ensure requests go via `/api` proxy and CORS origin matches `FRONTEND_URL`
- Node version: prefer Node 18+
- Port conflicts: change Vite port in client/client/vite.config.js or API `PORT` in .env

Quick Test with curl
```
curl -i http://localhost:4000/
curl -i http://localhost:5173/api/auth/is-auth
```

Roadmap
- Harden security (helmet, rate limiting, request validation)
- Payment gateway signature verification + idempotency
- Booking completion policy for feedback flow
- Better logging and error status codes (consistent 401/403/4xx)

FAQ
- Q: How do I create the first admin?
  A: POST /api/auth/register-admin with `adminSecret` matching `ADMIN_SECRET_KEY`.
- Q: Why can’t I access admin pages?
  A: Ensure the user `role` is `admin` and frontend auth has loaded.
- Q: Can I deploy quickly?
  A: Yes—host API (Render/Railway), MongoDB Atlas, and serve the built Vite app.

Contributing
- Branch from main, use clear commit messages, open a PR

License
- Not specified; add one if needed

Maintainer
- KeenIsHere — https://github.com/KeenIsHere

Last Updated: 13 Jan 2026
