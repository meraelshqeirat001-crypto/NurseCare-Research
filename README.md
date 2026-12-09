# NurseCare-Research | Evidence-Based Practice Tracker

A bilingual (English/Arabic), GitHub Pages-ready Progressive Web App for nursing students, registered nurses, instructors/researchers, nursing managers, and clinical educators.

## Included modules
- Dashboard and project overview
- PICO clinical question builder
- Evidence library (study details, DOI/URL, design, level of evidence)
- Critical appraisal checklist with quality score
- EBP project lifecycle and status tracking
- Implementation plan, outcome measures, and audit log
- Team assignments, instructor feedback, and review status
- Printable reports and analytics
- Local data storage, JSON backup/restore, CSV exports
- Optional Firebase Authentication + Cloud Firestore sync
- Arabic/English interface, RTL, responsive layout, offline PWA shell

## Publish on GitHub Pages
1. Extract the ZIP.
2. Upload `index.html`, `app.js`, `manifest.json`, `sw.js`, `README.md`, and the `icons` folder to the root of your GitHub repository.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Open the Pages URL. On mobile, use **Add to Home Screen**.

## Local + cloud data
The app saves data in this browser using localStorage. For cloud sync:
1. Create a Firebase project at https://console.firebase.google.com/
2. Add a Web App and copy its Firebase configuration.
3. Enable **Authentication → Sign-in method → Email/Password**.
4. Create **Cloud Firestore** in production mode.
5. In the app open **Settings & Backup → Cloud Sync**, paste the Firebase config, save, then sign in.
6. Apply the rules below in Firestore Rules (adjust access controls to your institution's requirements):

```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/nursecare/{docId} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

Cloud sync stores the signed-in user's workspace at `users/{uid}/nursecare/workspace`. This starter implementation is per-user; it does not implement shared multi-user institutional workspaces or role-based authorization on the server. The role selector is for organizing the interface/workflow only, not a security boundary.

## Important safeguards
- Do not enter patient names, medical record numbers, dates of birth, or other identifiable patient information.
- Use de-identified quality-improvement data only and follow institutional privacy, ethics/IRB, and data-governance requirements.
- Appraisal scores are structured prompts, not a validated critical-appraisal instrument and not a substitute for expert review.
- Evidence levels vary by framework; select the framework used by your institution.
- This tool does not provide clinical advice or replace current guidelines, clinical judgment, or local policy.
