# Farm2Table Invoices

Invoice generator for Farm2Table. Runs on GitHub Pages, installs on phones like an app, and keeps one shared invoice list for all staff through Firebase.

## Files
- `index.html`: the app
- `firebase-config.js`: your Firebase settings go here
- `firestore.rules`: database security rules (paste into Firebase)
- `manifest.webmanifest`, `sw.js`, `icon-*.png`: make it installable and let it open offline

## Live setup
- App: https://bdavestates.github.io/farm2table-invoices/
- Firebase project: `farm2table-invoices` (Firestore + Email/Password sign-in, public sign-up turned off). Already configured in `firebase-config.js`.
- Add staff: Firebase console → Authentication → Users → Add user.

## 1. Firebase (reference: how it was set up)
1. Go to console.firebase.google.com and create a project (or use an existing one).
2. **Build → Firestore Database → Create database.** Choose production mode, location `europe-west` or the nearest one.
3. **Firestore → Rules:** replace everything with the contents of `firestore.rules`, then click Publish.
4. **Build → Authentication → Get started → Email/Password → Enable.**
5. **Authentication → Users → Add user:** create one account per staff member (email and password). There is no sign-up page in the app, so only accounts you create can get in.
6. **Project settings (gear icon) → Your apps → Web (</>) → Register app.** Copy the `firebaseConfig` object.
7. Open `firebase-config.js` and replace `null` with that object. Example:
   ```js
   window.F2T_FIREBASE = { apiKey: "...", authDomain: "...", projectId: "...", storageBucket: "...", messagingSenderId: "...", appId: "..." };
   ```

## 2. GitHub Pages
1. Create a new repository, for example `farm2table-invoices`.
2. Upload all the files in this folder to it.
3. **Settings → Pages → Source: Deploy from a branch → main / (root) → Save.**
4. After a minute the app is live at `https://YOUR-USERNAME.github.io/farm2table-invoices/`.
5. Back in Firebase: **Authentication → Settings → Authorized domains → Add domain** → `YOUR-USERNAME.github.io`.

## 3. Install on phones
- **Android (Chrome):** open the link, then tap **Install app** in the header (or menu ⋮ → Add to Home screen).
- **iPhone (Safari):** open the link, then tap Share → **Add to Home Screen**.

## Updating the app later
Upload the changed file, then open `sw.js` and change `f2t-v1` to `f2t-v2` (and so on). Otherwise phones keep showing the old version.

## Notes
- The first time anyone signs in, set the bank details, prices and next order number in **Settings** and **Products**. They are then shared with everyone.
- Any signed-in staff account can create, edit and delete invoices and change settings.
- To remove someone's access, disable or delete their account in Firebase Authentication.
