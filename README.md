# Rideshare driver check (Android, Kotlin)

Compares a live capture with one reference photo for the driver and says pass or fail, with the reason.

- [Setup](#setup)
- [Questions](#questions)
- [Files](#files)

## Setup

The SDK is not in this repo. Get it from FaceOnLive (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and put the aar in `app/libs/`. Licence: ask FaceOnLive for a key for your machine code, then set `face.license=` in `local.properties`. Import the project in Android Studio. It builds with compileSdk 34 and minSdk 24. Run it on a real arm64 phone. The emulator camera is not good enough for liveness. Pick a reference photo and a live photo; the result shows up under the buttons.

## Questions

### How often should the check run?

At shift start, and again after a long idle gap or an account change. More than that and drivers start resenting it.

### Is the score comparable between phones?

Roughly, but camera quality shifts it. Tune your threshold on the handsets you will really deploy.

### Does it need internet?

Not for the face check. Recognition and liveness run on the phone through the FaceOnLive SDK. Nothing in this project makes a network call.

### Is this production ready?

Early and small. The flow works end to end in the sample, but expect rough edges.

## Files

- `App.kt`
- `FaceSdk.kt`
- `MainActivity.kt`
- `Policy.kt`
- `Ui.kt`
- `Verifier.kt`

Want the document and the face checked together? That is what [idv-agent](https://github.com/faceonlive/idv-agent) is for.
