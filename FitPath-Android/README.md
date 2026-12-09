# FitPath – Android app (test version)

This folder is a complete Android project. It shows the FitPath app full screen,
keeps all data on the phone, and uses the phone's own voice for "Listen".

## Get the APK with GitHub (free, no software to install)
1. Sign in at github.com (create a free account if needed).
2. Click **+** (top right) → **New repository** → name it `FitPath-Android` → **Create repository**.
3. On the new page click **uploading an existing file**, then drag in **everything inside this folder**
   (including the hidden `.github` folder — on a computer, unzip first and drag the folder contents).
   Click **Commit changes**.
   *If the `.github` folder did not upload* (some computers hide it): click **Add file → Create new file**,
   type the name `.github/workflows/build-apk.yml`, paste the contents of that file from this folder, and commit.
4. Open the **Actions** tab. The "Build FitPath APK" job starts automatically (about 5 minutes).
   If Actions asks to be enabled, click the green button.
5. When it shows a green tick, open it and download **FitPath-APK** at the bottom. Unzip it to get `FitPath.apk`.

## Install on your Android phone
1. Copy `FitPath.apk` to the phone (WhatsApp to yourself, Google Drive, email or USB).
2. Tap the file. If asked, allow **Install unknown apps** for that app (Files, Chrome or WhatsApp).
3. Tap **Install**, then **Open**. Google Play Protect may warn that it's an unknown app – tap **Install anyway**.

## Or build it on a computer
Install Android Studio → **Open** this folder → wait for it to load →
**Build → Build App Bundle(s) / APK(s) → Build APK(s)**.

## Notes for this test version
- The app works offline; the internet is used only for the nicer fonts.
- Read aloud uses the phone's text-to-speech. To hear Arabic, Hindi, Tamil and so on,
  add the language in phone Settings → Text-to-speech (Google Speech Services).
- Full automatic translation of every sentence works only inside Claude; in this APK the
  built-in translations (buttons, headings, rules, checklist) are shown.
- This is a test build signed with a debug key – fine for your own phone, not for Google Play.
