# RGO Connect

An online reservation and pickup system for the **Registrar / General Office (RGO)** of **STI College Lipa**. Students reserve uniforms and school supplies, choose their own pickup schedule, and claim their items with a QR code or pickup code. RGO staff manage stock, schedules, claims, and student concerns from a separate staff site.

> **Status:** school project, working prototype. See [Known limitations](#known-limitations) before using it in real operations.

---

## Contents

1. [Features](#features)
2. [How it works](#how-it-works)
3. [Tech stack](#tech-stack)
4. [Project structure](#project-structure)
5. [Setup and deployment](#setup-and-deployment)
6. [How to use it](#how-to-use-it)
7. [Roles and permissions](#roles-and-permissions)
8. [Security notes](#security-notes)
9. [Known limitations](#known-limitations)
10. [Future improvements](#future-improvements)
11. [Troubleshooting](#troubleshooting)
12. [Team](#team)

---

## Features

### For students (`/`)
- **Secure login** with the student's STI email and a 6-digit code from an authenticator app (Microsoft or Google Authenticator).
- **Browse resources** (uniforms and supplies) filtered by the student's program.
- **Size-aware stock.** Each set and size has its own stock. A size that runs out is greyed out and cannot be chosen, and low stock is shown (for example, "M · 3 left").
- **Place a reservation** with a contact number and a **pickup date and time chosen by the student**.
- **My Reservations**
  - Status tracker: *Reserved → Scheduled for pickup → Claimed*
  - **Reschedule** a pickup anytime before it is claimed
  - **Cancel** a reservation (stock is returned automatically)
  - **Report a concern** (for example, "Size is too small") and read the RGO's reply
  - **Pickup QR code** (tap to enlarge) and a short **pickup code**
  - **Clear** finished (claimed or cancelled) reservations from the list
- In-site notifications when the RGO reschedules, cancels, or replies.

### For staff (`/admin`)
- **Dashboard** with Today / This week / This month / All time views. The numbers start fresh every day.
- **Announcements** shown to all students.
- **Orders**: schedule, reschedule, mark claimed, cancel, search, filter, and export.
- **Scan to claim**: scan the student's QR with the camera, take a photo of the QR, or type the pickup code.
- **Schedule**: set the limit of pickups per time slot and close specific dates.
- **Inventory**: edit stock **per size**, add or remove resources, set restock notes.
- **Students**: register students, bulk import by CSV, show a new authenticator QR, edit emails, remove students.
- **Concerns**: read, reply to, and resolve student concerns.
- **History**: every transaction with date and time, grouped per day, with filters, search, and **CSV export**.
- **Activity log** of staff and system actions.
- **Settings**: auto-expire unclaimed reservations, staff accounts, change own password.

---

## How it works

```
 Student browser  ──┐
 (index.html)       │
                    ├──►  Supabase  (Postgres database, login, realtime, Edge Function)
 Staff browser    ──┘
 (admin/index.html)
        ▲
        └── both sites are hosted as static files on Vercel
```

- The two websites are **static HTML files** that talk directly to **Supabase**. There is no separate backend server to maintain.
- **Business rules live in the database**, not in the browser: placing a reservation checks stock per size, the pickup slot, the date, and the student's program, then reduces stock, all in one transaction. Two students cannot take the same last item.
- **Row Level Security (RLS)** controls who can see what. A student can only see their own reservations, concerns, and notifications. Staff can see everything.
- **Realtime updates** keep the staff dashboard current, with a 30-second refresh as a backup.
- **Authenticator login (TOTP)** is verified on the server by an Edge Function. The secret never reaches the browser.

---

## Tech stack

| Part | Technology |
|---|---|
| Frontend | Plain HTML, CSS, and JavaScript (single file per site) |
| Database | PostgreSQL on Supabase, with Row Level Security |
| Server logic | Postgres functions (RPC) and one Supabase Edge Function (TypeScript / Deno) |
| Login | Supabase Auth (staff: email and password; students: authenticator code via Edge Function) |
| Hosting | Vercel (from a GitHub repository) |
| Libraries | `supabase-js` (CDN), `qrcodejs` (QR generation), `jsQR` (QR fallback reader) |

---

## Project structure

Recommended repository layout:

```
rgo-connect/
├── index.html              Student site  →  https://your-site.vercel.app/
├── admin/
│   └── index.html          Staff site    →  https://your-site.vercel.app/admin
├── database/
│   ├── rgo_schema.sql      Tables, security rules, functions, starting catalog
│   └── rgo_update_1.sql    Update: students can clear finished reservations
├── supabase/
│   └── rgo-auth.ts         Edge Function (authenticator login, add/remove students and staff)
├── .vercelignore           Keeps the database and function files out of the public site
└── README.md
```

Create a `.vercelignore` file so only the two websites are published:

```
database
supabase
README.md
```

---

## Setup and deployment

You need free accounts on **Supabase**, **GitHub**, and **Vercel**.

### 1. Create the Supabase project
1. Create a new project at [supabase.com](https://supabase.com).
2. Open **SQL Editor → New query**, paste the whole of `database/rgo_schema.sql`, and press **Run**.
   - This **creates the tables and deletes any existing RGO data**. Run it once on a new project only.
   - If you are updating an existing database, run only the `rgo_update_*.sql` files instead.

### 2. Create the first admin
1. Go to **Authentication → Users → Add user → Create new user**. Enter an email and a strong password, and tick **Auto Confirm User**.
2. In **SQL Editor**, run (replace the email):

```sql
insert into public.staff (user_id, name, role)
select id, 'Admin', 'admin' from auth.users where email = 'your-email@example.com';
```

### 3. Deploy the Edge Function
1. Go to **Edge Functions → Deploy a new function → Via Editor**.
2. Name it exactly `rgo-auth` and paste the contents of `supabase/rgo-auth.ts`.
3. Deploy it, then open its settings and turn **Verify JWT off**. The function checks logins itself.
4. The function uses the project's service key automatically. If it reports a missing key, add a secret named `RGO_SECRET_KEY` in the function settings. **Never paste secret keys into the website files or into chat.**

### 4. Connect the websites to your project
In **both** `index.html` and `admin/index.html`, find these two lines near the top of the main script and replace them with your project's values (**Project Settings → API Keys**):

```js
const SB_URL = "https://YOUR-PROJECT-ID.supabase.co";
const SB_KEY = "sb_publishable_...";   // the publishable (public) key only
```

Only the **publishable key** belongs in the website. It is safe to be public because Row Level Security protects the data. The **secret key must never be used here**.

### 5. Publish
1. Create a GitHub repository and upload the files (see the layout above).
2. On [vercel.com](https://vercel.com), choose **Add New → Project**, import the repository, and press **Deploy**. No build settings are needed.
3. Open `https://your-site.vercel.app/` (students) and `https://your-site.vercel.app/admin` (staff).
4. **Use the https link.** The camera scanner does not work on plain `http://` or from a local file.

---

## How to use it

### First-time staff setup
1. Sign in at `/admin` with the admin account.
2. **Inventory → Edit sizes**: enter the real stock for every size (the starting catalog uses 10 per size as a placeholder).
3. **Schedule**: set the pickup limit per time slot and close any dates the RGO is closed.
4. **Students**: register students (or import a CSV), and let each student scan their QR with an authenticator app. **The QR is shown only once.** Use **New QR** if a student loses access.

CSV import format, one student per line:

```
School ID, Full name, Program, Year, STI email
```

### Student flow
1. Sign in with the STI email and the 6-digit authenticator code.
2. Pick a resource, set, and size, enter a contact number, choose a pickup date and time, and press **Place reservation**.
3. Show the QR (or the pickup code) and the school ID at the RGO on the chosen day.
4. If the plan changes, use **Reschedule** in **My Reservations**.

### Claiming
Staff open **Scan to claim** and scan the student's QR, or type the pickup code, then press **Mark claimed**. The student's QR also opens correctly in a phone's normal camera app: it opens the staff site on the right order if the staff member is signed in.

### Pickup slots
Default slots: 8:00 to 10:00 AM, 10:00 AM to 12:00 PM, 1:00 to 3:00 PM, and 3:00 to 5:00 PM. Sundays are always closed. The pickup limit per slot defaults to 10 and can be changed in **Schedule**.

### Auto-expire
Scheduled reservations that are not claimed within the set number of days after the pickup date (default 7) are cancelled automatically, and their stock is returned.

---

## Roles and permissions

| Action | Admin | Staff |
|---|:--:|:--:|
| View and manage reservations, schedule, claim, cancel | ✅ | ✅ |
| Scan to claim | ✅ | ✅ |
| Inventory and stock | ✅ | ✅ |
| Register and manage students | ✅ | ✅ |
| Answer concerns, view history and activity | ✅ | ✅ |
| Add or remove staff accounts | ✅ | ❌ |
| Change auto-expire setting | ✅ | ❌ |

Give each person their own account so the activity log shows who did what. To reset another staff member's password, use **Authentication → Users** in the Supabase dashboard.

---

## Security notes

- **Row Level Security** is enabled on every table. Students cannot read other students' data even if they try to call the database directly.
- Stock, slots, and reservation rules are enforced **inside the database**, so they cannot be bypassed from the browser.
- **Authenticator secrets** are stored in a table that no browser can read, and codes are verified on the server. Five wrong codes lock that student's login for 5 minutes, and a used code cannot be reused.
- The staff site at `/admin` is **reachable by anyone**, but nobody can sign in without a staff account, and the database refuses staff-only data to everyone else. Use strong passwords.
- Student and staff sessions are kept separate in the browser, so using one does not sign out the other.
- Never publish a Supabase **secret** key. Only the publishable key belongs in the website files.
- Student names, school IDs, emails, and phone numbers are personal data. Handle them according to your school's data privacy policy and the Data Privacy Act.

---

## Known limitations

- **The Email and Text buttons are manual shortcuts.** They open the staff member's own email or messaging app with a prepared message. The staff member still has to press Send, and nothing is recorded about what was actually sent. The system does **not** send SMS or email by itself.
- Supabase free projects can be **paused after a period of inactivity**. Check the current policy and open the project before an important day.
- The site loads the most recent **1,000 orders** at a time. A very busy RGO will need paging.
- The cancellation time in History comes from the activity log, which keeps the latest 500 entries.
- Staff cannot reset another staff member's password from the site (use the Supabase dashboard).
- The system needs an internet connection. Keep a printed list of scheduled pickups as a backup.
- Camera scanning depends on the device and browser. The photo option and the typed pickup code are available as fallbacks.

---

## Future improvements

- Automatic **SMS** notifications through a Philippine SMS gateway, and automatic **email** notifications, with an official sender and a record of every message.
- **Email-code login** as an extra option next to the authenticator.
- A "change size" action on a student concern, so staff can fix the size without cancelling.
- Paging for large order histories and printable daily pickup lists.
- Password reset for staff from inside the site.

---

## Troubleshooting

| Problem | What to check |
|---|---|
| Student cannot log in | The email must exactly match the registered STI email, the authenticator entry must belong to that student, and the phone's clock should be on automatic time. Use **New QR** to start over. |
| "Staff login required" or the function does not respond | Check that the Edge Function is named `rgo-auth`, is deployed, and has **Verify JWT** turned off. |
| Pages are empty or show errors after login | Check `SB_URL` and `SB_KEY` in both HTML files, and that `rgo_schema.sql` ran without errors. |
| Camera scanner does not start | Use the `https://` link and allow camera permission. Otherwise use **Take a photo of the QR** or type the pickup code. |
| "Clear" does not work for students | Run `database/rgo_update_1.sql` in the SQL Editor. |
| Staff member forgot their password | Reset it in Supabase under **Authentication → Users**. |
| Site stopped working after some time | Open the Supabase dashboard and restore the project if it was paused. |

---

## Team

- Project name: **RGO Connect**
- School: STI College Lipa
- Members: _add your names and roles here_
- Adviser: _add your adviser's name here_
