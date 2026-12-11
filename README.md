# React Native example: pickup identity check

Here is a React Native project in TypeScript that handles this case. Confirms who is collecting a prescription that needs ID.

Counter staff run one capture. A failed check sends the customer to a pharmacist.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Setup

1. Run `npm install`.
2. Link the `face-recognition-sdk` module. Its README covers the native steps.
3. Start the app with `npx react-native run-android` or `run-ios`.

## Files

- `App.tsx`
- `package.json`

## Gotchas

Activation is a one-time call per launch. Cache the result instead of activating on every screen.

Feel free to copy any of this into your own project.
