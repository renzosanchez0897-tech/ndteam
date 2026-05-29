
#NDteam

> A full-stack coaching platform for bodybuilding coaches to manage clients, prescribe training and nutrition, track daily biofeedback, and communicate in real-time.

---

## 📸 Overview

NDteam is an all-in-one platform inspired by **Kahunas**, built specifically for bodybuilding and physique coaches. It centralizes everything a coach needs — workout programming, diet plans, supplement tracking, daily client check-ins, progress photos, cardio adherence, real-time chat, and screen recordings — in a single, role-aware web application.

---

## ✨ Features

### 🏋️ For Coaches
- **Client Management** — View all clients at a glance with status indicators (logged today, check-in due, payment pending)
- **Workout Plan Builder** — Drag-and-drop weekly plan builder with exercise videos per day
- **Diet Plan Builder** — Assign daily calorie and macro targets with full meal breakdowns
- **Supplement Plans** — Build daily supplement schedules with dosage and timing
- **Custom Check-in Forms** — Create weekly check-in forms per client with custom questions
- **Exercise Video Library** — Upload and organize exercise videos by muscle group and difficulty
- **Screen Recorder (Loom-style)** — Record screen + webcam overlay, then share directly with clients
- **Billing & Packages** — Track coaching packages, payment status, and weeks remaining
- **Revenue Dashboard** — Overview of active clients, total revenue, and pending payments

### 📊 Client Performance Tracking
- **Body Metrics** — Daily weight logs with auto-calculated weekly averages
- **Start vs. Current Weight** — Key transformation metrics always visible at a glance
- **Biofeedback Logs** — Daily tracking of Sleep Quality, Mood, Stress, Anxiety, Readiness, Hunger, and Motivation (all scored 0–10)
- **Granular Cardio Tracking** — Log cardio type + exact duration side-by-side per day
- **Prescribed vs. Actual Cardio** — Color-coded deviation indicators (✅ on target / ⚠️ slight deviation / ❌ missed)
- **Step Counter** — Daily steps with 7-day rolling average for NEAT monitoring
- **Cardio + Steps Combined View** — Dual-row grid to analyze total daily energy expenditure
- **Smart Correlation Alerts** — Auto-generated insights (fatigue accumulation, water weight drops, high output days, low activity flags)
- **Weekly Auto-Summaries** — Auto-generated weekly report cards every Monday

### 📈 Charts & Visualizations
- Weight trend line chart (daily + 7-day rolling average overlay)
- Cardio volume bar chart with prescribed duration reference line
- Steps trend line chart (4-week view)
- Cardio + Steps dual-axis combined chart
- Weight vs. Cardio correlation chart
- Recovery heatmap (sleep, mood, stress, motivation, readiness)

### 🏃 For Clients
- **Daily Log** — Submit biofeedback, cardio, steps, and training performance each day
- **My Workout Plan** — Weekly view with embedded video player and exercise completion checkboxes
- **My Diet Plan** — Daily meals with macro tracker and compliance %
- **My Supplements** — Daily supplement checklist
- **Progress Gallery** — Upload progress photos/videos, side-by-side date comparison
- **Check-ins** — Submit weekly check-ins and view coach feedback
- **Recordings** — Watch screen recordings shared by the coach
- **Chat** — Real-time 1-on-1 messaging with coach

### 💬 Communication
- Real-time 1-on-1 chat (Supabase Realtime)
- Image and file sharing in chat (progress photos, PDFs)
- Coach can send screen recordings directly inside chat
- Unread message badges and online presence indicators

### ⌚ Wearable Integration
- Google Health Connect (Android) and Apple HealthKit (iOS)
- Auto-sync: steps, heart rate, HRV, sleep stages
- Synced data auto-populates client daily logs
- "Wearable" badge distinguishes auto-synced vs. manually entered data

---

## 🧱 Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript |
| Styling | TailwindCSS + shadcn/ui |
| Database | PostgreSQL (via Supabase) |
| Auth | Supabase Auth (email + Google OAuth) |
| File Storage | Supabase Storage |
| Real-time | Supabase Realtime |
| Screen Recording | MediaRecorder API + RecordRTC |
| Charts | Recharts |
| Validation | Zod |
| Wearables | Google Health Connect API / Apple HealthKit |

---

## 📁 Project Structure

