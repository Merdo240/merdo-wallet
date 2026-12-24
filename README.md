# Merdo Wallet — Merdo Zone Edition

A simple Arabic RTL offline-first finance tracker with the Merdo Zone black/turquoise identity and icy glass styling.

## Included
- Income and expense recording (YER)
- Transaction history, search/filter, edit/delete
- Debts owed / receivable with partial payment tracking
- Savings goals
- JSON backup/restore and CSV transaction export
- Local browser storage
- GitHub Actions workflow to build a debug APK

## Build APK using GitHub Actions
1. Create a GitHub repository and upload all files from this project.
2. Open **Actions** tab.
3. Enable Actions if GitHub asks.
4. Select **Build Merdo Wallet APK**.
5. Press **Run workflow** (or push to `main`).
6. When the workflow completes, open its run page and download the artifact named `Merdo-Wallet-debug-APK`.
7. Extract the ZIP and install `app-debug.apk` on Android.

The APK is a debug build for personal testing. It is not a Play Store release.

## Notes
- Core records are stored locally on the device.
- Backup JSON should be stored somewhere safe.
- Restoring replaces the current dataset after confirmation.
- The project uses Capacitor 6 and Java 17.
