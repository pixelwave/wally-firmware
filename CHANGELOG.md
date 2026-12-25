# Change history

Releases are listed newest first. Versions are `YYYY.W.R`, from the publication time in Europe/Berlin. The frame installs `wally.ota.bin` and checks `wally.ota.md5`. The USB installer is [pixelwave.github.io/wally-firmware](https://pixelwave.github.io/wally-firmware/).

## 2026.51.4

- Deep sleep follows the 2026.51.1 path. GPIO43 and GPIO6 are not held.
- A frame left awake by 2026.51.2 or 2026.51.3 installs this after a reset.

## 2026.51.3

- Sleep held GPIO43 and GPIO6. Some frames stayed awake and did not fetch a later update until reset.

## 2026.51.2

- Sleep held GPIO43 and GPIO6. Some frames stayed awake and did not fetch a later update until reset.

## 2026.51.1

- Deep sleep does not hold GPIO43 or GPIO6.

## 2026.50.4

- Refresh resets the frame as a fresh install.
- The connect screen says “Press refresh to reset the frame.”

## 2026.50.2

- Refresh clears saved Wi-Fi and opens the connect screen. The update key still retries the portal.

## 2026.50.1

- First firmware tag of week 50. USB installer and OTA image.

## 2026.49.12

- USB installer and OTA image.

## 2026.49.11

- The clock is set from the portal check-in time. SNTP is used only when that time is missing.

## 2026.49.10

- A sleep-drift sample is kept only after the clock has been network time for 20 seconds. A near-zero long sleep is ignored.

## 2026.49.9

- The update key runs the daily check, then the frame sleeps. The sleep key does nothing.
- A frame still on 2026.49.8 stays awake on the update key until it installs this release.

## 2026.49.8

- Clock drift is learned at sleep time.

## 2026.49.7

- USB installer and OTA image.

## 2026.49.6

- USB installer and OTA image.

## 2026.49.5

- USB installer and OTA image.

## 2026.49.4

- USB installer and factory image.

## 2026.49.3

- USB installer and OTA image.

## 2026.49.2

- The firmware logs `fw pre` before the GitHub release request. If that request never returns, the next boot logs `fw died`.

## 2026.49.1

- The release list is requested first, retried three times, and then the frame sleeps.
- This replaces 2026.48.15, which could stop inside that request.

## 2026.48.15

- Reading the GitHub release list could stop the frame. Install 2026.49.1 or newer.

## 2026.48.14

- USB installer and OTA image.

## 2026.48.13

- USB installer and OTA image.

## 2026.48.12

- USB installer and OTA image.

## 2026.48.11

- USB installer and OTA image.

## 2026.48.10

- USB installer and OTA image.

## 2026.48.9

- USB installer and OTA image.

## 2026.48.8

- USB installer and OTA image.

## 2026.48.7

- A check-in can include a `trace` of the wake, the picture decision, and the sleep.

## 2026.48.6

- USB installer and OTA image.

## 2026.48.5

- USB installer and OTA image.

## 2026.48.4

- USB installer and OTA image.

## 2026.48.3

- USB installer and OTA image.

## 2026.48.2

- USB installer and OTA image.

## 2026.48.1

- Versions are `YYYY.W.R`, from the publication time in Europe/Berlin.

## 26.11.22

- Last release tagged with the publication date. Later tags use `YYYY.W.R`.