```
/app
  /api              → All API route handlers
  /(auth)           → Login, Register pages
  /(coach)          → All coach-only pages
  /(client)         → All client-only pages
  /dashboard        → Shared role-aware dashboard
/components
  /ui               → shadcn/ui base components
  /charts           → Recharts wrappers
  /forms            → Reusable form components
  /tracker          → Biofeedback and daily log components
  /recorder         → Screen recording components
/lib
  /supabase         → Client, server, middleware helpers
  /validations      → Zod schemas
  /wearables        → Health Connect + Apple Health helpers
/hooks              → Custom React hooks
/types              → TypeScript interfaces
```

---

## 🗃️ Database Schema (Key Tables)

```
users                → id, name, email, role (coach/client), avatar_url
coach_clients        → coach_id, client_id, package_id, status
packages             → id, name, total_weeks, price, payment_status
videos               → id, title, url, muscle_group, exercise_name, uploaded_by
workout_plans        → id, coach_id, client_id, start_date, end_date
workout_days         → id, plan_id, day_of_week, exercises (JSON)
diet_plans           → id, coach_id, client_id, calories, macros, meals (JSON)
supplement_plans     → id, coach_id, client_id, supplements (JSON)
checkin_forms        → id, coach_id, client_id, scheduled_day, questions (JSON)
checkin_submissions  → id, form_id, client_id, answers (JSON), submitted_at
daily_logs           → id, client_id, date, weight_kg, sleep, mood, stress,
                       anxiety, readiness, hunger, motivation, trained_today,
                       training_performance, cardio_type, cardio_duration_min,
                       cardio_rpe, steps_count, notes
weekly_summaries     → id, client_id, week_start, avg_weight, avg_steps,
                       avg_sleep, avg_mood, avg_motivation, total_workouts
progress_photos      → id, client_id, photo_url, video_url, logged_at
screen_recordings    → id, title, url, recorded_by, shared_with, duration
messages             → id, content, sender_id, room_id, media_url
wearable_data        → id, client_id, source, steps, heart_rate, hrv, sleep_data
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- A [Supabase](https://supabase.com) account (free tier works)
- Git

### 1. Clone the repository

```bash
git clone https://github.com/your-username/ndteam.git
cd ndteam
```

### 2. Install dependencies

```bash
npm install
```

### 3. Set up environment variables

Create a `.env.local` file in the root:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
NEXTAUTH_SECRET=your_random_secret
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

### 4. Set up the database

Run the migration SQL in your Supabase SQL editor (found in `/supabase/migrations/`), or use the Supabase CLI:

```bash
npx supabase db push
```

### 5. Seed the database (optional)

Populate with a sample coach, 3 clients, plans, and 2 weeks of daily logs:

```bash
npm run seed
```

### 6. Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 🔐 Roles & Access

| Feature | Coach | Client |
|---|---|---|
| Upload exercise videos | ✅ | ❌ |
| Build workout/diet/supplement plans | ✅ | ❌ |
| View all client dashboards | ✅ | ❌ |
| Record screen + share with clients | ✅ | ❌ |
| Manage billing & packages | ✅ | ❌ |
| Submit daily biofeedback logs | ❌ | ✅ |
| View assigned plans | ❌ | ✅ |
| Upload progress photos/videos | ❌ | ✅ |
| Submit weekly check-ins | ❌ | ✅ |
| Watch coach screen recordings | ❌ | ✅ |
| Real-time chat | ✅ | ✅ |
| Connect wearable | ❌ | ✅ |

---

## 📱 Wearable Setup

### Android — Google Health Connect
1. Install [Health Connect](https://play.google.com/store/apps/details?id=com.google.android.apps.healthdata) on your device
2. Go to **My Profile → Connect Wearable → Android / Health Connect**
3. Authorize NDteam to read steps, heart rate, HRV, and sleep data
4. Data will auto-sync daily and populate your logs

### iOS — Apple HealthKit
1. Go to **My Profile → Connect Wearable → iOS / Apple Health**
2. Approve the HealthKit permissions prompt
3. Data will auto-sync daily and populate your logs

---

## 🛠️ Scripts

```bash
npm run dev        # Start development server
npm run build      # Build for production
npm run start      # Start production server
npm run lint       # Run ESLint
npm run seed       # Seed database with sample data
npm run typecheck  # Run TypeScript type checking
```

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m 'Add some feature'`
4. Push to the branch: `git push origin feature/your-feature-name`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgements

- Inspired by the feature set of [Kahunas](https://kahunas.io) coaching platform
- Built with [Next.js](https://nextjs.org), [Supabase](https://supabase.com), and [shadcn/ui](https://ui.shadcn.com)

---

<p align="center">Built with ❤️ for coaches who take their clients seriously.</p>
