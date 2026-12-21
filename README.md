# SL2T_WebCam

Personal accessibility project: could a PC webcam be the camera input for Gboard Sign-to-Text (SL2T) on a Pixel 11, so signing toward the desktop webcam works without repositioning the phone?

## Status (determination updated 2026-12-21)
Research only. Development, testing and deployment are on hold until the owner clears them.

**Finding:** a non-root way to present a streamed Windows webcam to Gboard SL2T as a camera is blocked. Android's virtual camera registration needs `android.permission.CREATE_VIRTUAL_DEVICE`, which only hidden system roles hold, and scrcpy has no PC-to-phone camera channel. The one open route is a USB webcam plugged into the phone, if the Pixel supports external cameras and Gboard accepts one (unverified).

## Documents
- [docs/research/feasibility-report.md](docs/research/feasibility-report.md): consolidated feasibility report (verified findings, candidate comparison, diagram, Android security analysis, blockers, proof-of-concept plan, Go/No-Go).
- [docs/research/scrcpy-aosp-source-report.md](docs/research/scrcpy-aosp-source-report.md): detailed scrcpy and Android source review with commit references.

## Rules for this project
- Read-only research until cleared. No rooting, no bootloader unlock, no custom ROM, no bypassing camera permissions.
- Camera traffic stays on the local network; no recordings without authorization.
- Evidence tags in reports: Verified, Documented limitation, Engineering hypothesis, Unverified assumption.

