# Eliora AI — Private, Offline-Capable AI for Android

Eliora runs quantized language models directly on Android using local GGUF model files. Built-in chat inference runs on your phone rather than a cloud AI service. After you download a model, you can chat with it offline.

Built as a final-year project at Ghazi University (BS Information Technology, 2026).

> **Try it:** [Download the Android test APK](https://github.com/waqasulhaqqureshi/FYP-Eliora-ai/releases/latest). This is a test build, not a Play Store release.

## Demos

Watch the [full General app and on-device AI videos](https://waqasulhaqqureshi.github.io/FYP-Eliora-ai/), or jump straight to the [General app demo](https://waqasulhaqqureshi.github.io/FYP-Eliora-ai/#general-app-demo) or [on-device AI demo](https://waqasulhaqqureshi.github.io/FYP-Eliora-ai/#on-device-ai-demo).

The four portrait GIF highlights are shown here:

<table>
  <tr>
    <td align="center"><strong>Model compatibility</strong><br><img src="demo-gifs/01-model-compatibility.gif" width="150" alt="Model compatibility and device RAM check"></td>
    <td align="center"><strong>Offline chat</strong><br><img src="demo-gifs/02-offline-chat.gif" width="150" alt="Chat with the on-device assistant"></td>
  </tr>
  <tr>
    <td align="center"><strong>Chat context</strong><br><img src="demo-gifs/03-chat-context.gif" width="150" alt="Assistant reply and chat context controls"></td>
    <td align="center"><strong>Model catalog</strong><br><img src="demo-gifs/04-model-catalog.gif" width="150" alt="Browse the on-device model catalog"></td>
  </tr>
</table>

## Why on-device AI?

Many AI assistants depend on an internet connection and send prompts to a remote service. Eliora instead runs its selected model locally: once the model is downloaded, inference needs no network connection and prompts are not sent to a cloud AI service by the built-in chat.

## Features (as implemented in the code)

- **On-device chat with streaming replies**, powered by [`flutter_local_agent_kit`](https://pub.dev/packages/flutter_local_agent_kit)
- **Model explorer** with seven quantized models, each tagged with a device tier and a minimum RAM; the app reads the phone's RAM and warns about models it will struggle with (compatibility dialog)
- **Model downloads** with a progress overlay, a foreground-service notification, a cancel button, and cleanup of a half-finished download at the next start (an interrupted download restarts; it does not resume)
- **Per-model system prompts and context limits**: tiny models get very short, direct prompts; larger ones get richer instructions
- **Saved conversations** in a session drawer, persisted on the device
- **Knowledge base**: attach files and have answers draw on them, with citation chips shown under the reply
- **Image and file attachments**; a vision-capable model (Qwen2-VL 2B) can describe pictures
- **Read-aloud** replies with text-to-speech
- **Optional MCP connection**: link an MCP server you run yourself by URL
- **Code blocks** with copy, Markdown rendering, light and dark themes, and an onboarding tutorial

## Models in the catalog

All are Q4_K_M quantized GGUF files downloaded from Hugging Face the first time you choose them.

| Model | Download size | Device tier | Minimum RAM | Notes |
| --- | --- | --- | --- | --- |
| SmolLM2 360M Instruct | 285 MB | lowest | 2 GB | text only |
| Qwen 2.5 0.5B Instruct | 420 MB | lowest | 2 GB | text only |
| TinyLlama 1.1B Chat | 650 MB | lowest | 2 GB | text only |
| Qwen 2.5 1.5B Instruct | 980 MB | low | 3 GB | |
| Gemma 2 2B IT | 1.55 GB | low | 4 GB | |
| Qwen2-VL 2B Instruct | 1.68 GB | low | 4 GB | **vision** |
| Mistral 7B Instruct v0.2 | 4.1 GB | mid | 8 GB | needs a high-end phone |

Sizes are the estimates coded in the app; real files can differ slightly.

![Fig. 1: Scatter chart of the seven models in the catalog, with download size on the horizontal axis and minimum RAM on the vertical axis. Three models need 2 GB, one needs 3 GB, two need 4 GB and Mistral 7B needs 8 GB.](figures/fig1-model-catalog.png)

*Figure 1. The model catalog: download size against minimum RAM, with the device tier encoded by both shape and colour. These are the values coded in the app, not measurements.*

## Benchmark results

The table below summarizes the results reported in the project's technical preprint. Tests were run on an OPPO A6K with a Snapdragon 685, using Q4_K_M models, four CPU threads, a 2,048-token context window, and airplane mode. The report used five prompts; cold load was measured after clearing the page cache, prefill is time-to-first-token for a 64-token prompt, and generation speed is the mean across 128 output tokens. Results are from one phone and are not an independent evaluation.

| Model | Model file | Cold load | Peak app RAM (RSS) | Prefill (64 tokens) | Generation |
| --- | ---: | ---: | ---: | ---: | ---: |
| SmolLM2 360M Instruct | 285 MB | 0.6 s | 520 MB | 140 ms | 34.5 tok/s |
| Qwen 2.5 0.5B Instruct | 420 MB | 0.9 s | 680 MB | 210 ms | 24.8 tok/s |
| TinyLlama 1.1B Chat | 650 MB | 1.4 s | 940 MB | 340 ms | 16.4 tok/s |
| Qwen 2.5 1.5B Instruct | 980 MB | 2.1 s | 1,320 MB | 510 ms | 11.2 tok/s |
| Gemma 2 2B IT | 1.55 GB | 3.4 s | 1,980 MB | 820 ms | 7.4 tok/s |
| Qwen2-VL 2B Instruct (vision) | 1.68 GB | 3.9 s | 2,240 MB | 940 ms* | 6.8 tok/s |
| Mistral 7B Instruct v0.2 | 4.10 GB | 8.8 s | 4,650 MB | 2,450 ms | 2.5 tok/s |

The Qwen2-VL prefill figure is for text; the report records about 3.2 seconds of additional image-encoding time per image. It also reports that Mistral 7B can be terminated by Android's low-memory killer on devices with 6 GB RAM or less. Actual results vary by device, available memory, background activity, and temperature.

## How it works

- Model files are downloaded from Hugging Face and stored on the device.
- The built-in chat uses `flutter_local_agent_kit` to run inference locally; conversations are saved on the device.
- You can optionally connect an MCP server. Any prompts or data you send through that connection are received by that server.

## Privacy and offline use

**“Private and offline” describes the built-in model inference, not zero network activity by the whole app.** Once a model is downloaded, the built-in chat can generate replies without an internet connection, and prompts and replies are not sent to a cloud AI service by that local inference flow. The benchmark preprint reports its tests were run in airplane mode.

An internet connection is needed to download a model the first time. The app declares Android's `INTERNET` permission for downloads and network features. An MCP server is optional, but it receives whatever you choose to send through it. The current app source does not include a Firebase/Firestore license listener.

The UI uses Google Fonts and may fetch the Nunito font if it is not already cached. This is separate from model inference, which remains on-device.

## Run it

You need the Flutter SDK (Dart `^3.11.3`) and an Android device or emulator. This repository contains the Android project only (no iOS folder).

```bash
git clone https://github.com/waqasulhaqqureshi/FYP-Eliora-ai.git
cd FYP-Eliora-ai
flutter pub get
```

Then run `flutter run` (debug) or `flutter build apk --release`.

To install a test build without building from source, download the APK from [Releases](https://github.com/waqasulhaqqureshi/FYP-Eliora-ai/releases/latest). The test APK is signed with a test key; if Android reports a signature mismatch while updating, uninstall the older test build first.

Tips: start with SmolLM2 360M or Qwen 2.5 0.5B on a phone with 3 to 4 GB of RAM; a 7B model needs a flagship phone and will be slow elsewhere.

## Project layout

```
lib/main.dart                       app UI, model catalog, chat, and local inference
android/                            Android host project
assets/                             icons and splash images
demo-gifs/                          four 9:16 app-demo highlights
index.html                          GitHub Pages video and GIF demo page
figures/                            model-catalog chart used in this README
```

## Limitations

- The benchmark results cover one device; performance on other phones can differ.
- Battery use and answer quality have not been benchmarked.
- There are no automated tests yet.
- iOS is not included (there is no iOS project).

## Roadmap

1. Extend benchmarks to more devices, battery use, and answer quality.
2. Split `main.dart` into feature modules and add automated tests.
3. Explore GPU acceleration and KV-cache quantization.

## Author

Waqas Ul Haq Qureshi, [heywaqas.live](https://heywaqas.live)
