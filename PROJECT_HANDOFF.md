# Prompter Studio — Project Handoff

Last updated: 26 November 2026  
Repository: https://github.com/El-trust/prompter  
Primary deployment: https://prompter-pmxk.onrender.com  
Vercel project: https://vercel.com/el-trusts-projects/prompter

## 1. Project purpose

Prompter Studio is a mobile-first, browser-based teleprompter and camera-recording application. It is delivered as a static Progressive Web App (PWA), so a user can install it from a supported mobile browser and launch it in a standalone app window.

The application is intentionally local-first. Script text, saved script records, and recorded video blobs are stored in the browser on the device. There is no user account, server-side media upload, or Neon database in the current implementation.

## 2. Current architecture

The deployed app is a static site. The application UI and application logic are currently bundled into the root `index.html` file:
- HTML defines the four application areas and controls.
- CSS provides the dark mobile-first layout, recording stage, controls, and responsive desktop layout.
- A single inline JavaScript module (an IIFE in strict mode) owns application state, browser APIs, IndexedDB, recording, scrolling, and UI events.

PWA support is implemented by:
- `manifest.webmanifest`: application name, start URL, scope, standalone display mode, theme/background colors, orientation, and icon declarations.
- `sw.js`: service worker that precaches the application shell, claims clients on activation, serves cached shell for offline navigation, and caches same-origin GET resources.
- `icon.svg`: scalable app icon used by the manifest and browser tab.
- `index.html`: manifest/icon links, mobile/PWA metadata, service-worker registration, and the in-app installation prompt.

There is no required build step or package installation for the current static app. No API server or database is required for the features presently implemented.

## 3. Application sections and features

### Studio
- Script title and script editor.
- Word count and estimated reading time (based on the selected speaking pace).
- Save script and create a new script.
- Import plain-text `.txt` or `.md` files.
- Export the currently open script as a text file.
- Live teleprompter text overlay on top of the camera preview.
- Adjustable text size.
- Start, stop, pause, resume, and reset teleprompter scrolling.
- Camera start/stop and front/rear camera switching.
- Mirrored front-camera preview preference.
- Camera and microphone permission/error handling.
- Video recording using the browser MediaRecorder API.
- Recording timer, stop-and-save workflow, and storage-failure download fallback.
- Optional voice-follow using Web Speech API where supported.
- Optional screen wake lock where supported.

### Scripts
- Loads scripts stored in IndexedDB.
- Search by script title or body.
- Open a saved script in Studio.
- Export an individual saved script.
- Delete an individual saved script.

### Recordings
- Lists locally stored recordings with timestamp and file size.
- Preview recordings in an inline video element.
- Download recordings to the phone.
- Delete recordings from local browser storage.
- Video format is selected from supported MediaRecorder MIME types, preferring MP4/H.264/AAC when reported as supported, then WebM variants.

### Settings
- Scroll pace slider.
- Teleprompter font-size slider.
- Estimated speaking pace options (100, 130, 160, 190 words/minute).
- Mirror front-camera preview toggle.
- Automatic script-save toggle.
- Save settings to localStorage.
- Export a JSON backup of saved scripts.
- Clear saved scripts without deleting recordings.
- Privacy and compatibility notes.

### PWA installation
- The app listens for the browser `beforeinstallprompt` event and displays an Install app button.
- On supported Android Chrome versions, tapping the button invokes the native install prompt.
- If the browser does not expose that event, the button explains the manual Chrome menu route.
- On iPhone, the button explains Safari Share → Add to Home Screen.
- The app detects standalone display mode and hides the install button after installation.
- Service worker registration occurs only on HTTPS.

## 4. Scrolling speed: issue and repair (26 November 2026)

### What the user reported
The old slider used a direct 10–180 CSS-pixels-per-second scale. On the user's phone, settings below 60 appeared nearly stationary, while 60 and above felt too fast to read comfortably.

