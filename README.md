# MSNS-Auth — Authenticated School LMS & Operations Portal

[![CI](https://github.com/H410M-H/msns-auth/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/H410M-H/msns-auth/actions/workflows/ci.yml) [![Release](https://img.shields.io/github/v/release/H410M-H/msns-auth?include_prereleases&style=flat-square)](https://github.com/H410M-H/msns-auth/releases) [![Discussions](https://img.shields.io/github/discussions/H410M-H/msns-auth?style=flat-square)](https://github.com/H410M-H/msns-auth/discussions)

An intermediate milestone in the **MSNS-LMS** evolution built on the **T3 Stack**, adding unified user authentication, academic grading, Google Cloud Storage uploads, and an integrated school events/reminder calendar. (Evolved into production `H410M-H/msns-build` at [lms.msns.edu.pk](https://lms.msns.edu.pk)).

## 📸 Visual Preview (Live Production Evolution — `lms.msns.edu.pk`)

![MSNS LMS Live Portal](docs/screenshots/lms-production.png)

## 🗄️ Data Architecture (17 Prisma Models)

- **Identity & Academics**: `User`, `Students`, `Employees`, `Sessions`, `StudentClass`, `Subject`, `ClassSubject`, `Grades`
- **Finance & Payroll**: `Fees`, `FeeStudentClass`, `SalaryAssignment`, `SalaryIncrement`
- **Events & Scheduling**: `Event`, `Tag`, `EventTag`, `Attendee`, `Reminder`

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| Framework | Next.js, React, TypeScript |
| API & ORM | tRPC, Prisma ORM, PostgreSQL |
| UI Components | Tailwind CSS, Radix UI primitives |
| Storage & Infra | `@google-cloud/storage`, Docker (`dockerfile`) |

## 🚀 Getting Started

```bash
git clone https://github.com/H410M-H/msns-auth.git
cd msns-auth
npm ci
cp .env.example .env    # Configure DATABASE_URL
./start-database.sh
npx prisma db push
npm run dev
```
