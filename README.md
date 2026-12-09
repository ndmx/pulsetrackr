# PulseTrackr

PulseTrackr is an iOS app for reporting community safety incidents and seeing
nearby reports on a map. The SwiftUI app uses Firebase for incident reports,
community signals, and optional SOS features.

## Run locally

1. Open `pulsetrackr.xcodeproj` in Xcode. The app targets iOS 17 or later.
2. Follow the [Firebase setup guide](FIREBASE_SETUP.md) to configure a development
   project and add `app/GoogleService-Info.plist` locally.
3. Select the `pulsetrackr` scheme and run it on a simulator or device.

See the [project wiki](WIKI.md) for architecture, data flow, and privacy
details. See the [web app README](web/README.md) for the companion web app.
