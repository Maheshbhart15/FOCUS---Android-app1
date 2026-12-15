FOCUS PLANNER - Android app (build the APK free with GitHub)

1. Sign up at github.com (free) and create a new repository (any name, Public or Private).
2. Click "uploading an existing file" and drag in EVERYTHING from this folder.
   The hidden ".github" folder must go in too. If it does not upload:
   Add file > Create new file > name it  .github/workflows/build-apk.yml
   and paste in the text of BUILD-APK-WORKFLOW.yml. Then commit.
3. Open the "Actions" tab > "Build Android APK" > "Run workflow". Wait 3-6 minutes.
4. Open the finished run > Artifacts > download "Focus15-APK" (a zip holding app-debug.apk).
5. Send app-debug.apk to your phone, tap it, allow "Install unknown apps", install.
6. Open the app > Data tab > turn on Task reminders > allow notifications and alarms.
   Tap "Send a test notification" to check it works.

IMPORTANT: before you uninstall or update the app, open Data > "Download backup".
After installing the new version, use Data > "Restore from backup".
