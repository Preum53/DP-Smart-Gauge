# DP-Smart-Gauge
Smart Gauge for carburetor bike with ecu shop supercdi ‼️🔥

## Add to the phone home screen
- iPhone / iPad: open the link in Safari, Share, **Add to Home Screen**.
- Android: open the link in Chrome, menu, **Install app** (or Add to Home screen).
The icon is the Double P Smart Gauge logo.

## Get a session from the gauge into the app
1. On the gauge: Settings > WiFi / Web > Turn WiFi ON.
2. Join the WiFi **DP-GAUGE** on the phone and open `http://192.168.4.1` (or `http://dp-gauge.local`).
3. Track tab > open a session > **Save to phone** (file `.dpt`).
4. Open the app from the home screen > Track > **Import a session** and pick the `.dpt` file.

## Why the app cannot read the gauge directly from GitHub
Browsers block a secure (https) page from calling a plain http device on your network, so live access, log memory, firmware update and WiFi setup are only on the gauge's own page (`http://192.168.4.1`). The same page also has an "Add to Home Screen" icon if you want a shortcut to it.

## Updating the app
Replace `index.html` (and the other files you changed) in the repository, then change `CACHE = 'dp-gauge-v1'` in `sw.js` to `dp-gauge-v2` so phones download the new version.
