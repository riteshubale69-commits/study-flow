# StudyFlow – GitHub upload package

## Files
- `index.html` – complete StudyFlow planner
- `manifest.webmanifest` – installable app metadata
- `sw.js` – basic offline caching for app shell
- `icon-192.png`, `icon-512.png` – app icons

## Publish with GitHub Pages (phone instructions)
1. Sign in at https://github.com
2. Create a **Public** repository named `studyflow`.
3. In the repository choose **Add file → Upload files**.
4. Extract this ZIP first, then upload all five files from this folder (not the ZIP itself).
5. Tap **Commit changes**.
6. Open repository **Settings → Pages**.
7. Under Build and deployment choose **Deploy from a branch**.
8. Select branch `main`, folder `/ (root)`, then Save.
9. Wait for deployment. Your site will be:
   `https://YOUR-GITHUB-USERNAME.github.io/studyflow/`

## Build an Android package
1. Open https://www.pwabuilder.com/
2. Enter the GitHub Pages URL above.
3. Choose Package for stores → Android.
4. Follow the current PWABuilder prompts. The Android package may require signing details and Digital Asset Links configuration.
5. For direct phone installation, choose an APK output if the current packaging flow offers it. An AAB is for store publishing and cannot be installed directly like an APK.

## Important data note
Tasks and routines are stored in localStorage. PDF files are stored in IndexedDB. Browser/app storage is local to the installed web origin and device. Clearing app/site data or uninstalling may erase them. Export/backup is not included yet. Keep separate copies of important PDFs.

## Privacy
Do not put personal PDFs, private information, or passwords in this public GitHub repository. Only upload the app files listed above.
