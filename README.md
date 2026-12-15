# DAR — Daily Activities Reporting (Wazirabad)

Open `index.html` in a browser, or host the folder on GitHub Pages (https) so the app can be installed.

## Logo
The DAR Group logo is built into index.html and appears at the top of the login screen. logo.png is also included as a separate copy.

## Install App
On the login screen, the **Install App** button appears when the browser allows installing (Chrome/Edge on Android, or desktop Chrome). On iPhone use Share > Add to Home Screen.

## Login
- Admin forgot password: tap 🔑 Forgot Password on the login screen. Default recovery key: DAR-RECOVER-2026. The admin can change it from the Admin panel (Admin Recovery Key).
- After 5 wrong passwords an ID is locked for 48 hours. Admin reset unlocks it at once.
- Admin can Block / Activate or Delete any user ID (the admin ID is protected).
- Admin ID: `1000` (the password is set in the file; change it after login from Change Password).
- Admin can create user IDs (ID + name + password) and reset passwords from the Admin panel.

## Uploads
R331 (Outlet Wise Sale Report), R333 (Sales Orders Dump), KPI (PJP KPI) and All PJP (R369) are uploaded from their pages. Nothing shows for a report until its file is uploaded. Uploads are saved in the browser.

## GitHub Pages
1. Create a repository and upload all files in this folder (index.html, manifest.json, sw.js, icons, logo.png, README.md).
2. Settings > Pages > Source: `main` branch, `/ (root)`.
3. Open the Pages URL on the phone and tap Install App.

Note: user IDs and uploaded data are stored in each browser, not on a server.

## KPI checkboxes
Unticked KPI columns stay unticked the next time the app is opened.

## Session
Login stays until 12:00 AM (midnight, device time). Then the app logs out automatically. Users can also log out any time with Logout.
