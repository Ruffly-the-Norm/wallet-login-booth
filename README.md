# wallet-login-booth

A full-screen kiosk for the login screen that resets itself after every user and has an operator fallback.

- [Setup](#setup)
- [Questions](#questions)
- [Files](#files)

## Setup

- [ ] Grab `facerecognitionsdk.aar` from https://github.com/FaceOnLive/Face-Recognition-SDK-Android and drop it in `app/libs/`.
- [ ] Licence: ask FaceOnLive for a key for your machine code, then set `face.license=` in `local.properties`.
- [ ] Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync.
- [ ] Deploy to a phone, not an emulator.
- [ ] Tap the screen to start a check. Long-press anywhere to open the operator PIN prompt.

## Questions

### Is the face a replacement for the PIN?

It is an alternative, and a PIN fallback is part of the design here, not an afterthought.

### Can it run unattended?

Yes, but plan for a remote way to restart it. A kiosk that wedges at 2am is worse than none.

### Does it need internet?

Not for the face check. Recognition and liveness run on the phone through the FaceOnLive SDK. Nothing in this project makes a network call.

### Is this production ready?

Sample-quality code written against the SDK's Kotlin reference. Pin the aar build you use.

## Files

- `App.kt`
- `FaceSdk.kt`
- `KioskController.kt`
- `MainActivity.kt`
- `Policy.kt`
- `Ui.kt`

Related: [idv-agent](https://github.com/faceonlive/idv-agent) runs ID document reading, liveness and 1:1 matching end to end if you want more than the on-device check.
