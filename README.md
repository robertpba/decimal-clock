# Decimal Clock

A lightweight installable Progressive Web App (PWA) showing the current time in a 100-hour decimal day.

## How the clock works
- Each local civil day is divided into 1,000,000 equal parts.
- The display has three fields: 00–99 decimal hours, 00–99 decimal minutes, and 00–99 decimal seconds.
- The equivalent local civil time is shown underneath.
- The clock follows the device's local time zone. The day is measured from local midnight to the next local midnight, so 23- and 25-hour daylight-saving days are handled automatically.
- Light and dark themes are available.

This is a **100-hour decimal clock**, not the historical French Revolutionary 10-hour clock.

## Deploy with GitHub Pages
1. In the repository, open **Settings → Pages**.
2. Select **Deploy from a branch**.
3. Choose **main** and **/(root)**, then save.
4. Open the published Pages URL. The manifest and service worker use relative paths, so the app works from a project subpath.

## License
This project is licensed under the [MIT License](LICENSE).
