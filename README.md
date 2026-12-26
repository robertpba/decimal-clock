# Decimal Clock

A lightweight, installable Progressive Web App (PWA) that displays the current time in a 100-hour decimal day alongside conventional local time. It includes matching digital and analog clock displays.

## Time system

Each local civil day is divided into 1,000,000 equal parts:

- 100 decimal hours, numbered 00–99.
- 100 decimal minutes per decimal hour, numbered 00–99.
- 100 decimal seconds per decimal minute, numbered 00–99.

The digital decimal display uses the format `HH:MM:SS`. The conventional digital display shows local civil time in 24-hour format.

### Conversion between the systems

One decimal day and one conventional local day have the same total duration. The tables below show the equivalent durations; decimal values are expressed in decimal hours, minutes, or seconds as appropriate.

**Decimal units in conventional time**

| Decimal unit | Equivalent conventional duration |
|---|---:|
| 1 decimal hour | 14 minutes 24 seconds |
| 1 decimal minute | 8.64 seconds |
| 1 decimal second | 0.0864 seconds |

**Conventional units in decimal time**

| Conventional unit | Equivalent decimal duration |
|---|---:|
| 1 conventional hour | 4.166667 decimal hours |
| 1 conventional minute | 6.944444 decimal minutes |
| 1 conventional second | 11.574074 decimal seconds |

Values in the second table are rounded to six decimal places.

This is a **100-hour decimal clock**, not the historical French Revolutionary 10-hour decimal time system.

## Analog clocks

The page displays two analog clocks side by side:

- **Decimal clock:** 10 major markers labelled 10, 20, …, 100, with 90 minor markers between them.
- **Conventional clock:** 12 major markers labelled 1–12, with 48 minor markers between them.

Both clocks have hour, minute, and second hands and update with the digital displays.

## Local time and daylight saving

The clock uses the time zone configured on the device or in the browser. The decimal day runs from local midnight to the next local midnight and is divided according to the actual elapsed length of that day. This accounts for local daylight-saving transitions, including 23-hour and 25-hour days.

The page does not need location access; it relies on the device's configured time zone and system clock.

## Appearance and installation

- Light and dark themes are available. The selected theme is saved in the browser when local storage is available.
- The app is a Progressive Web App and can be installed from a compatible browser.
- A service worker caches the app shell for offline use after it has been loaded successfully.

## Deploy with GitHub Pages

1. In the repository, open **Settings → Pages**.
2. Select **Deploy from a branch**.
3. Choose **main** and **/(root)**, then save.
4. Open the published Pages URL. The manifest and service worker use relative paths, so the app works from a project subpath.

## License

This project is licensed under the [MIT License](LICENSE).
