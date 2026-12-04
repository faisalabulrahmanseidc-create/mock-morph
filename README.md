# Mock Morph

Phone-first blast-fragmentation analyser for small mines and quarries. Photograph a muckpile with a scale reference and it estimates P20/P50/P80, oversize and fines, checks whether the reading is trustworthy, and suggests what to change in the next blast.

Runs entirely on the device — no account, no backend, no photo upload.

## Android

The APK is the same web app wrapped in a native WebView (`android/app`).

- `mock-morph-1.0.0.apk` — Android 6.0+ (API 23), debug-signed. Install by opening the file on the phone and allowing installs from this source.
- Sites, blasts and course progress stay in the app's own storage on that phone.

### Build the APK

Requirements: Node 18+, JDK 17, Android SDK build-tools 34.0.0 and platform android-34.

```bash
npm ci
JAVA_HOME=/path/to/jdk ANDROID_SDK_ROOT=/path/to/android-sdk ./android/build-apk.sh
# → android/build/mock-morph-1.0.0.apk
```

The script builds the web app, copies it into the APK assets, compiles and dexes the wrapper, then signs with `android/debug.keystore` (generated on first run). No Gradle.

### How the wrapper works

- Serves the built app from the APK assets over `http://127.0.0.1:8765`, so absolute paths and the service worker behave exactly as they do on the web, and `localStorage` keeps a stable origin between launches.
- Connects the system photo picker to `<input type="file">`, handles the geolocation permission, and routes `window.print()` to Android's print service so "Export PDF" works.

## Web app

```bash
npm ci
npm run dev     # http://localhost:3000
npm run build
npm test        # regression tests for the field assistant
```

## Layout

| Path | What it is |
| --- | --- |
| `index.html` | App shell and all views |
| `src/main.js` | Sites, analysis flow, results, history, backup |
| `src/pipeline.js` | Image segmentation, intercept measurement, distribution |
| `src/photo-check.js` | Photo-quality and reliability verdicts |
| `src/recommend.js` | Next-blast recommendations |
| `src/assistant.js` | Rule-based field assistant and optional cloud path |
| `public/` | Service worker, location data, course media, sample photo |
| `android/` | Native wrapper and APK build script |

## Limits

An estimate, not a sieve analysis. Fines below image resolution are reported as a band. It does not replace sieve testing, a blasting engineer, or any safety or compliance assessment. The APK here is debug-signed: fine for testing and internal distribution, not for Play Store release.
