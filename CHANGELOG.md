# DigiDolph Jarvis release notes

[App guide](docs/APPS.md) · [Milestones](MILESTONES.md)

Dates use Pakistan time. Entries describe private test builds and their verification status.

## 0.1.19 · 2026-12-22 · Private Lab

The signed Android update and matching private service are available for physical testing. Both Android and Windows installer downloads matched the build records.

- Android now supports on-device speech recognition with multilingual Base and Small packs. The app downloads the signed model separately. Tests covered interrupted transfers and rejection of corrupt or expired packs.
- Updated follow-up handling for corrected times and event names. Added tests for Roman Urdu date expressions and mixed-language calculations.
- All 12 synthetic text turns completed through the deployed app. Three consecutive service voice trials passed, including a correction from a second device. A test session and saved decision survived a service restart.

### What still needs testing

On generated mixed-language recordings, Small made fewer errors than Base and took longer. Both struggled with Urdu. Server trials measured about 4.2–4.4 seconds to the first audio frame. Phone transcription accuracy and time to audible playback still need physical testing. Owner access and production use remain unavailable.

## 0.1.18 · 2026-12-22 · Private Lab

Android and Windows test packages were built and the matching private backend was deployed. The Android update retained its development signer. Windows publisher signing remains pending.

- Added configurable pauses, manual Finish and an editable transcript before submission.
- Added an opt-in Android wake trial for supported devices. Background activation uses a notification or optional indicator.
- Tested previous-question recall, corrected decisions and continuity across synthetic sessions. Browser tests also covered consecutive turns and interruption.
- Tested rejection of unauthorized reviews. The Lab remains restricted to invented data.

### Known issues

Physical Android feedback indicates that speech is still misheard and answers can be incoherent. Mixed-language recognition and multi-turn answer quality remain open. Browser trials measured 2.45 to 6.60 seconds from speech end to scheduled playback. Audible response time on a phone was not measured in these trials. The private test build has no production authorization.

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
