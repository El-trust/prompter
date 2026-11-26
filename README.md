# Prompter Studio

A mobile-first, installable teleprompter and camera recording Progressive Web App (PWA).

**Live app:** https://prompter-pmxk.onrender.com

## Start here

- [Complete project handoff](PROJECT_HANDOFF.md) — architecture, implemented features, workflows, data model, deployment details, known limitations, and regression checklist.
- [PWA manifest](manifest.webmanifest)
- [Service worker](sw.js)
- [Main application](index.html)

## Current capabilities

- Teleprompter editor, script library, import/export, and local autosave.
- Camera preview, front/rear switching, mirror preview, and microphone capture.
- Browser-based video recording, local recording library, preview, and download.
- Adjustable scrolling pace and text size, pause/resume, and reset.
- Optional voice-follow and screen wake lock where browser APIs are supported.
- Installable standalone PWA with an offline app shell.

## Run locally

This is currently a static web application. Serve the repository root over localhost or HTTPS. Camera access and service-worker installation require a secure context (localhost is treated as secure by modern browsers).

## Important

Scripts, settings, and video recordings are stored locally in the browser on the device. There is no account synchronization or cloud media backup. Download important videos and export script backups.

See [PROJECT_HANDOFF.md](PROJECT_HANDOFF.md) before making architectural or workflow changes.
