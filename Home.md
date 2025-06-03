<html>
<body>
<!--StartFragment--><html><head></head><body>

### 🧠 **DayDigest - GitHub Wiki**

---

## 🏁 Overview

**DayDigest** is a personal AI assistant built to bring **clarity, not chaos**.
It helps users summarize their day, highlight what truly mattered, and reflect — all through a calm, emotionally-centered dashboard powered by AI.

---

## 📦 Tech Stack

| Area     | Tech                      |
| -------- | ------------------------- |
| Frontend | Next.js (App Router)      |
| Backend  | Supabase (Auth & DB)      |
| Database | PostgreSQL (via Supabase) |
| Auth     | Supabase Auth             |
| AI Layer | Gemini API                |
| Styling  | Tailwind CSS              |
| Hosting  | Vercel                    |

---

## 📂 Project Structure

```
/app
  /auth
    /callback
  /dashboard
  /signin
/lib
  supabase.ts
  authHelpers.ts
/components
  Navbar.tsx
  SummaryCard.tsx
/utils
  formatter.ts
/public
  logo.svg
  icons/
/styles
  globals.css
```

---

## 🔐 Authentication Flow (Supabase)

1. **Sign in/up with Supabase Auth**
2. **User redirected to `/auth/callback`**
3. **`exchangeCodeForSession()` is called server-side**
4. **Session cookie is stored**
5. **User lands on `/dashboard`**

🔁 If not authenticated:

* Middleware redirects user to `/signin`.

✅ If authenticated:

* Middleware allows access to protected routes.

---

## 💡 Features

### ✅ Daily Digest Summary

* Collects tasks, contacts, thoughts, & events.
* Uses AI to generate a personal summary.

### 💬 Emotional Awareness

* Detects subtle emotional patterns.
* Responds with calm affirmations or feedback.

### 📋 Task + Contact Tracking

* Add what you did or who you talked to.
* Tracks the significance and summarizes it.

### 🌙 “You Did Well Today” Mode

* Gives a gentle, reflective report of your day.
* Not just data — *a feeling*.

---



## 🧩 Middleware Logic

> (`middleware.ts`)

```ts
- Create server client with cookies
- If not authenticated and accessing `/dashboard`, redirect to `/signin`
- If authenticated and accessing `/signin`, redirect to `/dashboard`
- Auth callback handled with session exchange
```

---

## 💻 Local Setup

1. Clone the repo
2. Add `.env.local`

```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
```

3. Install dependencies

```bash
npm install
```

4. Run dev server

```bash
npm run dev
```

---

## 📈 What's Coming Next?

* [ ] Social Sharing of Daily Digest
* [ ] Push Notifications

* [ ] Journal History Page
* [ ] Mood Tracking Chart

---

## 🙌 Credits

* Built by Me
---