### Root cause identified
The animation loop added `speed × frameDelta` directly to `scrollTop` on every animation frame. At a 60 Hz display, a setting of 30 px/s requests about 0.5 CSS pixels per frame. Some mobile browser/layout combinations can quantize or round those fractional scroll offsets, effectively discarding part of the requested movement on each frame. This disproportionately harms lower speed settings.

### Correct fix
The scroll loop now keeps a fractional-pixel accumulator (`state.scrollRemainder`):
1. Calculate the exact movement for the elapsed frame time.
2. Add the prior fractional remainder.
3. Apply the whole-pixel portion to `scrollTop`.
4. Carry the unused fraction into the next frame.

This preserves the requested average pixels-per-second rate even when the browser only applies whole-pixel scroll offsets. The remainder is reset when a new scroll begins, the script is reset, or the end of the script is reached.

### Current control
- Slider range: 5–60 px/s, step 1.
- Default: 30 px/s.
- The label and live readout both show actual px/s.
- The loop remains time-based using requestAnimationFrame and elapsed frame time, not a fixed movement per frame.
- A user preference from the previous version is migrated from `speedControl` (if present) or `speed`, clamped to 5–60 px/s.

### Verification still required
The inline JavaScript parses successfully, and the accumulator algorithm preserves the fractional remainder mathematically. Physical validation on the user's phone is still required at 10, 20, 30, 40, 50, and 60 px/s, including pause/resume, reset, and end-of-script behavior. Do not claim that real-device scrolling has been tested until the user confirms it.


## 5. Data storage and privacy

- IndexedDB database: `prompter-studio-v2`.
- Object stores: `scripts` and `videos`.
- Script records use `id` as key path and contain title, body, created, and updated timestamps.
- Video records use `id` as key path and contain name, created timestamp, size, MIME type, and a Blob.
- Preferences are stored in localStorage under `prompter.settings`.
- No account sync or cloud backup exists.
- The JSON backup currently exports scripts only; it does not export video blobs.
- Clearing browser/site data, uninstalling, or browser storage eviction can remove locally stored scripts and recordings. Users should download important videos and export script backups.
- The “Clear saved scripts” action intentionally leaves the videos object store intact.

## 6. Camera and recording workflow

1. User taps Start camera.
2. App checks browser media support and secure HTTPS context.
3. App requests camera and microphone. If the combined request fails, it attempts camera-only access and reports that microphone audio is unavailable.
4. The returned stream is attached to the muted, inline camera preview.
5. Start recording creates a MediaRecorder using the first supported MIME type from the candidate list.
6. Data chunks are accumulated from MediaRecorder events.
7. Stop & save stops the recorder; its stop event assembles a Blob and writes it to IndexedDB.
8. If IndexedDB saving fails, the app attempts a direct download of the video.

The teleprompter text is a visual reading aid and is NOT composited into the saved video. Recording captures the camera/microphone stream only.

## 7. Deployment and source control

- GitHub repository: `El-trust/prompter`, default branch `main`.
- Render static service ID: `srv-dbf6g10ae00c73euunk0`.
- Render workspace ID: `tea-d9ifcksvikkc7396hv8g`.
- Render URL: `https://prompter-pmxk.onrender.com`.
- Vercel project name: `prompter`.
- Vercel project ID: `prj_NyPCHY8RYk8Yhf5yiT3p2mu9P9vB`.
- Vercel project dashboard: `https://vercel.com/el-trusts-projects/prompter`.

The November 26 scrolling-speed repair was committed to GitHub as `c75345d0e2ea7433a71a38f773789c8c76861d3f`. The preceding slider-calibration experiment was superseded by this fractional-pixel accumulator fix. Verify the latest Render and Vercel deployment commit SHAs before assuming both production aliases serve the same latest revision.

## 8. Known limitations and areas for future QA

These are current product limitations or test items, not claims that every item is currently broken:

