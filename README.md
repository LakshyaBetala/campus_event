# 🎓 Campus Event Management System

A fully functional, full-stack **Campus Event Management System** built with **Next.js 16**, **Prisma ORM**, and **SQLite**. Designed as a portable demo that runs on any machine with zero cloud configuration required.

---

**On this page** · [Features](#-features) · [Tech Stack](#️-tech-stack) · [Getting Started](#-getting-started) · [Demo Credentials](#-demo-credentials) · [Project Structure](#-project-structure)

## 📸 Features

### 👨‍🎓 Student Flow
- Secure login with real credential validation
- Browse **approved** upcoming events in a responsive card grid
- Filter events by category (Workshop, Technical, Cultural)
- Real-time, case-insensitive **search bar** with empty state handling
- View detailed event pages with date, venue, organizer, and availability progress bar
- **Register for events** — with duplicate prevention (you can't register twice) and max-capacity enforcement
- View "My Registered Events" tab

### 👩‍🏫 Faculty Flow
- Create new events (submitted for admin approval, visible only after approval)
- Dashboard with personal event stats (total events, registrations, fill rate)
- **View participant list** for each event — with Student Name, ID, Email, registration date
- **Download participant list as CSV** with one click

### 🛡️ Admin Flow
- View real-time system analytics: **Total Users**, **Total Events**, **Total Registrations**
- Review **pending event submissions** from faculty
- **Approve** events (published instantly to the student dashboard)
- **Reject** events (removed from the queue)

---

## 🗂️ Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router, Server Components) |
| Language | TypeScript |
| Styling | Tailwind CSS v4 |
| Icons | Lucide React |
| ORM | Prisma v5 |
| Database | SQLite (local file, zero cloud setup) |
| Runtime | Node.js ≥ 18 |

---

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) **v18 or higher**
- npm (comes with Node.js)

### 1. Clone the repository

```bash
git clone https://github.com/LakshyaBetala/campus_event.git
cd campus_event
```

### 2. Install dependencies

```bash
npm install
```

### 3. Set up the database

This creates the local SQLite database file and seeds it with demo data:

```bash
npx prisma db push
npx tsx prisma/seed.ts
```

> **No `.env` configuration needed.** The SQLite database is stored as `prisma/dev.db` directly in the project folder.

### 4. Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 🔑 Demo Credentials

| Role | Email | Password |
|---|---|---|
| 👨‍🎓 Student | `student@demo.com` | `password123` |
| 👩‍🏫 Faculty | `faculty@demo.com` | `password123` |
| 🛡️ Admin | `admin@demo.com` | `password123` |

> **Tip:** On the login page, just click the **"Login as Demo [Role]"** button for instant one-click access without typing.

---

## 📁 Project Structure

```
campus_event_management/
├── app/
│   ├── page.tsx                        # Login page (/)
│   ├── student/
│   │   ├── page.tsx                    # Student dashboard (/student)
│   │   ├── DashboardClient.tsx         # Interactive dashboard UI
│   │   └── events/[id]/
│   │       ├── page.tsx                # Event details (/student/events/:id)
│   │       └── EventDetailsClient.tsx
│   ├── faculty/
│   │   ├── page.tsx                    # Faculty dashboard (/faculty)
│   │   ├── FacultyDashboardClient.tsx
│   │   ├── create/
│   │   │   ├── page.tsx               # Create event form (/faculty/create)
│   │   │   └── CreateEventClient.tsx
│   │   └── events/[id]/participants/
│   │       ├── page.tsx               # Participant list (/faculty/events/:id/participants)
│   │       └── ParticipantListClient.tsx
│   ├── admin/
│   │   ├── page.tsx                   # Admin dashboard (/admin)
│   │   └── AdminDashboardClient.tsx
│   └── api/
│       ├── auth/login/route.ts        # POST /api/auth/login
│       ├── events/
│       │   ├── route.ts              # POST /api/events (create)
│       │   └── register/route.ts     # POST /api/events/register
│       ├── admin/events/route.ts      # GET/PATCH /api/admin/events
│       └── faculty/participants/route.ts # GET /api/faculty/participants
├── prisma/
│   ├── schema.prisma                  # Database schema
│   ├── seed.ts                        # Demo data seeder
│   └── dev.db                         # SQLite database (auto-generated)
└── lib/
    └── prisma.ts                      # Prisma singleton client
```

---

## 🗄️ Database Schema

```prisma
model User {
  id            String         @id @default(cuid())
  email         String         @unique
  passwordHash  String
  name          String
  role          String         // "STUDENT" | "FACULTY" | "ADMIN"
  events        Event[]
  registrations Registration[]
}

model Event {
  id              String         @id @default(cuid())
  title           String
  description     String
  date            String
  time            String
  venue           String
  category        String
  maxParticipants Int
  posterUrl       String?
  status          String         @default("PENDING") // "PENDING" | "APPROVED" | "REJECTED"
  createdAt       DateTime       @default(now())
  facultyId       String
  ...
}

model Registration {
  id        String   @id @default(cuid())
  studentId String
  eventId   String
  createdAt DateTime @default(now())

  @@unique([studentId, eventId])  // Prevents duplicate registrations
}
```

---

## 🔄 Event Lifecycle

```
Faculty creates event → status: PENDING
        ↓
Admin reviews on /admin dashboard
        ↓
   ┌────┴────┐
Approved    Rejected
   ↓            ↓
status:      Deleted
APPROVED     from DB
   ↓
Visible to students on /student dashboard
```

---

## 📡 API Reference

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/login` | Validate credentials, return user role |
| `POST` | `/api/events` | Faculty: create a new event (PENDING) |
| `POST` | `/api/events/register` | Student: register for an event |
| `GET` | `/api/admin/events` | Admin: get pending events + analytics |
| `PATCH` | `/api/admin/events` | Admin: approve or reject an event |
| `GET` | `/api/faculty/participants?eventId=&format=json\|csv` | Faculty: get/download participant list |

---

## 📋 Sprint Compliance

| User Story | Status |
|---|---|
| US01 - Secure Login w/ role routing & error handling | ✅ |
| US02 - View events sorted chronologically (approved only) | ✅ |
| US03 - Register with duplicate prevention & capacity limits | ✅ |
| US04 - Admin approve/reject pending events | ✅ |
| US05 - Admin system analytics dashboard | ✅ |
| US06 - Real-time case-insensitive search + empty states | ✅ |
| US07 - Faculty participant list with CSV download | ✅ |
| Async notifications on registration | ✅ (fire-and-forget via `setImmediate`) |

---

## 🛠️ Re-seeding the Database

If you want to reset all data back to the demo state:

```bash
npx prisma db push --force-reset
npx tsx prisma/seed.ts
```

---

## 📝 Notes

- **Authentication** in this demo uses plaintext password comparison for simplicity. In a production system, replace with `bcrypt.compare()`.
- **Notifications** are simulated via `console.log` using a fire-and-forget `setImmediate()` pattern. In production, integrate with a queue like BullMQ or Inngest + a transactional email provider.
- The SQLite `.db` file is committed to the repo so the demo works out-of-the-box after cloning. In production, add `prisma/dev.db` to `.gitignore`.
