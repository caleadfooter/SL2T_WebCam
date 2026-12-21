# Feasibility report: PC webcam as camera input for Gboard Sign-to-Text (SL2T)

**Status: Research complete, blocked by platform limitations (as of 2026-12-21).** The project is parked, not abandoned. See [../REOPENING.md](../REOPENING.md) for what would justify reopening it and how to re-validate.

Research was read-only: documentation, public source code and read-only device queries. Nothing was installed, modified or tested on the phone beyond those queries. Evidence tags: **V** verified (source named), **DL** documented limitation, **H** inference / engineering hypothesis, **U** untested or unverified.
Sources: Radar (documentation and web), Senior Developer (Android and scrcpy source), Eagle (independent cross-check), Atlas (consolidation).

## 1. Objective and intended architecture
Objective: let sign-language input for Gboard SL2T come from the NexiGo USB webcam on the Windows 11 desktop, so signing toward the monitor works without moving the phone. The phone stays wireless (wireless ADB, scrcpy virtual display, wireless charger). This is an accessibility and productivity project, not video calling.

Intended wireless architecture (a concept, never an implementation):
```
NexiGo webcam -> Windows PC (drivers stay on Windows)
      |  local network stream (e.g. WebRTC / RTSP / custom)
      v
Pixel 11 Pro XL: companion component
      |  needs: register a virtual camera  -> requires CREATE_VIRTUAL_DEVICE
      X  BLOCKED: hidden system roles only
      v
Android camera service -> Gboard Sign-to-Text -> text
```
A direct USB webcam on the phone was also considered; the PC-as-bridge design above was preferred because Android would not need the webcam's drivers.

## 2. Determination
**NO-GO under the current project constraints** (no root, no bootloader unlock, no custom ROM, no privileged permission bypass, no unapproved installs).

| Route | Determination | Confidence | Basis |
|---|---|---|---|
| Streamed Windows webcam registered as a virtual camera for Gboard (companion app, WebRTC/RTSP, OBS Virtual Camera) | NO-GO | High | `CREATE_VIRTUAL_DEVICE` required, held only by hidden system roles; the PC companion profile cannot create virtual devices; 0 virtual devices on the phone |
| scrcpy as the transport (camera or virtual display) | NO-GO | High | scrcpy v5.1 media flows phone to PC only; `--new-display` is a plain VirtualDisplay |
| NexiGo USB webcam plugged into the Pixel | Practically NO-GO | Moderate to high | Pixel does not declare `camera.external`; camera service lists only the 2 built-in cameras; Gboard documents only the front camera. Not tested with a real UVC device |
| Phone on a stand beside the webcam (existing scrcpy workflow) | GO, no engineering | High | n/a |
| PC-side sign recognition product (separate product, not SL2T) | Optional alternative | n/a | Would need its own evaluation |

