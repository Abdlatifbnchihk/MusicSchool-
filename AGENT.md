# 🎵 MusicSchool — AGENT.md
> Master reference for developers, AI agents, and contributors.
> Read this file before touching any code.

---

## 📌 Project Summary

**MusicSchool** is a multi-role web platform built with **Laravel 11** that connects music teachers with students. It allows students to discover teachers, book lessons, track their learning progress, and manage payments. Teachers manage their schedule, accept requests, give feedback, and track earnings. Admins oversee the whole platform.

---

## 🏗️ Tech Stack

| Layer        | Technology                        |
|--------------|-----------------------------------|
| Backend      | Laravel 11 (PHP 8.2+)             |
| Database     | MySQL 8                           |
| Frontend     | Blade + Bootstrap 5 + Alpine.js   |
| Charts       | Chart.js                          |
| Auth         | Laravel Breeze (session-based)    |
| Payments     | Stripe (via laravel-stripe)       |
| Email        | Laravel Mail + Mailtrap (dev)     |
| Queue        | Laravel Queue (database driver)   |
| Storage      | Laravel Storage (local/S3)        |
| Testing      | PHPUnit + Laravel Feature Tests   |

---

## 👥 User Roles

| Role    | Description                                                     |
|---------|-----------------------------------------------------------------|
| `admin`   | Platform owner. Full control over users, content, and reports |
| `teacher` | Music professional. Manages schedule, lessons, and feedback   |
| `student` | Learner. Browses teachers, books lessons, tracks progress     |

Role is stored in `users.role` (enum: admin, teacher, student).  
Each role has a dedicated middleware: `AdminMiddleware`, `TeacherMiddleware`, `StudentMiddleware`.

---

## 🗄️ Database — Table Overview

```
users               → All roles share this table
teachers            → Extended teacher profile (1:1 with users)
students            → Extended student profile (1:1 with users)
instruments         → Instrument catalog (Guitar, Piano, Violin…)
teacher_availability→ Weekly time slots per teacher
lessons             → Booking records (teacher ↔ student)
progress            → Post-lesson feedback by teacher
payments            → Payment records linked to lessons
reviews             → Student reviews of teachers
messages            → Direct messages between users
notifications       → In-app notifications
```

---

## 🔁 Application Logic Flow

### Student Books a Lesson
```
Student browses teachers → views profile → selects time slot
  → creates booking (status: pending)
  → Teacher gets notified
  → Teacher accepts/rejects
  → If accepted: student pays via Stripe
  → Lesson status → confirmed
  → Lesson takes place
  → Teacher submits feedback + rating
  → Lesson status → completed
  → Student can leave a review
```

### Payment Flow
```
Student selects lesson → checkout page (Stripe)
  → Payment intent created
  → On success: payment record saved (status: paid)
  → Teacher earnings updated
  → Invoice emailed to student
```

---

## 📁 Project Structure

```
app/
├── Http/
│   ├── Controllers/
│   │   ├── Auth/               ← Breeze auth controllers
│   │   ├── Admin/
│   │   │   ├── DashboardController.php
│   │   │   ├── UserController.php
│   │   │   ├── LessonController.php
│   │   │   ├── PaymentController.php
│   │   │   └── InstrumentController.php
│   │   ├── Teacher/
│   │   │   ├── DashboardController.php
│   │   │   ├── ProfileController.php
│   │   │   ├── AvailabilityController.php
│   │   │   ├── LessonController.php
│   │   │   ├── ProgressController.php
│   │   │   ├── EarningsController.php
│   │   │   └── MessageController.php
│   │   └── Student/
│   │       ├── DashboardController.php
│   │       ├── ProfileController.php
│   │       ├── TeacherBrowseController.php
│   │       ├── BookingController.php
│   │       ├── LessonController.php
│   │       ├── ProgressController.php
│   │       ├── PaymentController.php
│   │       ├── ReviewController.php
│   │       └── MessageController.php
│   └── Middleware/
│       ├── AdminMiddleware.php
│       ├── TeacherMiddleware.php
│       └── StudentMiddleware.php
├── Models/
│   ├── User.php
│   ├── Teacher.php
│   ├── Student.php
│   ├── Instrument.php
│   ├── TeacherAvailability.php
│   ├── Lesson.php
│   ├── Progress.php
│   ├── Payment.php
│   ├── Review.php
│   ├── Message.php
│   └── Notification.php
├── Mail/
│   ├── BookingConfirmed.php
│   ├── BookingRejected.php
│   ├── LessonReminder.php
│   └── InvoiceMail.php
└── Policies/
    ├── LessonPolicy.php
    └── MessagePolicy.php

database/
├── migrations/         ← One file per table
└── seeders/
    ├── DatabaseSeeder.php
    ├── InstrumentSeeder.php
    └── UserSeeder.php

resources/views/
├── layouts/
│   ├── app.blade.php       ← Base layout
│   ├── admin.blade.php
│   ├── teacher.blade.php
│   └── student.blade.php
├── auth/
├── admin/
├── teacher/
└── student/

routes/
├── web.php             ← All web routes
└── api.php             ← (future: mobile API)
```

---

## 🔐 Auth & Middleware

- Auth handled by **Laravel Breeze** (email + password)
- After login, redirect by role:
  - admin   → `/admin/dashboard`
  - teacher → `/teacher/dashboard`
  - student → `/student/dashboard`
- Route groups protected by role middleware:
  ```php
  Route::middleware(['auth', 'teacher'])->prefix('teacher')->group(...)
  Route::middleware(['auth', 'admin'])->prefix('admin')->group(...)
  Route::middleware(['auth', 'student'])->prefix('student')->group(...)
  ```

---

## 🔑 Key Business Rules

1. A teacher can only be booked during their declared availability slots.
2. A student cannot book the same teacher for overlapping times.
3. Feedback can only be submitted once per lesson.
4. Payment must be completed before a lesson is marked `confirmed`.
5. Only students who completed a lesson can leave a review.
6. Admin can suspend teachers or students (sets `users.status = suspended`).
7. Cancelled lessons within 24h of scheduled time are non-refundable (policy, enforce in controller).

---

## 🧪 Testing Strategy

- **Feature tests** for every controller action (HTTP + DB assertions)
- **Unit tests** for model scopes and helpers
- Test files mirror `app/Http/Controllers/` structure under `tests/Feature/`
- Use `RefreshDatabase` trait
- Factories: `UserFactory`, `TeacherFactory`, `LessonFactory`

---

## 🚀 Setup (Local Dev)

```bash
git clone <repo>
cd music-school
composer install
cp .env.example .env
php artisan key:generate
# Configure .env: DB, STRIPE_KEY, MAIL_*
php artisan migrate --seed
php artisan serve
```

---

## 📎 Related Specs

| File | Description |
|------|-------------|
| `specs/DATABASE.md`      | Full schema with column types and indexes |
| `specs/ROUTES.md`        | Complete route table for all roles        |
| `specs/JIRA_TASKS.md`    | Sprint breakdown and task descriptions    |
| `specs/GITHUB_BRANCHES.md` | Branch naming strategy and PR rules     |
| `specs/FEATURES.md`      | Feature list per role with acceptance criteria |
| `specs/UI_COMPONENTS.md` | Blade component library reference        |