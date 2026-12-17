# SHOPWISE Inventory Scanner — Android Cloud Build Beta 1

Target hardware: Zebra TC21, Android 11, DataWedge 11.3.28  
Application ID: `ng.shopwise.scanner`  
ERP API: `https://erp.shopwise.ng/shopwise_scanner/scanner_api`

## Current Android client scope
- Native Java Android application.
- Perfex staff email/password sign-in through the SHOPWISE Scanner API.
- Zebra DataWedge intent handling.
- Barcode/item-code lookup.
- Product details and warehouse stock display using the consolidated API response shape.
- Server-side logout/revocation.
- Android 11 minimum SDK target.

## Build online without Android Studio

This project includes `.github/workflows/android-apk.yml`.

1. Sign in to GitHub and create a **private** repository named `shopwise-inventory-scanner`.
2. Extract this ZIP on your computer.
3. Upload the contents of this project to the repository root. Upload the contents of the extracted project folder (including the hidden `.github` folder) directly into the repository root.
4. In GitHub, open **Actions** and enable workflows if prompted.
5. Select **Build SHOPWISE Scanner APK** and click **Run workflow** (or push to `main`).
6. Wait for the workflow to finish.
7. Open the completed run and download the `shopwise-scanner-debug-apk` artifact.
8. Extract the downloaded artifact; it contains the debug APK. Transfer it to the Zebra TC21 and install it.

The workflow uses Java 17, Gradle 8.7, Android SDK platform 35 and Android Build Tools 35.0.0. It compiles a **debug APK** for device testing. GitHub Actions must successfully complete before an APK exists.

## Alternative cloud build platform: Bitrise
Bitrise supports Android Gradle projects and downloadable APK build artifacts. Connect a Git repository, choose the Android project root (`SHOPWISE_Inventory_Scanner_Beta_2`), module `app`, variant `debug`, build type `apk`, and enable the Android SDK installation/build steps. Official guide:
https://docs.bitrise.io/en/bitrise-ci/getting-started/quick-start-guides/getting-started-with-android-projects

## Important testing notes
- The APK is not signed with a Shopwise release keystore. The debug APK is suitable for controlled internal testing only.
- Do not commit passwords, signing keystores, or keystore passwords to the repository.
- Staff accounts with Perfex 2FA enabled are currently denied by the API until a proper mobile 2FA flow is implemented.
- This is an initial client build target, not a complete production app. Price editing, stock counting and Receiving Voucher workflows are not yet implemented in the Android client.
- Before field deployment, test login, lookup, logout, DataWedge intent delivery, and warehouse permissions against the live/staging API.
- Keep the GitHub repository private because it contains Shopwise application source and ERP endpoint configuration.
