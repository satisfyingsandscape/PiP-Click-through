# PiP Click-through

A small Windows utility that lets mouse clicks pass through a browser's Picture-in-Picture (PiP) video window, so you can interact with the window or game underneath it.

## Download

1. Open [Releases](https://github.com/satisfyingsandscape/PiP-Click-through/releases).
2. Download `PiPClickThrough-v1.0.7-win-x64.exe`.
3. Run the downloaded executable.

The download is a **single standalone executable**. No ZIP extraction, separate runtime, or installation is needed.

**Platform:** Windows 10/11 (64-bit). macOS and Linux are not supported.

## Supported browsers

- Opera and Opera GX (including its `Picture in Picture` window-title variant).
- Google Chrome
- Mozilla Firefox

PiP detection uses browser-specific window properties. Opera GX detection accepts additional Chromium window-class variants and checks multiple PiP indicators because its window styles can differ from Chrome. Browser updates or unusual window layouts may still affect detection.

## Features

- Make the detected PiP window click-through.
- Detect Opera GX, Opera, Google Chrome, and Firefox PiP windows.
- Prevent multiple copies of the app from running at the same time.
- Keep one up-to-date Start Menu shortcut and clean up stale shortcuts from older copies.
- Keep the PiP window always on top.
- Toggle click-through with `Ctrl + Alt + P`.
- Control the app from the Windows notification-area (system tray) icon.
- Restore normal mouse input, restart, or exit from the tray menu.
- Optionally start the app with Windows.

The app does not capture, crop, or modify the video.

## How to use

1. Open a video in one of the supported browsers and switch it to Picture-in-Picture mode.
2. Run `PiPClickThrough-v1.0.7-win-x64.exe`.
3. Right-click its icon in the notification area and choose **Find PiP window**.
4. If Opera GX is not detected, choose **Copy Opera GX window diagnostics** and share the copied report when requesting support.
5. Choose **Enable click-through**.
6. Use **Restart** in the tray menu to relaunch the app, or **Exit** to close it.
7. Press `Ctrl + Alt + P` or choose **Restore mouse input** to turn click-through off again.

If the wrong window is detected, or the video flickers or disappears, disable click-through and report the browser and its version.

## Credits and contact

Developed with assistance from **ChatGPT (GPT-6)**, an AI model by OpenAI.

Discord: **@ozo_tls**

## License

No open-source license has been specified. All rights are reserved by default. Contact the project owner before reusing or redistributing the project.
