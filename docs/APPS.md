# DigiDolph Jarvis app guide

[Release notes](../CHANGELOG.md) · [Milestones](../MILESTONES.md)

This guide covers the private Lab. Use invented projects only. Do not connect real business accounts or rely on a Lab response to make a business decision.

## Android

1. Use the private installation channel supplied to invited testers. Install updates over the existing app so the device registration can be retained.
2. Confirm the version in app settings. Open the connected workspace. The sample workspace answers a small set of demonstration questions.
3. Open **Chat → Voice controls → Check microphone on this phone**. Allow microphone access while using the app and speak for three seconds. If it reports silence, try the standard Android microphone option.
4. Tap **Talk** for one question. Choose **Start conversation** to try consecutive turns. Use **Stop** to end a conversation and **Mute** for privacy.
5. If the transcript ends early, repeat the question using text and compare the answers. If the same question fails both ways, report a conversation issue as well as any transcription error.

The current way to start a turn is to tap the control. Background wake and a floating voice indicator have not been accepted for this release.

## Windows

The x64 installer is a test build. Windows publisher signing and physical upgrade acceptance remain open. Use only the authorized testing channel. Do not bypass system protection warnings. Once enrolled, use the same test account to check whether a conversation saved on Android reopens on Windows.

## Check conversation memory

Save a fictional decision such as “Venue: garden”. Change it to “Venue: library” and confirm the edit. Ask “Where are we meeting?” and then “Repeat that.” The current venue should remain the library. If the answer refers to the old venue or cannot verify the new one, report the sequence using a made-up example.

## Approvals

A proposed task or an approval screen does not establish that work ran. Check for a result and its source. Persistent and time-limited approvals remain planned. The Lab does not confer owner authority.
