# BUSE PCM Student Portal

**A members' portal for a university student ministry: events, programmes, prayer, giving and leadership, in one place.**

Designed and developed by **Polite Ropafadzo Sango** for BUSE Public Campus Ministries (a Seventh-day Adventist student fellowship at Bindura University of Science Education, Zimbabwe).

🔗 **Live site:** [buse-pcm.netlify.app](https://buse-pcm.netlify.app) (members sign in; new accounts are approved by the association)

> The source code is private because it belongs to the association and runs their live system. This repository showcases the project. All names and figures in the screenshots are made up.

---

## Screenshots

| Home | Events |
|---|---|
| ![Home page with greeting, Sabbath countdown and what's new](screenshots/home.png) | ![Events with colour-coded cards and who's registered](screenshots/events.png) |

| Who's going (event details) | Programmes |
|---|---|
| ![Event details with a "Who's going" panel](screenshots/event.png) | ![Programme directory with join buttons](screenshots/programmes.png) |

| Finance: balance by fund | Leader desk |
|---|---|
| ![Treasurer's finance page with balance by fund](screenshots/finance.png) | ![A director managing their own programme from the leader desk](screenshots/leader.png) |

---

## What it does

**For members**
- Sign up, get approved by the association, and keep a profile with photo, privacy settings and graduation year.
- **Events**: register (with organisers' questions such as *"How would you like to serve?"*), see who else is going, join a **waiting list** when an event is full (and get moved in automatically when a place opens), add events to their calendar.
- **Programmes**: join ministries such as the choir, outreach or health programmes, and follow their updates and notes.
- **Prayer**: confidential or shared prayer requests; new requests are impossible to miss.
- **Subscriptions & giving**: record EcoCash or cash payments with proof, get a **receipt signed by the treasurer** once confirmed.
- **Library**: download documents, request ones that aren't there yet.
- **Contact & feedback** with "seen" and "replied" receipts; in-portal notifications and optional email.

**For leaders**, each according to their constitutional **position** (President, Treasurer, Zunde Director…)
- A **Leader desk** with only the tools their position allows.
- Directors manage **their own programmes**: events, registration questions, closing dates, spaces, waiting lists, notes and updates.
- The **Treasurer** confirms payments, issues receipts, sends reminders and keeps a **cashbook with a balance per fund** (subscriptions, donations, outreach…).
- The **Secretary** approves members, assigns positions and uploads meeting minutes.
- **Alumni** are handled automatically from the graduation year.
- A one-click **backup** to Excel for the executive.

---

## How it's built

| Part | Choice | Why |
|---|---|---|
| Frontend | Plain **HTML, CSS and JavaScript**, no framework or build step | Easy for the next student committee to maintain; loads fast on mobile data |
| Backend | **Supabase** (PostgreSQL, Auth, Storage, Edge Functions) on the free plan | No running costs for a student association |
| Security | **Row Level Security** policies and security-definer functions in Postgres | Every rule is enforced by the database, not just hidden in the browser: members see only what their role allows, confidential prayer requests stay with the prayer team, finance changes are treasurer-only |
| Files | Private storage buckets with short-lived signed links | Payment proofs, documents and photos are never public |
| Hosting | **Netlify** | Free static hosting with HTTPS |
| Automation | **GitHub Actions** | A daily job keeps the free database from pausing |
| Email | Supabase Edge Function + Gmail SMTP, triggered by database webhooks | Approval, payment and reply emails |
| Installable | Web app manifest + service worker | Members can add it to their phone's home screen |

**Highlights**
- Role- and position-based access designed from the association's constitution, with programme-level rights (a director manages only their own programmes).
- Server-first writes: the interface never claims something was saved until the database accepted it.
- Accessibility: semantic HTML, keyboard support, focus management, labelled forms, reduced-motion support.
- Privacy by design under Zimbabwe's Cyber and Data Protection Act: opt-out member directory, phone numbers shared only by choice, anonymous options for prayer and feedback.

---

© 2026 Polite Ropafadzo Sango. All rights reserved. Screenshots and this description may be viewed for portfolio purposes only; they may not be copied or reused. The portal's source code is private and not included.
