# Clean or die!
Installable offline PWA for six quick weekly cleaning quests.

## Deploy
1. Create a GitHub repository and upload every file and folder in this package.
2. In Settings > Pages, choose GitHub Actions as the source.
3. Push to main. The included workflow deploys the PWA.

## Install
Open the published HTTPS site on a phone and select Add to Home Screen or Install app.

## Updates
For each release, increment the CACHE value in sw.js. The worker deletes old caches and the app reloads when a new worker takes control.

## Data
Progress is stored in browser localStorage and does not synchronise between devices.
