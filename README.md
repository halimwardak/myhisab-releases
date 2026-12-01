# MyHisab

**Your Money. Your Control.**

MyHisab (زما حساب · حساب من) is an offline Android ledger for individuals and small businesses. It supports English, Pashto, and Dari, with Afghan Solar Hijri and Gregorian calendars.

## Features

- Track income, expenses, cash and bank accounts, loans, debts, and repayments.
- Keep AFN and USD balances separate and record exchanges at manually entered rates.
- Generate financial reports and export PDFs.
- Protect app access with an optional PIN and supported Android biometrics.
- Create and restore password-encrypted backups.

## Install on Android

1. Open the [official v1.0.0 release](https://github.com/halimwardak/myhisab-releases/releases/tag/v1.0.0).
2. Download the universal APK if you are unsure of your device architecture, or the ARM64 APK for an arm64-v8a device. MyHisab requires Android 7.0 or later.
3. Compare the downloaded APK's SHA-256 with the matching line in SHA256SUMS.txt. Open the APK on your phone and follow Android's installation prompts.

Android requires the same signing certificate for in-place updates. If you have a debug build, keep its records and verify an encrypted backup before planning any migration.

## Privacy

Financial records stay in a local SQLite database. MyHisab requires no registration and has no automatic cloud synchronization. The optional app lock controls access to the interface. MyHisab does not encrypt the live SQLite database. Backup files are password-encrypted, while exported PDFs are unencrypted. Users choose when to share a file. The complete offline Privacy Policy and Terms of Use are under **Settings → About MyHisab**.

## Developer

**Halim Wardak** · Founder & Software Developer · Afghanistan

[Portfolio](https://halim-portfolio-three.vercel.app/) · [GitHub](https://github.com/halimwardak)

This repository hosts official Android release downloads.
