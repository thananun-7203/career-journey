# TTworkshop — University Workshop Registration & Attendance System

**Course:** CPE334 — Software Engineering (KMUTT)  
**Period:** November – December 2026  
**Team Size:** 2 members (Collaborative Spec-Driven Development & Peer Review)  
**Tech Stack:** TypeScript, React 19, Vite, Node.js, Express 5, PostgreSQL, Vitest, Supertest, React Testing Library, Playwright, Python, Docker, GitHub Actions, Google Cloud Run  
**Source Code:** [github.com/cottonlnwza/TTworkshop](https://github.com/cottonlnwza/TTworkshop)

---

## My Role

- **Full-Stack Developer & Release / Peer Reviewer** (124+ commits under [`thananun-7203`](https://github.com/thananun-7203))
- Implemented core end-to-end feature slices across PostgreSQL, Express API, and React UI (`F-02` through `F-09`) using Test-Driven Development (TDD: RED → GREEN)
- Enforced database concurrency safety using PostgreSQL `FOR UPDATE` row locking, advisory locks, and partial unique indexes
- Conducted independent peer code reviews, enabled CI quality gates, and managed reviewed sprint releases to `main`

---

## Overview

TTworkshop is a full-stack University Workshop Registration and Attendance Management System engineered across three sprints using **Spec-Driven Development** (SRS, SDS, API contracts, and a 39-requirement traceability matrix), **TDD**, and **independent peer PR reviews**.

The platform serves two authenticated roles:
- **Organizers:** Draft, edit, publish, close/reopen workshops, manage registration deadlines, filter rosters, check in attendees, and review attendance summaries.
- **Participants:** Discover published workshops with bounded search/filtering, register with atomic seat-capacity and schedule-conflict protection, cancel/re-register, and track personal registration status.

<!-- Visual Placeholder: Insert live app screenshot or demo GIF here -->
<!-- Example: ![TTworkshop Demo](images/ttworkshop_demo.gif) -->

---

## Engineering Highlights & Implemented Features

### 1. System Architecture
```text
Browser (React 19 + Vite, TypeScript)
  └── REST API (/api/v1/* — Express 5, Session Auth & Role Guards)
        └── PostgreSQL (Migrations 001–005)
              ├── Row-level FOR UPDATE locks (atomic capacity & edits)
              ├── Advisory locks (cross-workshop schedule conflict guard)
              └── Partial unique indexes (one ACTIVE registration per user/workshop)
```

### 2. Feature Slices Built (`F-02` – `F-09`)
- **`F-02` Workshop Draft & Publish:** Organizer draft creation, owner-scoped listing/editing, and transaction-safe `DRAFT → PUBLISHED` publishing with server-side validation.
- **`F-03` Discovery, Capacity-Safe Registration & Schedule Conflict Guard (`BR-05b`):** Published-only discovery, serialized concurrent registrations, and PostgreSQL advisory lock checks preventing overlapping `ACTIVE` workshop schedules while preserving microsecond `TIMESTAMPTZ` precision and allowing adjacent time slots.
- **`F-04` Registration Views & Pagination:** Participant and Organizer registration views with deterministic pagination.
- **`F-05` Cancellation & Re-registration:** Safe registration cancellation (`cancelled_at` tracking) and clean re-registration flow.
- **`F-06` Manual Closure, Reopen & Deadline Management:** Database migration `005`, manual registration closure/reopening, and deadline enforcement (`409 REGISTRATION_CLOSED`).
- **`F-07` Published Workshop Editing & Atomic Capacity Guard:** Lifecycle-aware `PATCH` updates with `FOR UPDATE` locking, preventing capacity reductions below active registrations (`409 CAPACITY_BELOW_ACTIVE`) and locking started/ended schedules.
- **`F-08` Event Check-In:** Organizer check-in API, roster/participant UI updates, and `checked_in_at` DTO synchronization.
- **`F-09` Bounded Filtering & Attendance Reporting:** Keyword, availability, and date filters for participants; status/attendance filters and owner-only PostgreSQL attendance summaries for organizers.

### 3. Testing, CI/CD & Cloud Deployment
- **Automated Verification:** **246/246** Vitest tests (unit, Express/PostgreSQL integration, React Testing Library UI, and Playwright Chromium E2E) plus **41/41** Python smoke/release verification tests across all 39 traced requirements (15 FR, 17 BR, 7 NFR).
- **CI/CD & Runtime:** Containerized with Docker & Docker Compose, validated via GitHub Actions CI quality gates, and deployed on Google Cloud Run.

---

## Key Takeaways

- Enforcing invariants such as seat limits and schedule conflicts at the PostgreSQL transaction/lock layer eliminates race conditions that application-level checks miss.
- Writing failing TDD tests and explicit API contracts before coding makes peer code reviews faster and catches regressions across multi-sprint iterations.
- Combining unit, integration, browser E2E, and security/role-authorization tests provides high confidence before merging releases to `main`.

---

## Links

- **Source Repository:** [github.com/cottonlnwza/TTworkshop](https://github.com/cottonlnwza/TTworkshop)
- **Demo Video:** `[Insert Demo Video URL if available]`

---

→ [Back to Projects](../../projects.md) · [Back to Main README](../../README.md)
