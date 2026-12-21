# SL2T_WebCam

**Status: Research complete, blocked by platform limitations (2026-12-21). Parked, not abandoned.**

Personal accessibility project: can a Windows PC webcam (NexiGo) be the camera input for Gboard Sign-to-Text (SL2T) on a Pixel 11 Pro XL, so signing toward the desktop works without repositioning the phone? The intended design is wireless: webcam on the PC, video over the local network to the phone, phone phone stays on wireless ADB and scrcpy.

## Determination: NO-GO under current constraints
- A streamed Windows webcam cannot be registered as a camera for Gboard without `android.permission.CREATE_VIRTUAL_DEVICE`, which only hidden system roles hold. No PC-side software changes that.
- scrcpy has no PC-to-phone camera channel (its camera mode and video flow go phone to PC).
- The Pixel 11 Pro XL does not declare external camera support and lists only its 2 built-in cameras, so a USB webcam on the phone is practically ruled out too (not tested with real hardware).
- Practical option today: phone on a stand beside the webcam, existing scrcpy workflow.

Baseline: Android 17 (patch 2026-12-05), Gboard 18.8.4, [scrcpy v5.1](https://github.com/Genymobile/scrcpy/releases/tag/v5.1).

## Documents
- [docs/research/feasibility-report.md](docs/research/feasibility-report.md): objective, intended architecture, findings with sources, Android permission barriers, device diagnostics, candidate evaluation, verified vs inferred vs untested.
- [docs/research/scrcpy-aosp-source-report.md](docs/research/scrcpy-aosp-source-report.md): detailed scrcpy and Android source review with commit references.
- [docs/REOPENING.md](docs/REOPENING.md): dated technical baseline, conditions that would justify reopening, outstanding questions and validation steps.

## Project rules
- Documentation and read-only research only until Maverick clears further work. No development or device testing is in progress.
- No root, no bootloader unlock, no custom ROM, no privileged permission bypass, no experimental installation without approval.
- Camera traffic would stay on the local network; no recordings without authorization.
- Keep device identifiers (serials, IP addresses, network details) out of this repository.
- Evidence tags: Verified, Documented limitation, Inference/hypothesis, Untested.