1. **Real-device camera testing:** browser permissions, camera switching, microphone availability, and MediaRecorder formats vary by phone/browser. Validate on the user's actual Android device.
2. **Teleprompter overlay in saved video:** the script is not burned into the recording. This is intentional in the current implementation; compositing would require a canvas/WebRTC recording pipeline.
3. **Voice-follow:** relies on SpeechRecognition/Web Speech API, which is not consistently supported across browsers and may require network services. It is optional and has a manual-scroll fallback.
4. **Offline camera/recording:** the app shell can load offline, but camera and recording still depend on browser/device permissions and available APIs.
5. **Local-only storage:** there is no cross-device synchronization. Browser storage quotas can limit large video libraries.
6. **Backup scope:** JSON export covers scripts, not videos. Important videos must be downloaded individually.
7. **PWA icon formats:** the manifest currently declares the scalable SVG icon for 192×192 and 512×512 sizes. For maximum install-prompt compatibility across Android launchers, add actual 192×192 and 512×512 PNG icons and declare them in the manifest.
8. **Install prompt behavior:** `beforeinstallprompt` is browser-controlled and not guaranteed to fire. The manual browser-menu instructions remain necessary.
9. **Service worker updates:** when changing cached assets, bump the cache name in `sw.js` so old app-shell caches are retired. Test an already-installed PWA, not only a fresh browser tab.
10. **Script editing safety:** autosave writes to the current script record. Test creating a new script, switching scripts, renaming, and editing with autosave enabled to ensure the intended record is updated.
11. **Recording interruption:** test incoming calls, screen lock, app switching, low storage, and browser termination. Mobile browsers may interrupt media capture when backgrounded.
12. **Storage deletion:** clearing browser site data can permanently remove local content. Keep export/download guidance visible.

## 9. Recommended regression checklist

### Install and launch
- Open the HTTPS URL in Android Chrome.
- Install from the in-app button when the native prompt is offered.
- Confirm icon/name and standalone launch.
- Update the app while already installed and verify the service worker refreshes correctly.
- Test offline app-shell launch after one successful online visit.

### Scroll
- Test comfort values 1, 20, 35, 45, 60, 80, and 100.
- Confirm motion is continuous and visibly distinct at the low end.
- Confirm pause/resume does not jump.
- Confirm reset returns to the top.
- Confirm reaching the end stops the scroll controls correctly.
- Change speed while scrolling and verify the new pace applies immediately.
- Test portrait and landscape, short and long scripts, and different font sizes.

### Scripts
- Create, save, edit, rename, search, import, export, reopen, and delete scripts.
- Reload the PWA and confirm scripts remain.
- Test autosave and manual save.
- Export and inspect the JSON backup.

### Camera and recording
- Grant and deny camera/microphone permissions.
- Start/stop camera and switch front/rear.
- Confirm mirrored preview preference.
- Record a short video, stop, preview, download, and delete it.
- Test microphone-denied fallback.
- Test storage-full or IndexedDB write failure behavior.
- Test MP4/WebM playback on the target phone.

### Settings and resilience
- Save settings, close/reopen, and verify values.
- Test corrupted localStorage preferences.
- Test no IndexedDB / storage unavailable error state.
- Test browser refresh while idle and during a recording.

## 10. Working principles for future contributors

- Preserve the local-first privacy model unless the product owner explicitly requests cloud sync.
- Do not add Neon, authentication, or a backend merely to support current local features.
- Do not claim physical camera or phone testing unless it has actually been performed.
- Make changes in small commits and syntax-check the inline JavaScript after editing.
- When editing the single-file app, keep the UI labels, state model, persistence, and displayed units consistent.
- For scrolling, use elapsed-time-based movement rather than a fixed per-frame increment.
- For PWA asset changes, update manifest and service-worker cache version together.
- Update this handoff document whenever architecture, user-facing features, data handling, deployment, or known limitations materially change.
