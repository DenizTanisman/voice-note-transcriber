# Yazıya Dök

Transcribes WhatsApp voice messages on the phone, offline (whisper.cpp, Turkish).
The app has no internet permission; neither the audio nor the text ever leaves the phone. The interface is in Turkish.

## Download

Download the `YaziyaDok-*.apk` file from the [Releases](https://github.com/DenizTanisman/yaziya-dok/releases/latest) page.
The APK is signed with a developer key, so you need to allow "install unknown apps" on the phone.
Minimum version Android 11, arm64 CPU (with `dotprod` and `i8mm` support). Tested only on a Samsung Galaxy S24 Ultra.

## Setup

**1. Download the models** and put them in the `İndirilenler/Modeller/` (Downloads/Models) folder on the phone:

- [ggml-small-q5_1.bin](https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-small-q5_1.bin): fast pass
- [ggml-medium-q5_0.bin](https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-medium-q5_0.bin): accurate pass
- [ggml-large-v3-turbo-q5_0.bin](https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-large-v3-turbo-q5_0.bin): optional, most accurate but slow

**2. Grant the permissions:** all files access, notification access, posting notifications. If the phone is connected over USB:

```sh
PKG=dev.deniz.local_harness_ses
adb shell appops set $PKG MANAGE_EXTERNAL_STORAGE allow
adb shell cmd notification allow_listener $PKG/dev.deniz.ses.service.WaListener
adb shell pm grant $PKG android.permission.POST_NOTIFICATIONS
```

## Usage

1. **Automatic:** when a WhatsApp voice message notification arrives, the app finds the file, transcribes it and shows a silent notification. Tapping the notification opens the chat; there is also a "Kopyala" (copy) button.
2. **Share:** in WhatsApp, long-press the voice message › Share › *Yazıya Dök*.
3. **List:** opening the app lists recent voice messages, with *Yazıya dök* (transcribe) or *Dinle* (listen).

Transcription runs in two passes: first `small` shows the text within a few seconds, then `medium` quietly updates the same notification with more accurate text.
The model can be changed in the settings.

## Measurements (S24 Ultra)

10 voice messages, 145 seconds in total. Error is word error rate, excluding punctuation.

| Engine | Error (beam 5) | 15 s of audio, on the phone |
|---|---|---|
| whisper small q5_1 | 24% | ~5 s |
| whisper medium q5_0 | 14% | ~20 s |
| whisper large-v3-turbo q5_0 | 12% | ~37 s |

## Building from source

```sh
git clone https://github.com/ggml-org/whisper.cpp third_party/whisper.cpp
git -C third_party/whisper.cpp checkout 6a8addd
export JAVA_HOME=<path to JDK 21>
./gradlew testDebugUnitTest assembleDebug
```

Native code is built as Release even in the debug APK. CPU target `armv8.2-a+dotprod+i8mm+fp16`.

whisper.cpp is MIT licensed (Georgi Gerganov and contributors) and is included in the APK in compiled form.

## License

[MIT](LICENSE)
