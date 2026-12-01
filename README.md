<div align="center">

<img src="assets/icon.png" alt="School Management App logo" width="120">

# 🏫 School Management App

### Scores, classes, report cards and promotions, all from your phone 📱

![Expo](https://img.shields.io/badge/Expo-SDK_56-000020?style=for-the-badge&logo=expo)
![React Native](https://img.shields.io/badge/React_Native-0.85-20232A?style=for-the-badge&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Backend-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

</div>

---

## 👋 Hey, welcome!

I'm Othniel, a teacher and a software developer. I built this app to make the boring, stressful parts of running a school's academics a lot easier: entering scores, working out grades, ranking students, printing report cards and moving students up to the next class.

Teachers enter scores for their own classes. Admins run the whole school: people, classes, subjects, terms, imports, performance and a full activity log. Everything lives on your phone, and everything is backed by a real database with proper security.

> 💡 Teacher or school admin? Jump to [Who Can Do What](#-who-can-do-what). Developer? Jump to [Getting Started](#-getting-started).

---

## 📖 What's inside

- [✨ Features](#-features)
- [🧰 Tech Stack](#-tech-stack)
- [📁 Project Structure](#-project-structure)
- [🏗️ How It Fits Together](#️-how-it-fits-together)
- [🚀 Getting Started](#-getting-started)
- [🔐 Environment Variables](#-environment-variables)
- [🗄️ Supabase Setup](#️-supabase-setup)
- [▶️ Running the App](#️-running-the-app)
- [📦 Building with EAS](#-building-with-eas)
- [👥 Who Can Do What](#-who-can-do-what)
- [🧮 How Scores and Grades Work](#-how-scores-and-grades-work)
- [📥 Bulk Import](#-bulk-import)
- [🧾 Exports](#-exports)
- [🗃️ Database Overview](#️-database-overview)
- [⏰ Keep-Alive Workflow](#-keep-alive-workflow)
- [🛡️ Security Notes](#️-security-notes)
- [🔧 Troubleshooting](#-troubleshooting)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## ✨ Features

### 👩🏽‍🏫 For Teachers
- 🏠 **Dashboard**: see how far along you are with score entry
- 📚 **My Classes**: the classes and subjects assigned to you
- ✍️ **Score entry**: Classwork, Groupwork, Project, Test and Exam, each in its own tab. Edits stay as a local draft until you hit save
- 🏆 **Rankings**: see how students are doing in each subject
- 🎓 **My Class** (for class teachers): your students and their positions
- ⬆️ **Promote students**: move students to the next class, and undo it if you slip
- 🧾 **Exports**: Excel score sheets, class broadsheets and PDF report cards
- ⚙️ **Settings**: edit your profile, change your password, switch between light and dark mode 🌗

### 🛠️ For Admins
- 📊 **School dashboard**: totals for students, teachers, classes and subjects, the current year and term, top and lowest classes, the top teacher, and who has finished entering scores
- 🏫 **Classes**: create classes, assign class teachers, see students and subject performance
- 🧑🏾‍🤝‍🧑🏽 **People**: add, edit and deactivate students and teachers, search students, and open full student profiles (scores by subject and term, plus class history)
- 🔑 **Teacher management**: send password resets and deactivate or reactivate teacher accounts
- 🔗 **Assignments**: link a teacher to a subject and class for an academic year
- 📈 **Performance**: school-wide student rankings and subject performance
- 📅 **Academic years and terms**: set the active year and term, archive old years, and open or close score entry
- 📘 **Subjects**: add and edit them
- 📥 **Bulk import**: bring in classes, students, teachers and assignments from Excel or CSV
- 🕵🏽 **Activity log**: see what's been happening across the school

### 🔑 For Everyone
- Email and password login, and your session is remembered
- Password recovery with a verification code
- Teachers invited by email set their own password the first time
- Light and dark themes
- A nice animated splash screen ✨

---

## 🧰 Tech Stack

| 🧩 Area | 🛠️ What I used |
| --- | --- |
| 📱 App | React Native 0.85, React 19, Expo SDK 56, TypeScript |
| 🧭 Navigation | React Navigation (bottom tabs and native stack) |
| 🧠 State | Zustand |
| 📝 Forms and validation | React Hook Form and Zod |
| 💾 Session storage | Async Storage |
| 🎨 UI | React Native Paper, `@gorhom/bottom-sheet`, `react-native-chart-kit`, `react-native-svg`, Reanimated |
| ☁️ Backend | Supabase (Postgres, Auth, Row Level Security, Edge Functions) |
| 📤 Import and export | `xlsx-js-style`, `expo-document-picker`, `expo-file-system`, `expo-print`, `expo-sharing` |
| 🏗️ Builds | EAS Build |

---

## 📁 Project Structure

```
school-management-app/
├── App.tsx                     # App entry: providers, splash, navigation
├── index.ts                    # Expo root registration
├── app.config.ts               # Expo config (reads env vars)
├── app.json
├── eas.json                    # EAS build profiles
├── assets/                     # Icons and splash images
├── src/
│   ├── components/             # UI by feature: admin, assessment, auth, classes,
│   │                           #   common, dashboard, exports, rankings, splash
│   ├── config/env.ts           # Reads Supabase settings from Expo config
│   ├── constants/              # Assessment tabs and score limits
│   ├── hooks/                  # useTheme, useAssessmentEntry, useRecoveryRouter
│   ├── lib/                    # Supabase client and theme
│   ├── navigation/             # Root, auth, tab, admin and settings navigators
│   ├── screens/                # admin, assessments, auth, classes, dashboard,
│   │                           #   exports, promotion, rankings, settings
│   ├── services/               # Auth listener and export services
│   │                           #   (Excel, broadsheet, report cards)
│   ├── store/                  # Zustand stores
│   ├── types/                  # TypeScript types
│   └── utils/                  # Excel import, validators, toast, avatar helpers
├── supabase/
│   ├── functions/
│   │   ├── admin-create-teacher/   # Invites teachers by email (bulk)
│   │   └── admin-manage-teacher/   # Admin-only teacher management
│   └── migrations/             # Database schema, functions and policies
└── .github/workflows/
    └── keep-alive.yml          # Scheduled Supabase ping
```

---

## 🏗️ How It Fits Together

- `App.tsx` sets up the auth session, navigation, splash screen and toast notifications.
- `src/navigation/` holds the auth flow, bottom tabs and the nested stacks. What a user sees depends on their `role` after signing in.
- `src/store/` has a Zustand store per area: auth, dashboards, assessments, admin, rankings, settings and promotions.
- `src/lib/supabase.ts` creates the Supabase client and keeps the session saved with Async Storage.
- `src/services/exports/` holds the Excel and report card logic.
- Score edits live in a local draft until the teacher saves. Saving upserts by **teacher assignment + student + term**.
- Most dashboards and rankings are powered by database views and RPC functions, so the heavy lifting happens in Postgres and not on the phone.

---

## 🚀 Getting Started

### ✅ Before you begin

- [Node.js](https://nodejs.org/) (LTS) and npm
- A [Supabase](https://supabase.com/) project (the free tier works fine)
- The [Supabase CLI](https://supabase.com/docs/guides/cli) for migrations and Edge Functions
- Android Studio and/or Xcode for native builds, or an [EAS](https://expo.dev/eas) account (iOS builds on your own machine need macOS and Xcode)

### 💻 Install

```bash
git clone https://github.com/Cyclonekillzyt/school-management-app.git
cd school-management-app
npm install
```

---

## 🔐 Environment Variables

Create a `.env` file in the project root. It's git-ignored, so it won't be pushed:

```env
EXPO_PUBLIC_SUPABASE_URL=https://your-project-ref.supabase.co
EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your-supabase-publishable-key
```

`app.config.ts` reads these and `src/config/env.ts` passes them to the app. Restart the Expo dev server after changing them.

> ⚠️ **Important:** only use the **publishable** key in the app. Never put your service role key in the app or in `.env`.

---

## 🗄️ Supabase Setup

**1️⃣ Link your project**
```bash
supabase login
supabase link --project-ref <your-project-ref>
```

**2️⃣ Apply the database schema** (tables, views, functions, triggers and security policies)
```bash
supabase db push
```
> 🛑 Starting from a fresh project is best. If your project already has tables, back up first and review what the migrations will change.

**3️⃣ Deploy the Edge Functions**
```bash
supabase functions deploy admin-create-teacher
supabase functions deploy admin-manage-teacher
```
- `admin-create-teacher` invites teachers by email and creates their profiles.
- `admin-manage-teacher` lets an admin send a password reset or deactivate and reactivate a teacher.

Supabase gives these functions the keys they need automatically. Both check that the caller is an admin before doing anything. 🔒

**4️⃣ Set up Auth emails**
Make sure your email templates and redirect settings are set, so teacher invites and password-reset codes actually reach people. 📧

**5️⃣ Create the first admin** 👑
Sign up a user (or create one in the Supabase dashboard), then set `role = 'admin'` on that user's row in the `profiles` table. Log in with that account and you can add everything else from inside the app.

**6️⃣ Set up the school year** 📅
In the Admin Panel, create an academic year and make it active. Then create your terms, set the current one and keep it **open**. Teachers can only enter scores while the term is open, and the database enforces that.

---

## ▶️ Running the App

| 💻 Command | 🎯 What it does |
| --- | --- |
| `npm start` | Start the Expo dev server |
| `npm run android` | Build and run on Android |
| `npm run ios` | Build and run on iOS |
| `npm run web` | Run in the browser |

The project uses a development client, so run `npm run android` or `npm run ios` once to build it. After that, `npm start` is all you need day to day. Expo Go won't be enough for this project.

---

## 📦 Building with EAS

| 🏷️ Profile | 🎯 Purpose |
| --- | --- |
| `development` | Development client, internal distribution |
| `preview` | Internal test build to share with testers |
| `production` | Release build (Android as an APK, version auto-incremented) |

```bash
npm install -g eas-cli
eas login
eas build --profile preview --platform android
eas build --profile production --platform android
```

Add `EXPO_PUBLIC_SUPABASE_URL` and `EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY` to your EAS environment variables or secrets so cloud builds can use them. For iOS you'll also need Apple signing credentials.

📱 App ID (iOS and Android): `com.cycloneking.schoolmanagementapp`

---

## 👥 Who Can Do What

| 🎭 Role | 🔓 Access |
| --- | --- |
| 👑 **Admin** | Everything: people, classes, subjects, assignments, academic years and terms, bulk import, school-wide performance and the activity log |
| 👩🏽‍🏫 **Teacher** (any non-admin user) | Dashboard, assigned classes, score entry, rankings, exports, plus promotion and class tools for classes they manage |

The `role` in the `profiles` table decides which screens a user sees. These rules are also enforced in the database with Row Level Security and admin-checked functions, so they don't depend on the UI alone. 🛡️

---

## 🧮 How Scores and Grades Work

Every student gets five scores per subject, per term:

| 📝 Component | 🎯 Max |
| --- | --- |
| Classwork | 30 |
| Groupwork | 20 |
| Project work | 20 |
| Test | 30 |
| Exam | 100 |

**Grand total (out of 100)** = (Classwork + Groupwork + Project + Test) ÷ 2 + Exam ÷ 2

So it's **50% continuous assessment** and **50% exam**. ⚖️ The grand total, grade and remark are calculated in the database (`student_result_view`), so every screen and export shows the same result.

| 🏅 Grand total | Grade | Remark |
| --- | --- | --- |
| 80 and above | **1** | 🌟 Highest |
| 75 to 79 | **2** | Higher |
| 70 to 74 | **3** | High |
| 60 to 69 | **4** | High Average |
| 55 to 59 | **5** | Average |
| 50 to 54 | **6** | Low Average |
| 40 to 49 | **7** | Low |
| 35 to 39 | **8** | Lower |
| Below 35 | **9** | Lowest |

Rankings and class positions are worked out from these results automatically. 🏆

---

## 📥 Bulk Import

Admins can import `.xlsx`, `.xls` or `.csv` files from **Settings → Admin Panel → Bulk Import**. The app can download a ready-made template for each type, which saves a lot of typing. The first sheet is read, and the first row must hold these headers:

| 📋 Import | ✅ Required columns | ➕ Optional columns |
| --- | --- | --- |
| 🏫 Classes | `Name` | `Class Teacher Email` |
| 🎒 Students | `Name`, `Class` | |
| 👩🏽‍🏫 Teachers | `Name`, `Email` | `Gender` |
| 🔗 Assignments | `Teacher Email`, `Subject`, `Class` | `Academic Year` |

When the import finishes, the app tells you how many rows worked and which ones failed, with the reason. Imported teachers get an email invite and choose their own password. 📧

> 🧪 Try a small test file first before importing a whole school.

---

## 🧾 Exports

| 📤 Export | 📄 Format |
| --- | --- |
| Assessment score sheet | Excel workbook |
| Class broadsheet | Excel workbook with students, subject scores and averages |
| Student report card | PDF, shared through your phone's share sheet |

⚠️ Exports contain student names and academic records. Only share them with people who are allowed to see them.

---

## 🗃️ Database Overview

| 🗂️ Table | 📌 What it holds |
| --- | --- |
| `profiles` | Users (admins and teachers): name, email, role, gender |
| `classes` | Classes, each with an optional class teacher |
| `students` | Students and their class, with an active flag |
| `subjects` | Subjects taught in the school |
| `teacher_assignments` | Teacher + subject + class + academic year |
| `scores` | Per-student, per-assignment, per-term scores |
| `academic_years` | Academic years (current and archived flags) |
| `terms` | Terms (current and open flags) |
| `activity_log` | A trail of what admins and teachers have done |

On top of the tables there are:
- 📊 Views and RPC functions behind the dashboards, rankings, broadsheets, promotions and student profiles
- 🛑 Triggers that validate scores, block entry when a term is closed and write to the activity log
- 🔒 Row Level Security turned on for the tables

The full definitions are in `supabase/migrations/`, and they are the source of truth.

---

## ⏰ Keep-Alive Workflow

Free-tier Supabase projects can pause when nobody uses them for a while. To stop that, `.github/workflows/keep-alive.yml` pings the Supabase REST API three times a day (06:00, 12:00 and 18:00 UTC). You can also run it by hand from the **Actions** tab.

Add these repository secrets under **Settings → Secrets and variables → Actions**:

- `EXPO_PUBLIC_SUPABASE_URL`
- `EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY`

---

## 🛡️ Security Notes

This app handles student records and teacher accounts, so please take security seriously before using it with a real school.

1. 🧪 Test the Row Level Security policies with both a teacher account and an admin account. Having policies in the code is a good start, but it doesn't prove a live project is locked down.
2. 👀 Check that teachers can only see the classes and students they're meant to.
3. 🔑 Keep the Supabase **service role key** out of the app, out of `.env` and out of Git. It belongs only in trusted server-side places like Edge Function secrets.
4. 📧 Review your Supabase Auth settings for invites and password recovery.
5. 📁 Protect exported spreadsheets and PDFs.
6. 🙅🏽 Don't use real student data for development or testing.

---

## 🔧 Troubleshooting

**The app can't connect to Supabase**
- Check that `.env` is in the project root and both variables are set correctly
- Restart Expo after editing `.env`
- Make sure the migrations have been applied

**A teacher or admin sees no classes or records**
- Check that the user has a row in `profiles` with the right `role`
- Check that the teacher has an assignment for the class, subject and academic year
- Check that an academic year and term are set as current

**Teachers can't save scores**
- The current term is probably closed. Open it in the Admin Panel

**An admin action fails**
- Confirm the account has `role = 'admin'` in `profiles`
- Confirm both Edge Functions are deployed
- Check the Edge Function logs and database logs in the Supabase dashboard

**Teacher invite or reset emails never arrive**
- Review your Supabase Auth email templates and redirect settings

**Native build problems**
- Run `npm install` after pulling changes
- Rebuild the development client after native dependency changes
- Make sure your Node.js version works with Expo SDK 56

---

## 🤝 Contributing

Found a bug or have an idea? Open an issue, I'd love to hear it. Pull requests are welcome too:

1. Fork the repo and create a feature branch
2. Keep changes focused and test the workflow you touched
3. Put database changes in **new** migration files in `supabase/migrations/`
4. Never commit `.env` files, service role keys, signing keys or real student data
5. Open a pull request that explains the change and any setup steps it needs

---

## 📄 License

Released under the MIT License. See [LICENSE](LICENSE) for the details.

---

<div align="center">

### 💚 Thanks for checking out my project!

**Built by Othniel** · [@Cyclonekillzyt](https://github.com/Cyclonekillzyt)

⭐ If this helped you, give the repo a star!

</div>
