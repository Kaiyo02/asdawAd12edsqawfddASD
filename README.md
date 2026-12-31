# Fundora PWA — local-first phone edition

This is a static, installable Progressive Web App derived from the supplied AppForthjs/Fundora project. It reuses the original Figtree fonts and `look-v3.css` styling and the original app's core concepts. It runs entirely in the browser; there is no FastAPI server or shared database.

## What is implemented

- Installable PWA shell and offline cache.
- Device-local IndexedDB vault.
- AES-256-GCM encryption of the full data state, with a PBKDF2-derived key (250,000 iterations).
- Local passphrase setup/unlock. The passphrase is not sent anywhere and cannot be reset by a server.
- Initial balance, budget and safety-buffer setup.
- Home safe-to-spend estimate, transaction history, income/purchase/bill/transfer recording, trip goals and contributions, manual food/macros diary, subscriptions, savings goals and wishlist.
- Encrypted backup export/import.
- GitHub Actions deployment to GitHub Pages.

## Important scope / parity notes

This is a first standalone browser port, not a verified 1:1 feature-complete replacement for every FastAPI route. The original payday scheduling engine and its full projection logic have not yet been ported; recurring-bill scheduling, full admin/multi-user features, barcode lookup, vision-model photo analysis, and some original form validation/flows are not included in this first build. The safe-to-spend figure is a simplified local estimate and should not be treated as financial advice or relied on as a bank balance. Transfers are recorded but do not reconcile separate account balances. Validate all calculations against the Windows app before relying on them.

Data is private to the browser profile/device in the sense that it is stored locally and encrypted, and is not uploaded by this app. This does not protect against someone who has access to an unlocked device/browser profile. Clearing site data without an encrypted backup can permanently delete the vault. Keep the passphrase and backups safe. GitHub Pages hosts the static app files only; it does not receive vault contents.

## Publish with GitHub Pages

1. Extract this ZIP.
2. Create a new repository at https://github.com/new named `fundora`. Public is easiest for free GitHub Pages.
3. In the extracted folder, open PowerShell/Terminal and run:

   ```bash
   git init
   git add .
   git commit -m "Deploy Fundora PWA"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/fundora.git
   git push -u origin main
   ```

   Replace `YOUR-USERNAME` with your GitHub username. If Git asks you to authenticate, complete GitHub's browser sign-in.
4. In the GitHub repository, open **Settings → Pages**. Under **Build and deployment → Source**, choose **GitHub Actions**.
5. Open **Actions** and wait for **Deploy Fundora PWA** to finish successfully.
6. Your site will be `https://YOUR-USERNAME.github.io/fundora/`.

The included workflow deploys the root of the repository on each push to `main` (or `master`). Do not add the original SQLite databases, `secret.key`, credentials, or personal backups to this repository.

## Install

- **iPhone:** open the HTTPS Pages URL in Safari → Share → Add to Home Screen → Add.
- **Android:** open the URL in Chrome → menu → Install app (or Add to Home screen).
- **Desktop:** open the URL in Chrome/Edge; use the install icon or browser menu if offered.

Open the app once while online so the service worker can cache its files. Later visits can load offline. A first install still requires an internet connection to fetch the hosted files.

## Backups and device changes

Inside Fundora → More → Settings & privacy → Download encrypted backup. Store the downloaded JSON somewhere safe. On a new browser/device, open Fundora, import the encrypted backup, then unlock with the original passphrase. The backup remains encrypted; it is not a plaintext export. Do not lose the passphrase.

## Local preview

From this folder run:

```bash
python -m http.server 8080
```

Then open `http://localhost:8080`. Service workers require HTTPS or localhost. This preview server is only for testing; deployed use is hosted by GitHub Pages.