## 3. Findings with sources
| # | Finding | Tag | Source |
|---|---|---|---|
| 1 | Gboard sign-to-text asks the user to position the phone so the front camera sees hands, upper body and face; needs Gboard camera permission; Pixel 11 or Pixel 10 series (not 10a), en-US/en-CA, ASL to English | V | https://support.google.com/pixelphone/answer/17468449 |
| 2 | Pose tracking runs on the phone (MediaPipe Holistic); only 2D key points go to Google servers for translation; video documented as not sent. SL2T is therefore not fully local | V (Google statement) | https://deepmind.google/blog/putting-sign-language-ai-into-users-hands/ |
| 3 | Virtual camera registration is rejected unless the caller holds `CREATE_VIRTUAL_DEVICE` | V (3 reviewers) | frameworks/av/services/camera/virtualcamera/VirtualCameraService.cc (AOSP main; Android 17 branch read by Senior Developer) |
| 4 | `CREATE_VIRTUAL_DEVICE` has protection `internal|role`; granted to hidden roles (Automotive Projection, App Streaming, Nearby Device Streaming); the Computer role does not include it | V | frameworks/base core/res/AndroidManifest.xml; PermissionController roles.xml |
| 5 | The permission is not in the public Manifest.permission reference; public VirtualDeviceManager lists no create calls, only `isVirtualCameraSupported()` (new in the Android 17 line) | V | developer.android.com VirtualDeviceManager and Manifest.permission references |
| 6 | Companion profiles COMPUTER, APP_STREAMING, NEARBY_DEVICE_STREAMING, AUTOMOTIVE_PROJECTION are "Not for use by third-party applications" | V | Manifest.permission reference |
| 7 | `createVirtualDevice` is annotated `CREATE_VIRTUAL_DEVICE` and the service requires a caller-owned association and an accepted profile; allowlist is AUTOMOTIVE_PROJECTION, APP_STREAMING, NEARBY_DEVICE_STREAMING, VIRTUAL_DEVICE; COMPUTER absent | V (main and an Android 17 commit), U (Android 16) | frameworks/base commits 5a035b2ae7fceb7a43738f3de1720ae332a05326 and 81eb70ec725d496360d557040a03e62c12cc6e45 |
| 8 | scrcpy v5.1 `--new-display` calls `DisplayManager.createVirtualDisplay` directly; no VirtualDeviceManager call or camera registration in the traced path | V | scrcpy v5.1 server `video/NewDisplayCapture.java` L232, `wrappers/DisplayManager.java` L160 |
| 9 | `--video-source=camera` mirrors the phone's camera to the PC; `--camera-facing=external` means a camera attached to the phone | V | scrcpy doc/camera.md |
| 10 | scrcpy video, audio and control use ADB-tunnel sockets; media flows device to host; the control channel carries input and events only | V | scrcpy doc/develop.md, ControlMessage.java (v5.1) |
| 11 | scrcpy issues: #241 maintainer says app_process cannot get camera permission; #5694 (webcam on Windows) and #5796 (OBS plugin) are not PC-to-phone; PR #7140 (OBS virtual-camera output, PC side) is open and not in v5.1 | V | GitHub issues and PR |
| 12 | AOSP external USB webcams work through Camera2 only on devices that enable the optional external-camera HAL; AOSP says it is not designed for high-resolution, high-speed streaming | V / DL | https://source.android.com/docs/core/camera/external-usb-cameras |

Details of the source reading, with commit references, are in [scrcpy-aosp-source-report.md](scrcpy-aosp-source-report.md).

