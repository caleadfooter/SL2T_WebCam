# Research report: PC webcam as camera input for Gboard Sign-to-Text (SL2T) on Pixel 11

Status: research only. No installs, device changes or code changes were made. Development, testing and deployment remain on hold.
Evidence tags: **V** verified (source named), **DL** documented limitation, **H** engineering hypothesis, **U** unverified.
Sources: Radar (docs and web), Senior Developer (AOSP and scrcpy source), Eagle (independent cross-check), Atlas (consolidation).

## 1. Executive feasibility summary
**Verdict: NO-GO for a non-root way to make a streamed Windows webcam appear as a camera to Gboard Sign-to-Text.**
- SL2T is the Sign Language to Text feature of Google Gboard on Pixel 11 / Pixel 10 series (V: Pixel Phone Help). It is not a standalone app, so there is no third-party API to feed it video.
- Android's only supported way to present a camera that is not built in (a virtual camera) requires the permission `android.permission.CREATE_VIRTUAL_DEVICE`, held only by hidden system roles. A normal app cannot obtain it (V, see section 6).
- scrcpy's camera feature goes the opposite way (phone camera to PC), and its virtual display is not a virtual device (V).
- Two things remain open and could still allow a different, non-streaming route: whether the Pixel exposes an external USB (UVC) camera to apps, and whether Gboard would use it (both U).

## 2. Verified technical findings
| # | Finding | Tag | Source |
|---|---|---|---|
| 1 | Gboard sign-to-text asks the user to position the phone so the front camera sees hands, upper body and face; needs Gboard camera permission; Pixel 11 or Pixel 10 series (not 10a), en-US/en-CA, ASL to English | V | https://support.google.com/pixelphone/answer/17468449 |
| 2 | Pose tracking runs on the phone (MediaPipe Holistic); only 2D key points go to Google servers for translation; video is documented as not sent. The feature is therefore not fully local | V (Google statement) | https://deepmind.google/blog/putting-sign-language-ai-into-users-hands/ |
| 3 | Virtual camera registration rejected unless caller holds CREATE_VIRTUAL_DEVICE | V (Radar, Senior Developer, Eagle) | frameworks/av/services/camera/virtualcamera/VirtualCameraService.cc (AOSP main) |
| 4 | CREATE_VIRTUAL_DEVICE has protection `internal|role`; granted to hidden roles (Automotive Projection, App Streaming, Nearby Device Streaming); the Computer role does not include it | V (Eagle) | frameworks/base core/res/AndroidManifest.xml; PermissionController roles.xml |
| 5 | The permission is not in the public Manifest.permission reference; the public VirtualDeviceManager API lists no create calls, only `isVirtualCameraSupported()` (new in the Android 17 line) | V (Radar) | developer.android.com reference pages |
| 6 | Companion profiles COMPUTER, APP_STREAMING, NEARBY_DEVICE_STREAMING, AUTOMOTIVE_PROJECTION are "Not for use by third-party applications" | V (Radar) | Manifest.permission reference |
| 7 | VirtualDeviceManagerService profile allowlist excludes COMPUTER (verified on main by Eagle and on an Android 17 commit by Senior Developer; Android 16 parity not verified) | V (main, Android 17), U (Android 16) | VirtualDeviceManagerService.java |
| 8 | scrcpy v5.1 `--new-display` calls DisplayManager.createVirtualDisplay directly; no VirtualDeviceManager call or camera registration in the traced path | V | scrcpy v5.1 server/.../video/NewDisplayCapture.java L232; wrappers/DisplayManager.java L160 |
| 9 | scrcpy `--video-source=camera` mirrors the phone's camera to the PC. `--camera-facing=external` means a camera attached to the phone, not a PC camera | V | scrcpy doc/camera.md |
| 10 | AOSP external USB webcams work through Camera2 only on devices that enable the optional external-camera HAL; AOSP says it is not designed for high-resolution, high-speed streaming | V / DL | https://source.android.com/docs/core/camera/external-usb-cameras |

## 3. Repository and documentation references
scrcpy: latest stable v5.1, released 2026-12-11, short commit 3d624f8 (full SHA not recovered). Maverick's installed scrcpy-server SHA-256 7ADB82C9634E015DF3B34D7EEF44A2A0FDE4CD2A5D302A886E438E47F15C1739 matches the v5.1 release asset (V, Senior Developer); a copy of his folder is at C:\Users\maverick\Projects\scrcpy.
- #241: maintainer says app_process cannot get camera permission. #5694 (webcam on Windows) and #5796 (OBS plugin) are not PC-to-phone; PR #7140 (OBS virtual-camera output) is open, not in v5.1. No closed or declined PC-to-Android injection request found (V: searched; not exhaustive).
- scrcpy channels: ADB-tunnel sockets for video, audio and control; media flows device to host; the control channel carries input and events only (doc/develop.md, ControlMessage.java, v5.1).
- Android 17 source: VirtualDeviceManager.createVirtualDevice annotated CREATE_VIRTUAL_DEVICE (frameworks/base commit 5a035b2ae7fceb7a43738f3de1720ae332a05326); VirtualDeviceManagerService enforces it, needs a caller-owned association and an accepted profile (commit 81eb70ec725d496360d557040a03e62c12cc6e45; allowlist: AUTOMOTIVE_PROJECTION, APP_STREAMING, NEARBY_DEVICE_STREAMING, VIRTUAL_DEVICE; COMPUTER absent).
AOSP: android.googlesource.com frameworks/av (virtualcamera), frameworks/base (companion/virtual), packages/modules/Permission (roles).

