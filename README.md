# Syllen

Syllen transcribes recordings and YouTube videos on your computer. It labels each speaker and timestamps every word. **Click a word to jump to that moment in the audio.**

[Download the Linux preview](https://github.com/UmarKhan19/syllen/releases/tag/v0.1.0) · [Run from source](#run-from-source) · [How it works](#how-it-works) · [Privacy](#privacy-and-network)

![Clicking "CPU" jumps playback from 0:01 to 0:10. The highlight follows the speaker's words.](docs/syllen-playback.gif)

## Try it

Drop in an audio or video file, or paste a YouTube link. Select **Transcribe**. Click a speaker label to rename that speaker throughout the transcript. You can reopen the recording from **Library**, copy the text or export TXT, SRT or VTT files.

Syllen supports English only and processes one recording at a time. The first run downloads about 350 MB for speech recognition and another 32 MB if speaker labeling is on. Both models are cached.

**Linux preview.** [v0.1.0](https://github.com/UmarKhan19/syllen/releases/tag/v0.1.0) is an experimental x86_64 build tested on Arch Linux. It requires glibc 2.39 or newer. The release notes list the system libraries and launch steps. Windows and macOS builds are unverified.

**On `main`.** You can also [correct words](docs/reference.md#speakers-and-corrections) without changing their timestamps, cancel and retry speaker analysis, and set [thread limits](docs/reference.md#cpu-settings). [Thermal Guard](docs/reference.md#thermal-guard) can pause processing on supported Linux systems. The app also [verifies model files and yt-dlp updates](docs/reference.md#network-requests).

## How it works

Tauri connects a React and TypeScript interface to a Rust backend. Rust uses FFmpeg to prepare one 16 kHz mono WAV for both models and the player.

- **Transcription.** A [Node.js sidecar](src-tauri/sidecar/server.mjs) runs Voz with ONNX Runtime. Rust starts one process per job so it can track progress and stop recognition when you cancel.
- **Speaker labels.** A [Web Worker](src/features/transcription/diarization-worker.ts) runs Who in WebAssembly to keep the interface responsive. Syllen [matches each word](src/lib/transcript.ts) to the speaker whose turn overlaps it most.
- **Playback.** On Linux, WebKitGTK cannot play audio through Tauri's asset protocol. A [local server](src-tauri/src/media-server.rs) serves byte ranges from the current WAV so the player can seek to a word.

**Why save the transcript first?** If speaker analysis stops near the end of an hour-long interview, you still have the words and timestamps. [Rust saves them to SQLite](src-tauri/src/jobs/orchestration.rs) before the speaker model runs. On `main`, after you cancel that step or Thermal Guard stops it, you can [retry just that step](src/features/transcription/use-job-pipeline.ts) while the result is open.

## Run from source

Install the [Tauri 2 prerequisites](https://v2.tauri.app/start/prerequisites/), Rust 1.90 or newer, Node.js 22.x (22.12 or newer) and FFmpeg with `ffprobe`. On Linux, install the GStreamer base and good plugins for playback. Only links require `yt-dlp`.

```bash
git clone https://github.com/UmarKhan19/syllen.git
cd syllen
npm install
npm run sidecar:install
npm run tauri dev
```

[Other supported Node versions](docs/reference.md#requirements) · [Troubleshooting](docs/reference.md#troubleshooting) · [Tests](docs/reference.md#checks) · [Build a bundle](docs/reference.md#build-a-bundle)

## Privacy and network

Your recordings and transcripts stay on your computer. The app has no analytics or crash reporting. [Network requests](docs/reference.md#network-requests) include model downloads, license checks, media downloads for links and `yt-dlp` updates. The Linux preview also fetches the LiteRT runtime from jsDelivr.

The [local library](docs/reference.md#playback-and-storage) keeps a WAV copy of each saved recording, about 115 MB per hour. Deleting a library entry removes the transcript and that copy. Your original file stays untouched.

## Contributing

[Bug reports](https://github.com/UmarKhan19/syllen/issues/new/choose) and small fixes are welcome. Open an issue before starting a larger change. Keep private recordings and transcripts out of public reports.

[Contributing guide](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Report a vulnerability privately](SECURITY.md)

## Licenses and attribution

The [MIT license](LICENSE) covers Syllen's application code. The [Voz](https://huggingface.co/desert-ant-labs/voz) and [Who](https://huggingface.co/desert-ant-labs/who) SDKs and model weights have separate terms. Keep the footer credit "Powered by Desert Ant Labs Voz and Who" in the app. See [distribution notes](docs/reference.md#licenses-and-distribution) and [third-party notices](THIRD_PARTY_NOTICES.md).