## 4. Android permission barriers
- Registering a virtual camera needs `CREATE_VIRTUAL_DEVICE`, which is `internal|role` and reachable only through hidden system roles tied to companion profiles marked not for third-party apps (V). A virtual device must be created first, and the PC (COMPUTER) profile cannot create one (V).
- Camera access for Gboard is the ordinary runtime camera permission (V); Gboard is a system app but not a privileged app on this phone (V, section 5).
- The camera privacy indicator shows whenever an app uses the camera; no exception for virtual cameras was found (V).
- Project rules forbid bypassing these barriers (root, bootloader unlock, custom ROM, permission bypass).
- A code comment in the Android 17 release branch (b/489071771, seen in Senior Developer's worker log, not found by Eagle on AOSP main) says the permission check will be replaced by an ownership check. Status: single source, U. Even then, creating the virtual device would remain gated by the same hidden profiles.

## 5. Device diagnostics (read-only, 2026-12-21, approved by Maverick)
Queries used: `getprop` (4 build properties), `pm list features`, `dumpsys package` (Gboard), `dumpsys virtualdevice`, filtered `dumpsys media.camera`, using a platform-tools `adb` of the same version as the running server. Device serial, network address and unrelated package lists are deliberately not recorded.

| Check | Result |
|---|---|
| Device / OS | Pixel 11 Pro XL, Android 17 (SDK 37), security patch 2026-12-05 |
| `android.hardware.camera.external` | Not declared. Declared camera features: camera, camera.any, camera.front, camera.autofocus, camera.concurrent, level.full, capabilities (manual sensor, manual post processing, raw), flash |
| `android.hardware.usb.host`, `android.software.companion_device_setup` | Both declared |
| Cameras listed by the camera service | 2 internal devices (back, front); no external camera |
| Gboard | 18.8.4 (versionCode 176125094), updated system app from Play, not privileged, holds the normal `CAMERA` permission |
| Active virtual devices | 0 |

Not established: whether a UVC webcam, if plugged in, would be enumerated anyway (not tested; the missing feature flag makes it unlikely) and how Gboard chooses a camera.

## 6. Candidate evaluation
| Option | Result | Why |
|---|---|---|
| A. Existing scrcpy | Not possible | Camera mode is phone to PC; virtual display is not a virtual camera (V) |
| B. scrcpy extension | Blocked | A new camera source still needs the virtual camera permission or a provider Gboard accepts; scrcpy has no inbound media channel; no evidence the adb shell user holds `CREATE_VIRTUAL_DEVICE` (U) |
| C. Own Windows + Android companion app | Blocked | Needs `CREATE_VIRTUAL_DEVICE` (V) |
| D. Native external camera (USB webcam on the phone) | Practically blocked | `camera.external` not declared, only 2 internal cameras (V); untested with real hardware (U) |
| E. Supported SL2T API | None found | No developer API, intent or camera picker (V: not found) |
| F. Other non-root routes | None found | OBS Virtual Camera is Windows-only; WebRTC/RTSP give the phone a stream, not an Android camera device (V/H). USB/IP clients for Android were not found (U) |

The PC-as-bridge design is option C/F: capture and streaming on the PC side are easy (the NexiGo is an ordinary Windows camera); the blocker is registering the stream as a camera on the phone, which no choice of PC-side software removes.

## 7. Verified, inferred and untested
**Verified (V):** findings 1 to 12 above; the device diagnostics in section 5.
**Documented limitation or inference (DL/H):** virtual-device creation APIs are system-only (inferred from hidden APIs and permission gating; a vendor build could differ); Gboard uses default-device camera context so a virtual camera tied to another virtual device would not be visible in a scrcpy virtual display (H); MediaPipe Holistic probably runs on downscaled frames, so 1080p60 is not a requirement of SL2T (H, undocumented); any stream route adds latency and compression artifacts (H).
**Untested or unverified (U):** how Gboard selects its camera (lens facing, default-device context, acceptance of a virtual or external camera); camera visibility by device ID in the Android 17 camera service; Android 16 profile-allowlist parity; whether a real UVC webcam would be enumerated by the Pixel; the b/489071771 ownership-check change; whether SL2T can be used with a camera resolution or frame rate other than the front camera's.

## 8. Reviewed external evidence: 2024 USB webcam demonstration (2026-12-21)
Reviewed: YouTube "How to connect any Webcam with Android Smartphones and Tablets ?" by UniqueTutorials, uploaded 2024-02-02, 3:21 long (https://www.youtube.com/watch?v=l7phXWW2gKs). Question: is the external webcam reached through a dedicated USB camera app, or through Android's standard Camera2 framework, and does that justify reopening the direct USB webcam question?

What could be verified (V): the page title, the channel description (generic tutorial text, no device or app named), and YouTube's AI-generated summary, which says the video uses an OTG adapter and specific Android settings, then has the viewer "install the USB Camera application and configure the necessary permissions to capture video and photos". No caption text was retrievable and the video was not watched, so the exact app, the phone model and the Android version are not confirmed (U). The AI summary is a secondary source and can be wrong.

Assessment:
- **Access path (H, based on the summary):** a dedicated third-party "USB Camera" app talking to the webcam over USB OTG. That is a UVC driver inside the app (UsbManager plus its own UVC code), not the webcam appearing in Android's camera service. This matches the Android camera team's statement (via Radar) that a UVC webcam needs your own UVC driver in the app unless the device implements the external-camera HAL.
- **Not Camera2 exposure:** nothing in the evidence shows the webcam listed as a Camera2/CameraX camera ID. If it had been, a normal camera app would have worked and no special "USB Camera" app would be needed.
- **Relevance to Gboard SL2T:** none for opening the question. Gboard reads cameras from the Android camera service (documented front camera only); an app-private UVC feed is invisible to Gboard, and the demo gives no phone model, no Android 17 and no Pixel behavior. On this phone `camera.external` is not declared and only 2 internal cameras exist (section 5).
- **Determination:** the direct USB webcam route stays **practically NO-GO**; the project stays parked. This evidence does not meet any reopening condition in [../REOPENING.md](../REOPENING.md); it does confirm that USB webcams on phones normally work only inside dedicated apps.
- **What it would take to change this:** a real UVC webcam attached to the Pixel showing up as a camera ID in `dumpsys media.camera` or in a stock camera app. That needs a hardware test, which is not authorized.

## 9. Performance and accessibility notes
- No source gives the input resolution or frame rate Gboard processes, so the 1080p60 target cannot be tied to a requirement.
- SL2T needs hands, fingers, face and upper body in frame; the Google help page documents the front camera framing.
- Translation happens on Google servers using key points, not video (V), so the project's "no cloud processing" preference cannot be met by SL2T itself.

## 10. Outstanding questions
The open questions and the exact validation steps to run if circumstances change are in [../REOPENING.md](../REOPENING.md).
