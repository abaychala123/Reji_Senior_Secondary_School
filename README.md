# SchoolHub — Secondary School Management System (HTML/CSS/JavaScript + Supabase)

This is a static frontend. Supabase provides online authentication and PostgreSQL data storage. There is no Java, PHP, Node backend, or MySQL server in this version.

## Files
- `index.html` — website shell and login/signup screen
- `assets/style.css` — responsive styles
- `assets/app.js` — vanilla JavaScript, authentication, dashboard, and CRUD pages for all modules
- `assets/config.js` — your Supabase project URL and public anon/publishable key
- `supabase_setup.sql` — database tables, constraints, auth profile trigger, and Row Level Security policies

## Setup Supabase
1. Create or open your project at https://supabase.com/dashboard.
2. Open **SQL Editor** → **New query**.
3. Open `supabase_setup.sql`, copy all its contents, paste into the SQL editor, and click **Run**.
4. In Supabase open **Project Settings → API** (or **Connect**) and copy the **Project URL** and the **public anon/publishable key**. Do not copy the `service_role` or secret key.
5. Open `assets/config.js` and replace the two placeholder values:
   ```js
   window.SUPABASE_CONFIG = {
     url: "https://YOUR_PROJECT_ID.supabase.co",
     anonKey: "YOUR_PUBLIC_ANON_OR_PUBLISHABLE_KEY"
   };
   ```
6. Save the file.

## Create and authorize the first administrator
1. Run the website locally (see below) or publish it, then choose **Create a new account** and register with your email/password.
2. If email confirmation is enabled in Supabase, confirm the email before signing in.
3. Supabase Dashboard → **Authentication → Users**. Open the account you just created and copy its user UUID.
4. Supabase **SQL Editor** run this, replacing the UUID:
   ```sql
   update public.profiles
   set role = 'administrator', active = true
   where id = 'PASTE_AUTH_USER_UUID_HERE';
   ```
5. Sign in again. The administrator can use the management modules. New accounts are assigned `pending` by default; this is intentional so a public signup cannot grant itself school access.

## Run on your computer
- For a quick test, use VS Code with the Live Server extension and open `index.html` through Live Server.
- Or use Python's simple static server if installed: open a terminal in this folder and run `python -m http.server 8000`, then visit `http://localhost:8000`.
- Do not simply double-click the file if your browser blocks ES module imports from `file://`.

## Publish with GitHub Pages
1. Upload the complete contents of this folder to the root of a GitHub repository: `index.html`, `assets/` and `supabase_setup.sql` (the SQL file is for setup, not executed by Pages).
2. GitHub repository → **Settings → Pages** → deploy from `main` and `/ (root)` → Save.
3. Wait for the Pages deployment, then open the URL shown in Settings → Pages.

## Modules included
Dashboard; Students; Parents & Guardians; Teachers; Classes & Sections; Sections; Academic Years; Terms; Enrollments; Student-Parent links; Subjects; Teacher Assignments; Attendance; Exams & Assessments; Marks; Grading Scales; Report Cards; Fees; Payments; Announcements; Audit Logs table.

The UI provides add, list/search, edit, and delete for the modules shown in its navigation. Student–Parent Links and Audit Logs are also available as navigation pages.

## Important notes
- All management data is restricted by Row Level Security to authenticated active `administrator`, `principal`, or `registrar` accounts. Change policies carefully if you need teachers, students, or parents to have different access. Never disable RLS on real student records.
- Foreign-key fields in the generic forms ask for the related record's UUID. Copy the UUID from that record/table. A future enhancement can replace UUID text boxes with linked dropdowns.
- This is a student project starter, not a fully audited production SIS. Before using real student data, add tailored role permissions, validated workflows, audit logging triggers, secure backups, privacy notices, and test RLS policies. Keep student data private.
- Never publish a Supabase `service_role`/secret key in HTML or JavaScript.
