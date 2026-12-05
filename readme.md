# Flashlight

A mobile-first flashlight PWA with a Samsung One UI-inspired interface.

## Features

- Rear LED torch control where the browser and device expose the camera torch API.
- Screen Light and customizable Color Screen modes.
- SOS mode and a custom tap-to-edit pattern studio.
- Pattern saving, adjustable step duration and a stop control.
- Free 1–100% screen-light brightness slider.
- Flashlight timer with presets and custom durations.
- In-app AMOLED-style AOD screen with a blending torch button.
- Keep Screen On using the Screen Wake Lock API where supported.
- Battery percentage where the browser exposes the Battery Status API.
- Light, Dark, AMOLED and accent customization.
- Installable PWA shell and offline app interface.

## Files

- `index.html` — app interface, styles and application logic.
- `manifest.json` — install metadata and icon reference.
- `sw.js` — service worker for the offline app shell.
- `readme.md` — project information.

Add your own `icon.png` (192×192 or larger square PNG) to the repository root. It is referenced by the HTML and manifest but is intentionally not included in this project commit.

## Hardware and browser limitations

The rear LED requires camera permission and a browser that supports the `torch` video-track constraint, generally on a secure HTTPS origin. Browser and device support varies. The brightness slider controls screen-light brightness; standard web torch APIs generally expose an on/off switch rather than a universal LED intensity control, so actual LED brightness adjustment is not guaranteed.

The AOD is an in-app always-on-style screen, not Android's system AOD. Screen Wake Lock, battery reporting and background operation depend on browser and device support. A PWA cannot add a native Android Quick Settings tile.

## Flash-pattern safety

Custom patterns have a minimum 500 ms step duration to avoid rapid flashing. Flashing lights can affect people with photosensitivity or trigger seizures. Use caution, stop if anyone feels unwell, and never aim a flashing light at someone's eyes.

## Privacy

Camera access is requested only when the user turns on the rear torch. The app does not record, capture or upload photos or video. Pattern and appearance preferences are stored locally in the browser.
