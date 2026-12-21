# Reopening the project

Status: **parked, not abandoned.** Research is complete and blocked by platform limitations (2026-12-21). Findings are in [research/feasibility-report.md](research/feasibility-report.md).

## Technical baseline (2026-12-21)
Compare any future version against this table before deciding anything has changed.

| Component | Baseline on 2026-12-21 | How it was obtained |
|---|---|---|
| Phone | Pixel 11 Pro XL | `getprop ro.product.model` |
| Android | 17 (SDK 37), security patch 2026-12-05 | `getprop` |
| Gboard | 18.8.4.1022711984 (versionCode 176125094), updated system app, not privileged, normal `CAMERA` permission | `dumpsys package com.google.android.inputmethod.latin` |
| Pixel external camera support | `android.hardware.camera.external` not declared; 2 internal cameras only | `pm list features`, `dumpsys media.camera` |
| Virtual devices | 0 active | `dumpsys virtualdevice` |
| scrcpy | v5.1, released 2026-12-11, short commit 3d624f8; installed server SHA-256 `7ADB82C9634E015DF3B34D7EEF44A2A0FDE4CD2A5D302A886E438E47F15C1739` matched the release asset | release page, local hash |
| adb | platform-tools 37.0.4-17106620 | `adb version` |
| Windows | Windows 11 (build 10.0.26300) | OS |
| Android source reference | AOSP main and an Android 17 commit set (see report section 3) | android.googlesource.com |
| Google SL2T documentation | Pixel Phone Help, undated; DeepMind post 2026-08-12 | see report section 3 |

## Conditions that justify reopening
Reopen if any of these becomes true (check the stated evidence, do not rely on announcements):
1. **Android exposes user-authorized virtual camera registration**, for example `CREATE_VIRTUAL_DEVICE` (or its replacement) becomes grantable to ordinary apps, a public `createVirtualCamera`-style API appears, or the b/489071771 ownership-check change lands in a way that lets a user-installed app own a virtual camera.
2. **Gboard SL2T supports external or virtual cameras**, for example a camera picker, release notes naming external or USB cameras, or evidence that it accepts a non-front camera.
3. **scrcpy introduces PC-to-Android camera forwarding**, for example a release note or merged feature for host-to-device camera input (PR #7140 is PC-side output and does not count).
4. **Google introduces native desktop SL2T or a supported integration API**, for example a Windows or web version of sign-to-text, or a documented API or intent for supplying video frames.
5. **New evidence contradicts the current findings**, for example a reproducible case where a non-privileged app obtains a virtual camera on a stock Pixel, or the Pixel exposing an external camera in `dumpsys media.camera` with a real UVC device.

## Evidence reviewed since parking
- 2026-12-21: 2024 YouTube USB webcam demonstration (UniqueTutorials). Uses a dedicated USB Camera app over OTG, not Camera2 exposure; does not meet any reopening condition. See report section 8.

## Outstanding questions
- How does Gboard SL2T choose its camera (lens facing, default-device context, acceptance of virtual or external cameras)?
- Does a virtual camera belonging to a virtual device appear to apps running on another display or the default device (Android 17 camera service visibility rules)?
- Does Android 16 filter companion profiles the same way as Android 17?
- Would the Pixel enumerate a real UVC webcam despite not declaring `camera.external`?
- What does the b/489071771 ownership-check change finally allow, and in which release?

## Recommended validation steps if a condition changes
Rules: stay read-only until Maverick approves each step; no root, no bootloader unlock, no privileged permission bypass, no experimental installs without approval; keep device identifiers and network addresses out of the repository.
1. **Re-read the baseline**: re-run the read-only queries listed in the table (properties, `pm list features`, Gboard package info, `dumpsys virtualdevice`, filtered `dumpsys media.camera`) and diff against the baseline. Record only camera-related lines.
2. **Re-check sources for the specific condition**: the AOSP files in report section 3 (`VirtualCameraService.cc`, `VirtualDeviceManagerService.java`, `AndroidManifest.xml`, `roles.xml`), the public `VirtualDeviceManager` and `Manifest.permission` references, the Pixel Phone Help page and Gboard release notes, and scrcpy releases, issues and PRs.
3. **Cross-validate**: have a second reviewer confirm each critical claim from primary sources before changing the determination.
4. **Document before building**: update the feasibility report determination and this baseline, then ask Maverick for explicit clearance.
5. **Only then** propose a small proof of concept (for example, if a supported virtual camera API appears: stream the NexiGo from Windows to a companion app and check whether Gboard lists or uses the camera). Development and device testing need separate approval.

## Practical option today
Place the phone on a stand beside the webcam and keep the existing scrcpy workflow. No engineering is needed.

## Hardware observation, 2026-12-21 (read-only)

Maverick attached a USB webcam (NexiGo N960E class, FHD) to the Pixel 11 Pro XL over OTG. The "USB Camera" Play Store app streams it correctly, so the app carries its own UVC driver.

Read-only check while the webcam was attached and working in that app:

- `dumpsys media.camera`: still 2 camera devices (both normal, back/front). No third camera ID appeared.
- No `android.hardware.camera.external` feature declared.
- 0 active virtual devices.

Conclusion: Android does not expose the webcam through Camera2, so Gboard SL2T cannot use it. This confirms the earlier assessment (dedicated-app access only). No reopening condition is met; the project stays parked. Device identifiers (USB vendor/product IDs, bus paths) were deliberately not recorded here.

The app also offers an IP camera server and live push. Those send video to other devices; they do not feed Gboard on the phone.

## User-side checks and feedback, 2026-12-21

- Gboard settings check: Maverick looked through Gboard on the Pixel 11 and found no SL2T-specific options, only general Gboard settings. There is no user-facing way to choose a camera or an external source for SL2T.
- Feedback sent: Maverick sent feedback to Google through Gboard asking for external camera support (not only the phone cameras). The wording and account details are deliberately not recorded here.

Reopening trigger: a Gboard or Android release note, or a Gboard setting, that adds external camera support for SL2T. Re-check the baseline table above when a new Gboard or Android build arrives.
