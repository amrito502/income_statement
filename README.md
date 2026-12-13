# MyMoney — Personal Income & Expense Tracker

A static JavaScript app using IndexedDB. No backend, PHP, MySQL, or build step required.

## Run locally
Open `index.html` in a modern browser, or use VS Code Live Server.

## Deploy to Vercel
1. Extract this ZIP.
2. Put `index.html` in the root of a GitHub repository.
3. Import the repository in Vercel.
4. Framework Preset: Other.
5. Build Command: leave empty.
6. Output Directory: `.` (or leave default if Vercel detects the static site).
7. Deploy.

You can also use Vercel CLI from this folder: `vercel`.

## Features
- Local register/login
- IndexedDB user and transaction storage
- Income and expense create/edit/delete
- Dashboard totals and last 7 days
- Monthly report and category breakdown
- JSON export and import backup
- Responsive layout

## Important limitations
- This is a local, single-browser app. It does not sync between devices or browsers.
- Clearing browser site data can delete your records. Export backups regularly.
- The login is a convenience gate, not production-grade security. Data is not encrypted at rest, and anyone with access to the browser profile/devtools may access it.
- Do not use this for sensitive financial or banking information.
- SHA-256 is used to avoid storing the raw password, but a production multi-user app should use server-side authentication and a proper password-hashing algorithm such as Argon2id or bcrypt.
