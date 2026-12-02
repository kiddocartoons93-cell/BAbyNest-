# Build Baby Nest Windows EXE with GitHub Actions

You do NOT need Node.js or Android Studio installed on your PC. GitHub's Windows runner installs and runs Node.js for the build.

## Upload the project
1. Sign in at https://github.com and create a new repository, for example `BabyNest`.
2. Extract this ZIP on your PC.
3. Open the extracted `BabyNest_Cloud_App` folder. You should see `app`, `windows`, `.github`, `README.md`, and `build.gradle`.
4. Upload the CONTENTS of `BabyNest_Cloud_App` to the root of the GitHub repository (not the outer folder itself). The `.github/workflows/build-windows.yml` file must be included. On GitHub's web upload page, hidden `.github` files may be awkward to upload; if so, use GitHub Desktop or upload the workflow file through Add file → Create new file with path `.github/workflows/build-windows.yml`.
5. Commit the files to the `main` branch.

## Run the build
1. Open the repository on GitHub.
2. Select the **Actions** tab.
3. If GitHub asks, click **I understand my workflows, go ahead and enable them**.
4. Select **Build Baby Nest Windows EXE** on the left.
5. Click **Run workflow**, select `main`, then click the green **Run workflow** button.
6. Wait for the run to finish and show a green check mark.
7. Open that completed run. At the bottom, under **Artifacts**, download `BabyNest-Windows-1.3.26`.
8. Extract the downloaded ZIP. It should contain the Windows installer EXE and portable EXE.

## Important before real business use
- The workflow only builds the Windows package. It does not configure Firebase automatically.
- In the supplied `windows/assets/index.html`, the Firebase app ID is an Android app ID (`...:android:...`). As the project's README explains, register a Firebase Web App in the existing Firebase project and replace the complete `FIREBASE_CONFIG` object with the exact Web app config before relying on desktop cloud login/sync. Do not use `google-services.json` as the web config.
- The current HTML already requests Firestore offline persistence. This is Firestore's cache/queued-write behavior, not a separate local database or full custom offline-sync engine. Sign in online first, let data sync, then test offline and reconnect behavior with a test account.
- Keep the Android app installed. The Windows app is a separate desktop app.
- Test login, customer/vendor/product records, invoices, payments, PDF/print, backup/restore, offline edits, and reconnect with a test account before using it for live accounting.
- GitHub's downloaded artifact is a ZIP containing EXE files; it is not itself the installer.
