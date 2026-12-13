# Macros light

Record and replay mouse movements, clicks and keystrokes on Windows.

## Downloads

[Choose a release](https://github.com/MrGoyHoy/larposlight/releases) and open **Assets** to find the application files. The automatic source archives contain only this repository’s documentation.

## What's new in 1.0.10

- Macros light now uses InputStudio.SDK 1.2.0 for recording and playback. Both downloads include .NET 8, so you can run the app without installing a separate runtime.
- If the toolbar still has focus after the countdown, you have 15 seconds to select the target window. Press F12 to cancel.
- Switching windows ends recording. Cancelling before capture or recording no events keeps your previous macro.
- The input report now shows the SDK version, verification result and playback backend.
- Your .mlmacro files still work. Export older macros again to use the new player in standalone EXEs.

## Downloads for Windows 10 and 11 x64

- **Setup** installs Macros light for your Windows account.
- **Standalone** runs directly without installation.

Both EXEs are unsigned. The first launch saves runtime files in your Windows user profile.

Press **F8** to record, **F9** to play and **F12** to stop. Use **Preferences** to change the shortcuts, playback speed, repeat count and start delay.

Each release includes SHA-256 checksums for its downloads.
