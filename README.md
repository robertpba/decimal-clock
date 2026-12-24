# Decimal Clock

A lightweight installable Progressive Web App (PWA) for decimal time and the Badí‘ calendar.

## Features
- One decimal day is divided into 1,000,000 equal decimal seconds, displayed as 00–99:00–99:00–99.
- Midnight-to-midnight mode follows the device's local time zone and divides the actual civil day into one million equal parts, including 23- and 25-hour daylight-saving days.
- Sunset-to-sunset mode estimates sunset for Hildesheim or Tehran and divides the interval between sunsets into one million equal parts.
- Displays the equivalent local civil time.
- Light and dark themes.
- Badí‘ date and Naw-Rúz estimate based on a Meeus March-equinox calculation and Tehran local date.
- Service worker caches the app shell for offline use after first load.

## Deploy with GitHub Pages
1. In the repository, open **Settings → Pages**.
2. Select **Deploy from a branch**.
3. Choose **main** and **/(root)**, then save.
4. Open the published Pages URL. The manifest and service worker use relative paths, so the app works from a project subpath.

## Accuracy notes
The March equinox implementation is an analytical Meeus approximation with an approximate ΔT correction, not a JPL ephemeris. Sunset calculations use a compact NOAA-style solar approximation. These are useful for a clock/calendar companion but should not be treated as an authoritative religious calendar determination. The Badí‘ calendar's intercalary period is represented as 4 or 5 days only by the simplified month/day display logic and requires further validation against official calendar tables for historical and future years.

## License
No license has been specified yet.
