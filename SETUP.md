# Menu Resipi: setup and deploy

## 1. Firebase (once)
1. Firebase console > project `recipe-24b58`.
2. Build > Firestore Database > Create database (production mode, pick a region).
3. Build > Authentication > Sign-in method > enable **Google**.
4. Authentication > Settings > Authorized domains > add `YOUR-GITHUB-USERNAME.github.io`.
5. Firestore > Rules > paste the contents of `firestore.rules`, change the emails to the allowed Google accounts, then Publish.

## 2. GitHub Pages
1. Create a public repo, for example `menu-resipi`.
2. Upload all files in this folder (`index.html`, `manifest.json`, `sw.js`, `logo.jpg`, `icon-192.png`, `icon-512.png`).
3. Repo > Settings > Pages > Source: Deploy from a branch > `main` / `(root)`.
4. Open `https://YOUR-GITHUB-USERNAME.github.io/menu-resipi/`.

## 3. Install on phone
- Android (Chrome): menu > **Install app** (or **Add to Home screen**).
- iPhone (Safari): Share > **Add to Home Screen**.

## Notes
- Data saved in the claude.ai version does not move automatically. Re-add those recipes here, or ask for a migration.
- Language: press the **English** / **Bahasa Melayu** button in the top bar. Choice is remembered on that device.
