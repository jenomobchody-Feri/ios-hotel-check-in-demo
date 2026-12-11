# Notes on Hotel and Rental Guest Check-In, built with iOS Swift

Verify guests against their ID document at hotel, hostel and short-term rental check-in.

This repository shows one way to add hotel and rental guest check-in to a iOS (Swift) project with FaceOnLive.

## What you need

- Xcode, current stable release
- An iPhone with a front camera
- The FaceOnLive iOS framework from its release page

## Where this fits

Guest check-in combines document reading with a selfie match. Show the scanned document details before the match so a misread is caught before the guest reaches the desk.

## What's inside

```
ios-hotel-check-in-demo/
├── README.md
├── .gitignore
├── App/ContentView.swift
├── App/CaptureModel.swift
└── App/Info.plist
```

## Key features

- Guest ID document scanning and MRZ reading
- Selfie match against the document photo
- Digital check-in without front-desk queues
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-iOS), written in Swift
- Includes starter Swift source files for the app

## Getting started

1. Download the SDK files from [Face-Recognition-SDK-iOS releases](https://github.com/FaceOnLive/Face-Recognition-SDK-iOS/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [Face-Recognition-SDK-iOS](https://github.com/FaceOnLive/Face-Recognition-SDK-iOS).
4. Open the project in Xcode and run it on a test device.

Tip: Add a camera usage description to `Info.plist`, or the system will block the capture.

## Security and privacy

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## See also

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

## Questions

Open a discussion for questions about this sample. Engine behaviour is covered in the [Face-Recognition-SDK-iOS](https://github.com/FaceOnLive/Face-Recognition-SDK-iOS docs.