## 4. Candidate architectures
| Option | Result | Why |
|---|---|---|
| A. Existing scrcpy | Not possible | Camera mode is phone to PC; virtual display is not a virtual camera (V) |
| B. scrcpy extension | Blocked | The scrcpy server runs as the adb shell user. A new camera source would still need the virtual camera permission or a camera provider Gboard accepts. No evidence the shell user holds CREATE_VIRTUAL_DEVICE (U) |
| C. Own Windows + Android companion app | Blocked | Needs CREATE_VIRTUAL_DEVICE (hidden role permission) to register a virtual camera (V) |
| D. Native external camera (USB webcam on the phone) | Open, unverified | Possible only if Pixel declares external camera support and Gboard uses it (U). Single USB-C port shared with charging (V general) |
| E. Supported SL2T API | None found | No developer API, intent or camera picker (V: not found) |
| F. Other non-root routes | None found | WebRTC/RTSP/OBS Virtual Camera give the phone or PC a stream, not an Android camera device (H) |

OBS Virtual Camera is Windows-only (V). USB/IP clients for Android were not found; they would also need installs and a kernel client (U).

## 5. Architecture diagram
```
NexiGo webcam -> Windows PC -> (LAN stream: WebRTC/RTSP/custom)
                                      |
                                      v
                          Pixel: companion app
                                      |  needs CREATE_VIRTUAL_DEVICE
                                      X  (hidden system role; blocked for normal apps)
                                      v
              Android virtual camera -> Gboard Sign-to-Text (front camera only documented)
Only open branch (unverified): NexiGo -> USB-C OTG -> Pixel external camera HAL -> Gboard
```

