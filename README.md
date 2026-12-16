# Japan trip – offline app

Works offline after the first load (service worker + data cached on the phone).

## Files
- index.html: the app (Now / Days / Bookings / Prep)
- data.json: the whole itinerary, bookings and checklist. Edit this to change the plan.
- sw.js: offline cache
- manifest.json, icon-192.png, icon-512.png: home-screen app

## Publish on GitHub Pages (free account)
1. Repo must be Public. Upload all files to the repo root (Add file > Upload files > Commit).
2. Settings > Pages > Build and deployment > Source: Deploy from a branch > Branch: main, / (root) > Save.
3. After 1–2 minutes open https://<your-username>.github.io/<repo-name>/ in Safari.
4. Share > Add to Home Screen. Open it once while online, then it works offline.

## Updating
- Change data.json (or replace it with an updated one) and commit.
- Next time the phone is online and you open the app, it picks up the new data.
- Done ticks, checklist ticks and bookings you add in the app are saved on that phone only.

## data.json format
- days[]: { date "YYYY-MM-DD", title, night, stops[] }
- stop: { id, start "HH:MM", end "HH:MM", tz "JST|IST|SGT", endTz (optional), title, place, lat, lng, how, cost, food, kind "see|food|move|flight|rest|work" }
- bookings[]: { id, type, title, date, time, endDate, endTime, ref, place, notes, status }
- prep[]: { id, group, text, order, done }
