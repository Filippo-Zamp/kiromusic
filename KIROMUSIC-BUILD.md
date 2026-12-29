# KiroMusic

Personal customization based on Metrolist (GPL-3.0).

## Build with GitHub Actions
1. Create a new GitHub repository.
2. Upload this project (including `.github/workflows/build-kiromusic.yml`).
3. Open **Actions → Build KiroMusic APK → Run workflow**.
4. Download the **KiroMusic-APK** artifact and install the APK on Android.

Without signing secrets, CI generates a temporary signing key. For updates over an already installed APK, configure repository secrets `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_PASSWORD`, and `KEY_ALIAS` with a persistent keystore.
