# 🌿 GITHUB_BRANCHES.md — Branch Strategy & PR Rules

## Branch Model: GitHub Flow (simplified Git Flow)

```
main
 └── develop
      ├── feature/MS-1-laravel-setup
      ├── feature/MS-10-auth-register
      ├── feature/MS-16-teacher-dashboard
      └── fix/MS-23-lesson-accept-bug
```

---

## Branch Types

| Prefix     | When to use                              | Example                                |
|------------|------------------------------------------|----------------------------------------|
| `feature/` | New feature or task                      | `feature/MS-16-teacher-dashboard`      |
| `fix/`     | Bug fix on develop                       | `fix/MS-23-lesson-accept-null`         |
| `hotfix/`  | Critical bug on main (production)        | `hotfix/MS-37-stripe-crash`            |
| `chore/`   | Config, deps, refactor (no feature)      | `chore/update-dependencies`            |
| `test/`    | Adding or fixing tests only              | `test/MS-53-auth-feature-tests`        |
| `docs/`    | Documentation only                       | `docs/update-api-readme`              |

---

## Branch Naming Rules

```
{type}/MS-{task-id}-{short-kebab-description}
```

- Always include the Jira task ID (`MS-XX`)
- Use lowercase kebab-case for description
- Max 60 characters total
- No spaces, underscores, or special characters

### ✅ Good examples
```
feature/MS-16-teacher-dashboard
feature/MS-37-stripe-payment-checkout
fix/MS-23-null-pointer-lesson-accept
hotfix/MS-50-email-reminder-crash
```

### ❌ Bad examples
```
teacher_dashboard          ← no task ID, wrong format
MS37StripePayment          ← camelCase, no type
feature/my-changes         ← no task ID
```

---

## Workflow

### Starting a new task
```bash
git checkout develop
git pull origin develop
git checkout -b feature/MS-16-teacher-dashboard
```

### During work
```bash
git add .
git commit -m "MS-16: add teacher dashboard stats cards"
git push origin feature/MS-16-teacher-dashboard
```

### Commit Message Format
```
MS-{id}: {imperative short description}

[optional body if needed]
```

Examples:
```
MS-16: add teacher dashboard stats cards
MS-37: integrate Stripe PaymentIntent checkout
MS-23: fix null error when rejecting lesson without reason
```

### Creating a PR
- Title: `[MS-16] Teacher Dashboard`
- Base branch: `develop`
- Description: what changed, how to test, screenshots (for UI)
- PR must pass CI (lint + tests) before merge
- Squash merge into develop

### Releasing to main
```bash
git checkout main
git merge develop --no-ff -m "release: Sprint 3 - Teacher Module"
git tag v0.3.0
git push origin main --tags
```

---

## Protected Branches

| Branch    | Rule                                                    |
|-----------|---------------------------------------------------------|
| `main`    | No direct push. PR required. Must pass all CI checks.   |
| `develop` | No direct push. PR required. At least 1 passing CI.    |

---

## Complete Branch List (all sprints)

### Sprint 1 — Setup
```
feature/MS-1-laravel-init
feature/MS-2-breeze-auth
feature/MS-3-migrations
feature/MS-4-models
feature/MS-5-seeders
feature/MS-6-role-middleware
feature/MS-7-base-layouts
feature/MS-8-storage-config
feature/MS-9-env-mailtrap
```

### Sprint 2 — Auth
```
feature/MS-10-register-role-selection
feature/MS-11-login-role-redirect
feature/MS-12-email-verification
feature/MS-13-password-reset
feature/MS-14-teacher-onboarding
feature/MS-15-student-onboarding
```

### Sprint 3 — Teacher Part 1
```
feature/MS-16-teacher-dashboard
feature/MS-17-teacher-profile-view
feature/MS-18-teacher-profile-edit
feature/MS-19-availability-index
feature/MS-20-availability-edit
feature/MS-21-teacher-lessons-index
feature/MS-22-teacher-lesson-show
```

### Sprint 4 — Teacher Part 2
```
feature/MS-23-lesson-requests
feature/MS-24-progress-feedback-form
feature/MS-25-earnings-charts
feature/MS-26-messages-inbox
feature/MS-27-message-thread
```

### Sprint 5 — Student Part 1
```
feature/MS-28-student-dashboard
feature/MS-29-student-profile-edit
feature/MS-30-browse-teachers
feature/MS-31-teacher-public-profile
feature/MS-32-booking-step1
feature/MS-33-booking-step2
```

### Sprint 6 — Student Part 2 + Payments
```
feature/MS-34-student-lessons-index
feature/MS-35-student-lesson-show
feature/MS-36-progress-tracker
feature/MS-37-stripe-checkout
feature/MS-38-payment-success-invoice
feature/MS-39-payment-history
feature/MS-40-leave-review
feature/MS-41-student-messages
```

### Sprint 7 — Admin
```
feature/MS-42-admin-dashboard
feature/MS-43-admin-teachers
feature/MS-44-admin-students
feature/MS-45-instruments-crud
feature/MS-46-admin-lessons
feature/MS-47-payments-report
```

### Sprint 8 — Notifications + Tests
```
feature/MS-48-email-booking-request
feature/MS-49-email-booking-confirmed
feature/MS-50-email-lesson-reminder
feature/MS-51-email-invoice
feature/MS-52-inapp-notifications
test/MS-53-auth-tests
test/MS-54-teacher-tests
test/MS-55-student-payment-tests
test/MS-56-admin-tests
chore/MS-57-ui-polish
chore/MS-58-qa-deploy
```