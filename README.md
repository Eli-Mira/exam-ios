# iOS: Exam identity check

Verifies the test taker when the exam starts. This is the iOS version, written in Swift.

Single capture at login, with a second check if the proctor flags the session.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## Quick start

1. Make a new iOS app in Xcode and copy the Swift files in.
2. Add `facerecognitionsdk.framework` to the target as Embed & Sign.
3. Fill in the license in `Check.swift` and run on an iPhone.

## Files

- `Check.swift`

## Things to know

The engine calls are slow enough that they should never run on the main queue.

The engine docs are in the linked SDK repo. Start there if the output looks odd.
