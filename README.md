<p align="center">
  <img src="assets/logo.png" alt="ZonePilot" width="420">
</p>

<p align="center"><b>Table-level service analytics for restaurants, using the cameras they already have.</b></p>

---

> **Proprietary product, pilot stage.** This repository is a public overview only.
> Source code, models and technical documentation are private.

## The problem

During a busy shift, managers don't know which tables are waiting, which have been served, and which need to be cleared. Delays turn into lost covers and bad reviews, and nobody has the numbers to fix them afterwards.

## What ZonePilot does

- **Live table status:** empty, waiting for service, served, needs clearing. Shown on a browser dashboard built for quick glances on a tablet.
- **Delay alerts:** flags tables that have waited longer than the restaurant's own service targets.
- **Multi-camera monitoring:** works with existing IP cameras. If a camera drops out, the dashboard says so instead of showing wrong data.
- **Reports:** service times, peak hours, and weekly/monthly trends for management.
- **POS-ready:** can be checked against order and payment events.

## Privacy by design

- Runs **on the restaurant's own computer**. Footage never leaves the premises and the dashboard works offline.
- **No video recording** during normal operation.
- **No face recognition, no identity tracking, no per-employee scoring.** Metrics are counted per table and per visit, not per person.
- Camera view is PIN-protected, and detected people are blurred.

## Status

| | |
|---|---|
| Stage | Pilot development (2026–) |
| Platform | Windows, macOS and Linux installers, plus a pre-configured mini PC |
| Built with | Python, on-device computer vision, offline web dashboard |

Demo video and screenshots coming soon.

## Contact

Interested in a pilot, or reviewing the work for a role? Contact **Ahmet Akif Öcal**: [akif@ahmetakifocal.com](mailto:akif@ahmetakifocal.com).
A live demo can be arranged on request.

---

<sub>© 2026 Ahmet Akif Öcal. ZonePilot, its name, logo and software are proprietary. All rights reserved.</sub>
