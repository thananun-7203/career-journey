# Online Movie Store — Database System Project

**Course:** CPE241 — Database System (KMUTT)  
**Academic Year:** Semester 2 / 2569 (2026)  
**Team Size:** 9 members  
**Tech Stack:** PostgreSQL (3NF, B-Tree Indexes, `COUNT ... FILTER`, `DATE_TRUNC`), `bcrypt`, EasySlip API, Web Platform (User & Admin Portals)

---

## My Role

- **System Tester & QA Contributor**
- Tested end-to-end User and Admin workflows across authentication, movie discovery, shopping cart, QR/slip checkout, library/playlist management, reviews, and reporting
- Identified, documented, and reported functional defects, edge cases, and database/UI issues to the development team for remediation
- *(Note: Database schema design, backend/frontend implementation, and query optimization were developed collaboratively by teammates)*

---

## Overview

Online Movie Store is a web platform connecting movie studios/publishers with customers to purchase, organize, and review digital movies. The system provides separate **User** and **Admin** portals backed by a 3NF-normalized **PostgreSQL** database with automated payment slip verification via **EasySlip API**.

### Key Platform Capabilities
- **User Portal:** Account registration/login (`bcrypt` password hashing), movie catalog browsing & genre search, shopping cart, QR payment with slip upload, My Library, custom Playlists, verified-buyer Reviews, and Review Reporting.
- **Admin Portal:** Analytics Dashboard, Movie / Actor / Author / User / Review / Payment management, and Business System Reports (Revenue Trend, Top Movies, PDF/Excel export).

---

## Database & System Architecture (Team Work)

### 1. ER Diagram & 3NF Relational Schema
The database consists of 17 normalized tables in **Third Normal Form (3NF)** covering `user`, `admin`, `movies`, `genre`, `actor`, `author`, `movie_genre`, `movie_actor`, `movie_author`, `cart`, `cart_movies`, `payment`, `transfer_slip`, `library`, `playlist`, `playlist_movie`, `review`, and `report_review`.

![ER Diagram](images/er_diagram.png)

![Relational Schema](images/relational_schema.png)

### 2. Payment Verification & Fault Tolerance
- Integrated **EasySlip API** to validate real bank transfer slips, verify payment amounts, and prevent duplicate slip reuse (`transfer_slip`).
- Designed graceful degradation: if the external bank verification API is unavailable, payments automatically transition to `Pending` so admins can manually verify and approve transactions without crashing checkout.

### 3. Database Constraints & Query Optimization
- **Atomic Uniqueness & Indexing:** Added unique B-Tree indexes (`admins_email_key`, `users_email_key`, `users_telephone_key`, `review_one_per_user_movie`) to eliminate full table scans (`O(n) → O(log n)`) and prevent duplicate registrations/reviews under concurrent requests.
- **Query Performance:** Used specific `SELECT` lists, resolved N+1 queries when joining movies with genres/actors, replaced multi-pass subqueries with single-scan `COUNT(...) FILTER (WHERE ...)`, and executed dashboard statistic queries concurrently via `Promise.all`.

---

## System UI & Testing Scope

| Admin Dashboard | User Movie Discovery |
|---|---|
| ![Admin Dashboard](images/admin_dashboard.png) | ![User Discover](images/user_discover.png) |

![QR Checkout & Slip Upload](images/checkout_slip.png)

<!-- Visual Placeholder: Add test case summary screenshot or bug-tracking table image here if desired -->

---

## Key Takeaways

- Testing across both User and Admin roles highlighted how critical database-level constraints (unique phone numbers, one review per user per movie, duplicate slip checks) are compared to relying solely on UI validation.
- Clear defect reproduction steps help developers isolate whether an issue originates in frontend state, API error handling, or SQL query logic.

---

## Links

- **Source Repository:** Private / Not publicly hosted
- **Demo Video:** `[Insert Demo Video URL if available]`

---

→ [Back to Projects](../../projects.md) · [Back to Main README](../../README.md)
