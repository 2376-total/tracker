# Calorie and weight tracker

A one-page calorie and weight tracker for your phone. Everything is saved in your browser on the device you use; nothing is sent anywhere.

## Put it on GitHub Pages

1. Create a new repository on GitHub and upload every file in this folder to it (keep them at the top level).
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to "Deploy from a branch", pick `main` and `/ (root)`, and save.
4. After a minute your site is at `https://<your-username>.github.io/<repo-name>/`.

## Add it to your home screen

- **iPhone (Safari):** open the site, tap Share, then **Add to Home Screen**.
- **Android (Chrome):** open the site, tap the ⋮ menu, then **Add to Home screen** / **Install app**.

Open it from the home screen icon from then on. On iPhone this also keeps Safari from clearing your data after a week of not visiting.

## Your data

- Data lives only in the browser you use. Your phone and your computer won't share it.
- Use **Settings → Export data** now and then to save a backup file, and **Import data** to restore it.

## Updating the app

After changing `index.html`, open `sw.js` and bump `VERSION` (e.g. `tracker-v2`), then upload both. Phones pick up the new version the next time the app is opened twice.
