# Staff attendance check, iOS version

Clocks staff in and out with a face check that cannot be faked with a photo. I put this together in Swift for iOS.

Terminal captures, liveness runs, and the match decides whether the punch is recorded.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Setup

1. Make a new iOS app in Xcode and copy the Swift files in.
2. Add `facerecognitionsdk.framework` to the target as Embed & Sign.
3. Fill in the license in `Check.swift` and run on an iPhone.

## Files

- `Check.swift`

## Things to know

The engine calls are slow enough that they should never run on the main queue.

I tested this on a couple of devices only. Your results may differ.
