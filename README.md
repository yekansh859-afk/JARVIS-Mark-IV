# JARVIS Mark IV — Android starter

This is the first native Android foundation, not the finished feature set.

## Included now
- Native Android app shell with futuristic dark/cyan styling
- Speech input through Android's speech-recognition service (tap-to-talk)
- Natural Android text-to-speech voice (voice depends on installed TTS engine)
- Basic commands: time, date, open YouTube, flashlight, volume up/down

## Not included yet
- Gemini API integration / conversational AI
- Persistent wake phrase or screen-off listening
- Background microphone service
- Full phone control

These need separate implementation, permissions, testing and careful battery/privacy handling. Android does not permit unrestricted control of the whole phone.

## Build APK from a phone
This project includes GitHub Actions workflow `.github/workflows/build.yml`.
1. Create a GitHub repository and upload the contents of this ZIP.
2. Open the repository's Actions tab.
3. Run **Build JARVIS APK** (or push to main).
4. Download artifact **JARVIS-Mark-IV-debug** from the completed workflow.
5. Extract the artifact and install `app-debug.apk`. Android may ask permission to install apps from that browser/file manager.

For a release-ready APK, signing and testing are still required.
