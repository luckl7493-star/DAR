# DAR — Daily Activities Reporting (Wazirabad)

Single-file web app. Open `index.html` in a browser (or host it on GitHub Pages).

## Login
- Admin ID: `1000`  (password is set in the file; change it from Change Password after login)
- Admin can create user IDs (ID + name + password) and reset passwords from the Admin panel.

## Uploads
- R331 (Booking), R333 (Sale), KPI and R369 (All PJP) are uploaded from their pages.
- Nothing is shown for a report until its file is uploaded. Uploads are saved in the browser.

## GitHub Pages
1. Create a repository, upload these files.
2. Settings > Pages > Source: `main` branch, `/ (root)`.
3. Open the Pages URL.

Note: user IDs and uploaded data are stored in each browser (localStorage), not on a server.
