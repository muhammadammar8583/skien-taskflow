# 🧶 Skein
 
A task management app built with **Next.js**, **TypeScript**, **Prisma** and **MySQL**, starting with a complete, production-minded authentication system.
 
> **Why "Skein"?** A skein is a neatly coiled bundle of yarn: a fitting name for turning tangled work into something organized.
 
Skein is a portfolio project focused on full-stack fundamentals: API design with Next.js route handlers, relational data modelling with Prisma, secure authentication, and automated tests.
 
---
 
## ✨ Features
 
### Authentication (complete)
- **Register and login** via Next.js API routes, consumed by the Next.js frontend
- **Password hashing** with bcrypt
- **JWT sessions** signed with `jose` (HS256) and stored in an `httpOnly`, `sameSite=lax` cookie (1-day expiry)
- **Protected pages**: server-side `requireAuth()` verifies the JWT and checks the user still exists before rendering
- **Logout** that clears the session cookie
- **Forgot / reset password with email OTP**
  - 6-digit OTP generated with `crypto.randomInt` and emailed via **Nodemailer** (SMTP)
  - OTPs and reset tokens are stored only as **HMAC-SHA256 hashes**, compared with `timingSafeEqual`
  - OTP expires in **10 minutes**, and the follow-up reset token in **15 minutes**
  - Maximum of **5 attempts** per OTP
  - Resetting a password **revokes all existing sessions** through an `authVersion` counter embedded in the JWT
- **Rate limiting** on password-reset endpoints (per IP and per email, including a 60-second resend cooldown) using **Upstash Redis** sliding windows, with an in-memory fallback for local development
- **Validation** of every request body with **Zod**, including strong-password rules (upper, lower, number, symbol, 8–128 chars)
- **Environment validation**: required secrets and SMTP settings are checked with Zod at runtime
### App shell (UI)
- Dashboard layout with a collapsible sidebar, header, organization switcher and user menu
- Kanban board UI (`/board`) with Backlog, Todo, In Progress, Done and Canceled columns, priorities, assignees and due dates, currently using sample data
- Built with **Tailwind CSS v4** and **shadcn/ui** components
---
 
## 🛠️ Tech Stack
 
| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router, Route Handlers) |
| Language | TypeScript |
| Database | MySQL / MariaDB |
| ORM | Prisma 7 (MariaDB driver adapter, migrations) |
| Auth | Custom JWT auth (`jose`, `bcrypt`) |
| Validation | Zod |
| Email | Nodemailer (SMTP) |
| Rate limiting | Upstash Redis (`@upstash/ratelimit`) |
| Client state | Redux Toolkit + redux-persist, TanStack React Query, Axios |
| UI | Tailwind CSS v4, shadcn/ui, lucide-react |
| Testing | Vitest |
 
---
 
## 🗄️ Data Model
 
```
User ──< PasswordResetOtp
```
 
- **User**: `first_name`, `last_name`, `email` (unique), `password` (bcrypt hash), `authVersion`
- **PasswordResetOtp**: `otpHash`, `purpose`, `expiresAt`, `attempts`, `verifiedAt`, `usedAt`, `resetTokenHash`, `resetTokenExpiresAt` (indexed on user, expiry and purpose)
The schema lives in `prisma/schema.prisma` and its history is in `prisma/migrations`.
 
---
 
## 🔌 API Endpoints
 
All endpoints live under `app/api/auth/` and accept/return JSON.
 
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/register` | Create an account |
| `POST` | `/api/auth/login` | Verify credentials and set the `auth-token` cookie |
| `POST` | `/api/auth/logout` | Clear the session cookie |
| `POST` | `/api/auth/forgot-password` | Email a 6-digit OTP (rate limited) |
| `POST` | `/api/auth/verify-otp` | Verify the OTP and return a short-lived reset token |
| `POST` | `/api/auth/reset-password` | Set a new password and revoke existing sessions |
 
---
 
## 🚀 Getting Started
 
### Prerequisites
- Node.js 20+
- A MySQL or MariaDB database
- An SMTP account for sending emails (e.g. Gmail app password, Mailtrap, Resend SMTP)
- *(Production only)* an Upstash Redis database
### Setup
 
```bash
# Clone
git clone https://github.com/muhammadammar8583/skien-taskflow.git
cd skien-taskflow
 
# Install dependencies
npm install
 
# Configure environment
cp .env.example .env
# → fill in the database, JWT/OTP secrets and SMTP values
 
# Apply database migrations and generate the Prisma client
npx prisma migrate dev --config prisma7.config.ts
npx prisma generate --config prisma7.config.ts
 
# Run the dev server
npm run dev
```
 
Open [http://localhost:3000](http://localhost:3000), create an account at `/register` and log in.
 
### Environment variables
 
| Variable | Required | Description |
|---|---|---|
| `DATABASE_URL` | ✅ | MySQL connection string (used by Prisma migrations) |
| `DATABASE_HOST`, `DATABASE_USER`, `DATABASE_PASSWORD`, `DATABASE_NAME` | ✅ | Connection details for the MariaDB adapter at runtime |
| `JWT_SECRET` | ✅ | Secret for signing session JWTs |
| `OTP_HMAC_SECRET` | ✅ | Separate secret for hashing OTPs and reset tokens (must differ from `JWT_SECRET`) |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM` | ✅ | Email delivery |
| `SMTP_SECURE` | Optional | Defaults to `true` when the port is 465 |
| `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN` | Production | Distributed rate limiting; omit both in development to use the in-memory limiter |
 
---
 
## 🧪 Testing
 
```bash
npm test
```
 
There are **31 Vitest tests** covering registration, login, logout, forgot password, OTP generation and verification, the password-reset service, rate limiting and environment validation.
 
---
 
## 📁 Project Structure
 
```
skien-taskflow/
├── app/
│   ├── (auth)/              # login, register, forgot-password, verify-otp, reset-password
│   ├── api/auth/            # authentication route handlers
│   ├── board/               # Kanban board page (protected)
│   └── page.tsx             # Dashboard (protected)
├── components/
│   ├── auth/                # auth layout, password requirements
│   ├── board/               # Kanban board UI
│   ├── shell/               # sidebar, header, user menu, org switcher
│   └── ui/                  # shadcn/ui components
├── lib/                     # auth guard, Prisma client, env validation, OTP, mailer, rate limiting, validators
├── services/                # API services and password-reset business logic
├── helpers/                 # API response helpers, messages, routes, logger
├── store/ & reducers/       # Redux Toolkit store
├── hooks/                   # React Query auth hooks
├── prisma/                  # schema and migrations
└── tests/                   # Vitest test suites
```
 
---
 
## 🗺️ Roadmap
 
- [x] Project setup, Prisma and MySQL
- [x] Authentication: register, login, logout, protected routes
- [x] Password reset with email OTP, rate limiting and session revocation
- [x] Dashboard shell and Kanban board UI
- [ ] Change password for signed-in users (endpoint stubbed)
- [ ] Projects and issues CRUD backed by the database
- [ ] Connect the Kanban board to real data with drag-and-drop
- [ ] Organizations, team invitations and role-based access
- [ ] Deployment
---
 
## 👤 Author
 
**Muhammad Ammar Malik**: [GitHub](https://github.com/muhammadammar8583) · [LinkedIn](https://www.linkedin.com/in/ammar-malik-672b10198)
 
