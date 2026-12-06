# Menu Resipi: setup and deploy

## Access
- Admin: `za.system.147@gmail.com` (signs in with Google, approves users).
- Anyone else who signs in gets a request. The admin approves or rejects it on the list screen.

## 1. Firebase (once)
1. Firebase console > project `recipe-24b58`.
2. Build > Firestore Database > Create database (production mode, pick a region).
3. Build > Authentication > Sign-in method > enable **Google**.
4. Authentication > Settings > Authorized domains > add `YOUR-GITHUB-USERNAME.github.io`.
5. Firestore > Rules > paste the contents of `firestore.rules` > Publish.

## 2. GitHub Pages
1. Create a public repo, for example `menu-resipi`.
2. Upload all files in this folder (`index.html`, `manifest.json`, `sw.js`, `logo.jpg`, `icon-192.png`, `icon-512.png`).
3. Repo > Settings > Pages > Source: Deploy from a branch > `main` / `(root)`.
4. Open `https://YOUR-GITHUB-USERNAME.github.io/menu-resipi/`.

## 3. Install on phone
- Android (Chrome): menu > **Install app** (or **Add to Home screen**).
- iPhone (Safari): Share > **Add to Home Screen**.

## Notes
- Top bar: **Mod gelap / Mod cerah** toggles dark mode, **English / Bahasa Melayu** switches language. Both choices are remembered on the device.
- Data saved in the claude.ai version does not move automatically.
