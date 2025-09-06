PROJECT: scoreboard-nu

This bundle is pre-wired with your Firebase config for Realtime Database.
Open index_firebase_patched.html to launch Controller + Live (Court 1).

JoyScores — Firebase (Realtime Database) Quick Start
====================================================

Files added
-----------
- index_firebase.html — launcher to Firebase-enabled pages
- Court1_Charcoal_Controller_firebase.html — controller that writes to Realtime Database
- Court1_Charcoal_Live_firebase.html — live display that listens to Realtime Database
- firebase.json — Firebase Hosting config (rewrites to index_firebase.html)
- database.rules.json — simple rules: public read, anon-auth write (adjust as needed)

1) Create a Firebase project & enable Anonymous auth
----------------------------------------------------
- In Firebase Console → Build → Authentication → Sign-in method → Enable "Anonymous".

2) Create a Realtime Database (Asia Southeast region recommended for Malaysia)
------------------------------------------------------------------------------
- Build → Realtime Database → Create Database → choose a region near you (eg. asia-southeast1).

3) Add a Web App to get your config
-----------------------------------
- Project settings → General → Your apps (Web) → Register app → Copy the config object.

4) Paste config into the two HTML files
---------------------------------------
- In Court1_Charcoal_Controller_firebase.html and Court1_Charcoal_Live_firebase.html,
  replace the firebaseConfig placeholders with your actual values.

5) Local test
-------------
- Open index_firebase.html in a local server (VS Code Live Server or `python3 -m http.server`).
- Open Controller and Live in two tabs or two devices; changes should sync instantly.

6) Deploy to Firebase Hosting
-----------------------------
- Install CLI: `npm i -g firebase-tools` if needed.
- `firebase login`
- `firebase init` → Hosting (use existing project) → set public dir = `.` → single-page app = `No`.
- Ensure `firebase.json` and `database.rules.json` are present.
- `firebase deploy`

7) Data model
-------------
- Writes/reads under: `courts/court1/state`
  You can duplicate for court2..court5 by copying the pages and changing COURT_KEY.

Security notes
--------------
- Current rules allow public reads and anonymous-auth writes to `/courts/*`.
  For production, lock to authenticated users you trust or add per-court secrets.
