# Abilin

Abilin is the recording application of a four-geophone field recorder: four SM-24 geophones on an AD7606
converter, read by a Raspberry Pi 4. It connects to the Pi over Wi-Fi, shows the four signals live, and saves
each recording with the operator's time-stamped notes, such as valve operations. The Pi keeps its own master
copy of every sample.

Abilin recorded the field tests of a study on detecting buried water-pipe leaks with a four-geophone surface
cluster (paper in preparation). The Windows version recorded the leak tests of 2–4 December 2026, and the
Android version the hammer-tap tests of 1 December 2026.

## Download

Release [v2026.11.27](https://github.com/suranga-hub/abilin/releases/tag/v2026.11.27):

| App | File | Runs on |
|---|---|---|
| Abilin 1.5.3 for Windows | [Abilin_1.5.3_Windows.zip](https://github.com/suranga-hub/abilin/releases/download/v2026.11.27/Abilin_1.5.3_Windows.zip) (82 MB) | Windows 10 or 11, 64-bit |
| Abilin 1.6.3 for Android | [Abilin_1.6.3.apk](https://github.com/suranga-hub/abilin/releases/download/v2026.11.27/Abilin_1.6.3.apk) (1.1 MB) | Android 8.0 or later |

## Install and try

**Windows.** Unzip the file, open the folder `Abilin_1.5.3` and run `Abilin.exe`. Nothing is installed and no
Python is needed. The program is not code-signed, so Windows may say that it comes from an unknown publisher:
choose *More info*, then *Run anyway*. When Windows asks, allow Abilin on private networks so that it can reach
the Pi. To try it without a Pi, run `Abilin.exe --demo` (simulated geophones; the demo keeps its data in the
temporary folder).

**Android.** Open the `.apk` on the phone and allow installation from that source when asked. To try it without
a Pi, open the menu and choose *Demo mode (no Pi)*.

**The recorder.** Abilin works with an acquisition agent on the Pi, which both versions can install or update
over SSH from their *Pi* menu. The full user guide is `_internal/README.md` in the Windows folder.

## Checksums (SHA-256)

    33e5be4cb1fb353bfe705bd9c9c2c013dff58a87ef0fe55eb1ed33c887c88420  Abilin_1.5.3_Windows.zip
    6e1658662de75845036242a7e198ccde09d4c0f442526d929d0925eca99a290e  Abilin_1.6.3.apk
