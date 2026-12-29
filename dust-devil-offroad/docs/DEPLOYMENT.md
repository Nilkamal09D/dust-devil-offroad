# Deployment Guide

## Vercel (recommended)

This project is a static site: `index.html` is the entry point and no compilation step is needed.

1. Create a GitHub repository and push the project files.
2. In Vercel, select **Add New → Project**.
3. Import the repository.
4. Leave the framework preset as **Other** if Vercel asks.
5. Leave the Build Command empty.
6. Set the Output Directory to `.` if required.
7. Deploy.

After deployment, test the generated URL in a private/incognito browser window.

## GitHub Pages

1. Push the files to the `main` branch.
2. Open repository **Settings → Pages**.
3. Select **Deploy from a branch**.
4. Choose `main` and `/ (root)`.
5. Save and wait for the deployment status.

## Release smoke test

- [ ] Landing page loads.
- [ ] Audio can be enabled by user interaction.
- [ ] Garage opens and vehicle preview renders.
- [ ] Customization controls respond.
- [ ] Race starts and the countdown completes.
- [ ] Vehicle controls respond.
- [ ] Pause, resume and restart work.
- [ ] Finish screen appears after a completed race.
- [ ] No missing assets or failed module imports appear in DevTools.
- [ ] Test on desktop and at least one mobile viewport.

## Important

The game imports Three.js and its addons from jsDelivr, Tailwind from its Play CDN, and fonts from Google Fonts. Deployment does not bundle these dependencies locally. If a CDN is unavailable or blocked, related functionality or styling may fail to load.
