# DigiDolph Jarvis release notes

[App guide](docs/APPS.md) · [Milestones](MILESTONES.md)

Dates use Pakistan time. Entries describe private test builds and their verification status.

## 0.1.17 · 2026-12-21 · Private Lab

- Added an Android microphone check. A physical phone test confirmed that audio was detected and **Talk** worked.
- Updated earlier-question retrieval and handling of corrected and conflicting decisions. Two test sessions confirmed the corrected value on a second client. Everyday follow-ups still fail in some conversations.
- Verified Android and Windows package downloads. An interrupted update resumed in a simulation. Physical upgrades are still unverified.
- Two test turns took 2.65 and 3.35 seconds from speech end to scheduled playback. These measurements exclude the phone speaker.

### Known issues

Speech recognition can end before the speaker finishes or transcribe the wrong words. Wake phrases are unreliable. Some ordinary questions receive an unnecessary verification response. Continuous background wake, live operational approvals and production enrollment remain open.

## 0.1.16 · Private Lab

Added native Android audio capture, an alternate microphone option and streamed speech playback. Consecutive turns and cancellation were exercised with simulated input.

## 0.1.15 · Private Lab

Improved enrollment validation and sign-in feedback. Verified registration, session restoration and sign-out with test accounts.

## 0.1.14 · Private Lab

Enabled private connected testing. Keep test credentials and data separate from everyday accounts.

## Earlier development builds

Versions 0.1.9 and 0.1.10 had a startup problem. Skip those builds.
