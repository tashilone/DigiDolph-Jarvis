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

A proposed task or an approval screen does not establish that work ran. Check for a result and its source. Persistent and time-limited reviews are under development. The Lab does not confer owner authority.

## Voice testing in 0.1.18

Use the connected private workspace with invented details. Mixed-language accuracy is still under evaluation.

1. Open **Voice controls** and choose **Patient** for a three-second pause, **Natural** for 1.8 seconds or **Wait for Finish** for manual completion. A turn reaching the 25-second cap should return to the draft for review.
2. Turn on **Edit transcript before sending**. Speak a fictional question, pause, then finish. Check the displayed words and correct errors before sending.
3. On a supported Android phone, enable **local wake** while the app is visible. Say “Hey Jarvis” and pause. From another app, tap the notification or optional chip. Wait for the listening cue before speaking. Stop from the notification. The trial ends after one wake, device lock or at most one hour.
4. Try the same question in two new threads, once by voice and once by typing it exactly. Use the same fictional setup in each. If the transcript is wrong, edit it before sending. If a correct transcript still leads to an irrelevant reply, record that as an answer-quality issue.
5. On a second registered device, change a fictional saved decision. Check whether the first device reflects the new value without a restart. Repeat after a temporary disconnect. Keep test examples free of personal and business data.