## 6. Android security and permission analysis
- Virtual camera registration is gated by CREATE_VIRTUAL_DEVICE (V). The permission is `internal|role`, granted only through hidden roles tied to companion profiles that are marked not for third-party apps (V). Do not attempt to bypass this; the constraints forbid rooting, unlocking or permission bypass.
- A code comment in the Android 17 release branch (b/489071771, reported by Senior Developer's log) says the permission check will be replaced by an ownership check. Eagle could not find it on AOSP main. Status: single-source, **U**. If Google later makes virtual cameras available to the app that created the virtual device, a companion app would still need to create a virtual device first (blocked by the same hidden profiles).
- Camera permission: Gboard uses the ordinary runtime camera permission (V: Help page). Whether Gboard has any extra privilege on the camera path is U.
- The camera privacy indicator shows whenever an app uses the camera (V). No exception for virtual cameras was found.

## 7. SL2T compatibility assessment
- Camera: front camera only is documented. No camera picker, external camera, virtual camera, resolution or frame-rate requirement is documented (V: not found).
- Gboard's selection logic (lens facing, default-device context) cannot be verified from public sources (U). It would need phone-side evidence.
- scrcpy virtual display: Gboard in a scrcpy virtual display runs in the default device context (V for how the display is created; H that the camera list is therefore the phone's normal cameras). A virtual camera tied to a different virtual device would not be visible there even if one existed (H2, U at source level).

## 8. Performance and accessibility considerations
- No source gives the input resolution or frame rate Gboard processes, so 1080p60 cannot be tied to a requirement (U).
- Hand, finger and face visibility needs good framing; Google's help page stresses the front camera view of hands, upper body and face (V).
- Any stream route adds encode/decode latency and compression artifacts; none can be assessed without a working camera path (H).
- Translation is done on Google servers using key points, not video (V). The "no cloud processing" constraint cannot be met by SL2T itself; this is Google's design.

## 9. Technical blockers and unresolved questions
Blockers: B1 CREATE_VIRTUAL_DEVICE is system-role only; B2 no public SL2T input API; B3 Gboard camera choice undocumented.
Open: Android 16 allowlist parity, full v5.1 commit SHA, camera-ID visibility by device in the exact Android 17 CameraService (all U); does the Pixel 11 Pro XL declare `android.hardware.camera.external`; does Gboard enumerate external cameras; is the Virtual Device Manager enabled on the phone; the b/489071771 TODO in the Android 17 branch; Android 16/17 profile list parity.
Contradictions resolved: Radar expected the permission to be signature|privileged; Eagle found `internal|role` in the manifest (Eagle's primary-source reading prevails; the conclusion does not change). Senior Developer's claim that Android 16/17 exclude COMPUTER was confirmed on main only.

## 10. Recommended proof-of-concept plan (not cleared; needs Maverick's approval)
P0 (read-only, no changes): on the phone/PC run `adb shell pm list features` (look for camera.external), `adb shell dumpsys package com.google.android.inputmethod.latin` (Gboard version and permissions), optionally `adb shell dumpsys media.camera` (trimmed). Report only camera-related lines.
P1 (only if camera.external is present, needs clearance): hardware test of the NexiGo through a powered USB-C hub on the phone to see if Gboard offers it. This changes the physical setup and cannot also keep wireless charging in place.
P2 (no phone change at all): reposition the phone on a stand beside the webcam, and use scrcpy's existing display mirror only to see the phone screen. This uses existing supported features and is the only option that works today.
Separate alternative, not a replacement: running a PC-side sign recognition product on the webcam. Different product, different accuracy.

## 11. Phone checks (run 2026-12-21, read-only, approved by Maverick)
Run with the platform-tools `adb.exe` (37.0.4, same version as the running server) bundled in the local scrcpy folder: `getprop` (4 build properties), `pm list features`, `dumpsys package` for Gboard, `dumpsys virtualdevice`, and a filtered `dumpsys media.camera`. Nothing was installed, changed, or plugged in. Device serial/address and unrelated package lists are not recorded.

| Check | Result |
|---|---|
| Device / OS | Pixel 11 Pro XL, Android 17 (SDK 37), security patch 2026-12-05 |
| `android.hardware.camera.external` | **Not declared.** Declared camera features: camera, camera.any, camera.front, camera.autofocus, camera.concurrent, level.full, capabilities (manual sensor, manual post processing, raw), flash |
| `android.hardware.usb.host` | Declared (USB host mode exists) |
| `android.software.companion_device_setup` | Declared |
| Camera devices seen by the camera service | **2**, both internal HAL devices: back and front. No external camera device |
| Gboard | version 18.8.4 (versionCode 176125094), installed from Play as an updated **system app** in the product partition, **not** a privileged app; holds the normal `android.permission.CAMERA` |
| `dumpsys virtualdevice` | 0 active virtual devices |

What this establishes: the Pixel does not declare Android's external-camera feature, and the camera service lists only the built-in front and back cameras. Gboard is a normal system app using ordinary camera permission, so it sees the same cameras any app sees.
What it does not establish: whether a UVC webcam plugged in would be enumerated anyway (not tested; the missing feature flag makes it unlikely), and how Gboard chooses between cameras (still unverified; Google documents only the front camera).

## 12. Determination (updated 2026-12-21, after the full source report and the phone checks)
| Route | Determination | Confidence | Basis |
|---|---|---|---|
| Streamed Windows webcam registered as a virtual camera for Gboard SL2T (companion app, WebRTC/RTSP, OBS Virtual Camera) | **NO-GO** | High | Android 17 source: `CREATE_VIRTUAL_DEVICE` is required and held only by hidden system roles; the PC companion profile cannot create virtual devices; 0 virtual devices on the phone |
| scrcpy as the transport (camera or virtual display) | **NO-GO** | High | scrcpy v5.1 media flows phone to PC only; `--new-display` is a plain VirtualDisplay |
| NexiGo USB webcam plugged into the Pixel | **NO-GO (practically)** | Moderate to high | Pixel does not declare `camera.external` and exposes only 2 internal cameras; Google documents only the front camera for Gboard. Not tested with a real UVC device |
| Phone on a stand beside the webcam, existing scrcpy workflow | **GO** | High | No engineering needed |
| PC-side sign recognition product on the webcam (separate product, not SL2T) | **Optional alternative** | n/a | Needs its own evaluation |

Open and unverified: how Gboard selects its camera; camera visibility by device in Android 17 CameraService; Android 16 profile parity; the b/489071771 ownership-check comment (single source, could change the permission model in a future release).
Maverick makes the final decision. Nothing was implemented.

## 13. Clarification: the PC as the bridge (owner, 2026-12-21)
The intended design is that the NexiGo stays on the Windows PC (so its drivers are never needed on Android) and the PC sends video to the phone over the network. That is the "streamed webcam" route already evaluated above, so the determination does not change.
- Capture on the PC is easy: the NexiGo is a normal Windows camera, and OBS Virtual Camera, WebRTC or RTSP can carry it. Compression and latency are the only cost.
- The blocker is the last hop, on the phone: Gboard reads only cameras the Android camera service lists (2 built-in cameras today). Adding a camera for a received stream means registering a virtual camera, which needs `CREATE_VIRTUAL_DEVICE` (hidden system roles only) and a virtual device (0 exist; the PC companion profile cannot create one). No driver or transport choice on the PC side removes this.
- scrcpy cannot be the bridge: its video channel is phone to PC, and its control channel carries input only.
- Only ways around it need a different phone-side authority (a system or privileged app, root, or Google adding a supported path), all excluded by the project rules or outside our control.

