# Syllen reference

[Back to the README](../README.md) · [Playback and storage](#playback-and-storage) · [CPU settings](#cpu-settings) · [Network requests](#network-requests) · [Troubleshooting](#troubleshooting) · [Development](#development)

This guide covers `main`. See the [v0.1.0 Linux preview notes](https://github.com/UmarKhan19/syllen/releases/tag/v0.1.0) for launch steps and system requirements. The preview has read-only transcript text and no option to cancel or retry speaker analysis. CPU presets, Thermal Guard and the file verification described below are available on `main`.

## Recordings and links

Select **Upload** or drop a file onto the window. Syllen reads it in place and leaves it unchanged. Local jobs start at **Prepare**. Links add a **Download** step first. Both continue to **Transcribe**, then **Speakers** if you enable speaker labeling.

Syllen processes one recording at a time. It supports English only, with no language picker or automatic detection. Filler words stay in the transcript.

| Input | Accepted extensions |
| --- | --- |
| Audio | `mp3`, `m4a`, `m4b`, `wav`, `flac`, `ogg`, `oga`, `opus`, `aac`, `wma`, `aiff`, `aif`, `amr`, `au`, `caf`, `ac3` |
| Video | `mp4`, `m4v`, `mov`, `mkv`, `webm`, `avi`, `mpg`, `mpeg`, `wmv`, `flv`, `ts`, `m2ts`, `3gp`, `3g2`, `ogv` |

For a link, paste the HTTPS URL of a single, finished video. Syllen uses `yt-dlp` for metadata and audio. YouTube is the primary target. Other sites depend on `yt-dlp` support. Playlists and live streams are unsupported. Only process media you have permission to use, and check the host's terms before downloading.

## Speakers and corrections

Who assigns numbers to voices in order of first appearance. Short clips can split one voice into two. The four label colors repeat after the fourth speaker. Click a label to rename the speaker throughout the recording and in exports.

Disable **Speaker labeling** before a job to skip the Who download and analysis. If analysis has already started, select **Cancel speaker analysis** to keep the transcript and audio.

After a cancellation or a thermal stop, select **Retry speaker analysis** while the result is still open. That runs Who again with the existing audio and uses your latest saved words. Starting another job or reopening a saved transcript clears the retry option.

To correct a saved transcript, select **Edit words**, choose a word and type the correction. Enter applies the change and Escape discards the current draft. Select **Save changes** to keep your edits. A replacement phrase shares the original word's time interval. You cannot edit timing or transcript titles. When saving, Syllen checks that the words and timestamps still match the version you started editing.

### How words get their labels

Voz returns a start and end time for each word at 80 ms resolution. Who returns time intervals for each speaker. [The matching code](../src/lib/transcript.ts) assigns each word to the speaker whose turn overlaps it for the most time.

Suppose a word runs from 4.8 to 5.2 seconds. Speaker 1 stops at 4.9 seconds and speaker 2 starts at 4.9. Speaker 2 gets the word because their turn overlaps it for 0.3 seconds, compared with 0.1 seconds for speaker 1.

If no turn overlaps a word, Syllen uses the closest turn within 1.5 seconds. If there is none in that window, it leaves the word unlabeled. Speaker changes, gaps longer than two seconds, sentence breaks and length limits divide the text into passages.

## Exports

| Format | How a speaker appears |
| --- | --- |
| TXT or Copy | `[0:09] Speaker 1: What if the CPU gets too hot?` |
| SRT | `[Speaker 1] What if the CPU gets too hot?` |
| VTT | `<v Speaker 1>What if the CPU gets too hot?` |

Exports omit speaker prefixes when labeling is off. Copy uses the TXT format. [The caption code](../src/lib/captions.ts) starts a new cue at a gap over 1.2 seconds or if adding a word would exceed 84 characters or seven seconds. A sentence ending closes the cue once it exceeds 32 characters.

## Settings

- **Speaker labeling** switches Who on or off. Off skips the model download and analysis. The setting is stored in the webview's local storage.
- **Processing** selects Performance, Balanced, or Battery. See [CPU settings](#cpu-settings).
- **Thermal Guard** switches thermal protection on or off. Its status area polls CPU temperature and supported limits while Settings is open, even when no job is running.
- **yt-dlp** shows the installed version, checks the latest GitHub release, and can download the official standalone binary into the app data folder. The system installation is not modified.

Settings apply to the next job and are disabled while a job runs.

## Playback and storage

FFmpeg prepares a 16 kHz mono, 16-bit PCM WAV for recognition, speaker analysis and playback. The [Rust pipeline](../src-tauri/src/jobs/orchestration.rs) computes a 2,000-point waveform, moves the WAV into the library and saves the transcript, words, waveform and audio size to SQLite. Once speaker analysis completes, [`save_analysis` updates the same row](../src-tauri/src/library.rs). Rust checks that the segments still match the saved words, so a late result cannot overwrite a correction.

The [job hook](../src/features/transcription/use-job-pipeline.ts) reads the WAV through Tauri's asset protocol. The [worker client](../src/features/transcription/diarization-client.ts) transfers the audio buffer to the [speaker worker](../src/features/transcription/diarization-worker.ts), which converts PCM16 to Float32 samples and runs Who off the UI thread. The client reuses the worker while the thread count stays the same. A changed limit or an aborted attempt resets it.

On Linux, WebKitGTK cannot play the WAV through Tauri's `asset://` protocol. A [local HTTP server](../src-tauri/src/media-server.rs) listens on a random port on `127.0.0.1` and serves only the current recording. Selecting a recording generates a fresh token and invalidates the old one. Requests must use `GET` or `HEAD`, include the token and supply the expected `Host`. If a request includes `Origin`, it must match the server's origin.

A valid single byte range returns `206 Partial Content`. Clicking a word moves the player to its start time. During playback the [playback hook](../src/features/playback/use-playback.ts) uses binary search to find the active passage and word on each animation frame. The [transcript](../src/features/transcript/transcript.tsx) follows along until you scroll away. Use **Follow** to resume scrolling.

**Library** shows the size of each recording and the total. The start screen also shows your three most recent recordings. Each hour of WAV audio takes about 115 MB. If you see **Not saved**, copy or export the text before closing the app. The next launch clears the job cache.

| Data | Location |
| --- | --- |
| Transcripts, timestamps, speakers, and waveform | `library.db` in app data, using SQLite with WAL |
| Audio for saved transcripts | `library/<job>.wav` in app data |
| Temporary downloads and conversions | `jobs/` in the app cache, cleared at startup and after a successful save |
| App-managed copy of `yt-dlp` | `bin/` in app data |
| Model files | SDK cache and webview cache. On Linux, Voz normally uses `~/.cache/desert-ant-models/` |

Saved transcripts and audio survive restarts until you delete them. App data and cache directories use the identifier `app.syllen.desktop`.

| Platform | Default app data | Default app cache |
| --- | --- | --- |
| Linux | `~/.local/share/app.syllen.desktop` | `~/.cache/app.syllen.desktop` |
| macOS | `~/Library/Application Support/app.syllen.desktop` | `~/Library/Caches/app.syllen.desktop` |
| Windows | `%APPDATA%\app.syllen.desktop` | `%LOCALAPPDATA%\app.syllen.desktop` |

## CPU settings

Choose a preset before starting a job. Presets persist in local storage and apply to the next job.

| Preset | Thread limit passed to each engine |
| --- | --- |
| Performance | All available logical CPUs |
| Balanced | Half of available logical CPUs, rounded down, minimum one |
| Battery | One thread |

Rust reads `available_parallelism` once when a job starts. It passes the resulting thread limit to each engine.

- [FFmpeg](../src-tauri/src/jobs/stages.rs) applies it separately to decoding, filtering and encoding, including audio extraction through `yt-dlp`.
- [Voz's Node process](../src-tauri/sidecar/ort-thread-options.mjs) receives `SYLLEN_CPU_THREADS`. It caps ONNX Runtime's intra-op threads and sets inter-op threads to one.
- [The speaker worker](../src/features/transcription/diarization-runtime.ts) passes the limit to LiteRT's `cpuOptions.numThreads`.

Total CPU usage can still be high because these limits apply separately. [Job subprocesses](../src-tauri/src/process.rs) run at reduced priority. Unix sets niceness to at least 10. Windows uses the below-normal priority class.

### Thermal Guard

On Linux, [Thermal Guard](../src-tauri/src/thermal.rs) polls CPU sensors once a second during guarded processing. It reads `coretemp` core and package sensors with a `_crit` limit, and `k10temp` `Tctl` with `temp1_crit`. The pause threshold is 15 °C below the verified critical limit. A paused child resumes after 15 continuous seconds at or below the resume threshold, which is 10 °C below the pause threshold.

If the CPU is already too hot, Rust waits before starting a streaming process. For a running process, it sends `SIGSTOP` and `SIGCONT` to the process group so helpers pause and resume together. If a sensor disappears or a paused group cannot resume, the guard tries to resume or terminate the group. The metadata lookup runs outside this guard. Cancellation takes effect after that lookup finishes.

The webview runs Who in a worker. When Thermal Guard is active, the interface polls `thermal_status` about once a second during analysis. At the pause threshold it stops the worker and keeps the transcript. If you select **Retry speaker analysis** while the CPU is still hot, the retry waits for cooldown.

If `k10temp` reports no limit, the code uses a 105 °C fallback only when `/proc/cpuinfo` exactly identifies an AMD Ryzen 5 5500U (AuthenticAMD, family 23, model 104, and a model name starting with AMD Ryzen 5 5500U). That gives a pause threshold of 90 °C and a resume threshold of 80 °C. Other CPUs do not get that fallback. Unsupported platforms, sensors, or unverified limits leave protection unavailable, and Settings reports the reason instead of implying coverage.

Thermal Guard cannot enforce a hard temperature ceiling. Sensor readings can lag and the CPU can exceed the threshold. The guard leaves OS power, fan, boost and thermal settings unchanged.

## Network requests

Syllen runs both models locally. The app has no analytics or crash reporting.

| Action | What connects |
| --- | --- |
| Load a model for the first time | Syllen fetches model files from `huggingface.co` and approved Hugging Face delivery hosts. On `main`, the build bundles the LiteRT runtime files with the frontend. The v0.1.0 preview loads them from `cdn.jsdelivr.net`. |
| Load a licensed model | The SDK can contact Desert Ant Labs with model ID and revision, SDK version, platform, app ID, and a random installation ID. Voz uses `events.desertant.com`. The request does not include audio, text, or the transcript. |
| Transcribe a link | `yt-dlp` contacts the media host to read metadata and download audio. Local files skip this step. |
| Open Settings | Syllen asks GitHub for the latest `yt-dlp` release tag. Checking the version does not install anything. |
| Install a `yt-dlp` update | On `main`, Syllen downloads the checksum list, its signature and the selected binary from GitHub. It updates only its own copy in app data. |

On `main`, [Voz](../src-tauri/sidecar/model-integrity.mjs) and [Who](../src/features/transcription/who-integrity.ts) use pinned model revisions and check expected file hashes. Syllen checks cached files before reuse and removes invalid entries. The [Vite build](../vite.config.ts) includes the LiteRT WebAssembly files under `/litert`.

The [updater](../src-tauri/src/tools/update-verification.rs) verifies the OpenPGP signature on `SHA2-256SUMS` using the pinned release key. Syllen checks the file size against its own limits and the binary's SHA-256 against the signed manifest. It writes the verified binary to a temporary file before replacing the app-managed copy. The v0.1.0 preview predates these checks.

Downloading videos may violate a site's terms of service. Only process content you have the right to use.

## Limitations

- English only, with no language detection or picker.
- One recording at a time, with no queue. Playlists are not expanded, and live streams are rejected.
- Speaker labels are best effort. Who numbers speakers in order of first appearance, and the transcript has four speaker colors that repeat after four. Short clips can split one voice into two.
- A replacement phrase keeps the selected word's timing. You cannot edit timestamps or the transcript title. The preview has read-only transcript text.
- Retry speaker analysis is available only on the open result. Reopening a saved transcript does not restart Who.
- Audio is stored as uncompressed 16 kHz mono WAV, about 115 MB per hour.
- Filler words are kept. There is no filler-word removal pass.
- Linux is tested. macOS and Windows builds have not been verified.
- Thermal Guard needs Linux and a supported sensor with a verified limit. Temperatures can exceed the pause threshold.

## Troubleshooting

| Symptom | What to try |
| --- | --- |
| Missing FFmpeg or ffprobe | Put both binaries on `PATH` or in `src-tauri/resources/bin/` and reopen Settings. |
| A YouTube link needs `yt-dlp` | Install it from Settings on a supported platform, or put it on `PATH`. A local recording works without it. |
| Speaker labels unavailable | Export the transcript if needed. After a cancellation or thermal stop, use **Retry speaker analysis**. For a model download error, check network access before starting again. |
| Playback unavailable on Linux | Check the GStreamer base and good plugins and the audio sink. You can still export the transcript. |
| Missing speech sidecar | Run `npm run sidecar:install` during development or rebuild the package with `npm run tauri:build`. |
| Model download fails | Check access to Hugging Face and its delivery hosts. If you use the preview, also check jsDelivr. |
| Thermal Guard unavailable | It needs Linux and a supported `coretemp` or `k10temp` sensor with a verified limit. Settings shows the reason. Jobs can continue without protection. |
| Result says **Not saved** | Copy or export the text while the window is open. Check free space and write permissions in the app data directory. |

## Development

### Requirements

- The project tests Node.js 22.x starting at 22.12. `package.json` also accepts 24.x and 26 or newer. Node.js 23 and 25 are unsupported. With `nvm`, run `nvm install` and `nvm use` in the repository.
- Rust 1.90 or newer is required by the pinned Tauri crates.
- Tauri 2 prerequisites for your OS. See the [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/) for package names.
- Windows builds also need the Visual Studio C++ Build Tools and Perl for vendored OpenSSL. NASM is optional and enables OpenSSL assembly routines.
- `ffmpeg` and `ffprobe` in `PATH`, or in `src-tauri/resources/bin/`.
- `yt-dlp` for links. It can live in `PATH`, in `src-tauri/resources/bin/`, or in the app data folder after an update from Settings. Local file jobs do not need it.
- On Linux, GStreamer base and good plugins for audio playback.
- About 380 MB for the two models on first run, plus disk space for the library.

### Setup

```bash
npm install
npm run sidecar:install
npm run tauri dev
```

`npm install` enables Husky hooks for this worktree. `npm run sidecar:install` installs the Voz SDK and `onnxruntime-node` in `src-tauri/sidecar/`. The [sidecar npm configuration](../src-tauri/sidecar/.npmrc) skips lifecycle scripts. The package includes a CPU binary, so installation can skip the postinstall step that looks for CUDA packages on NuGet.

Tauri 2 connects the React and TypeScript interface to the Rust backend. Rust handles files, subprocesses, SQLite and sensor readings. The types in [wire-types.ts](../src/lib/wire-types.ts) mirror [contracts.rs](../src-tauri/src/contracts.rs) by hand. [AGENTS.md](../AGENTS.md) lists the contracts to update together.

A [Node process](../src-tauri/sidecar/server.mjs) runs Voz's npm SDK once per job. It emits one JSON object per line for [Rust](../src-tauri/src/jobs/sidecar.rs) to read. Running the native ONNX runtime in a child process makes the job independently cancellable and requires bundling platform-specific runtime binaries.

Who's LiteRT loader uses `importScripts`. A small [classic worker](../src/features/transcription/diarization-client.ts) imports the ES module bundle so the loader can use `importScripts` while the bundle keeps top-level `await`.

### Checks

```bash
npm run build
npm run lint
npm run format:check
npm test
(
  cd src-tauri || exit 1
  cargo fmt --all -- --check &&
  cargo clippy --all-targets --locked -- -D warnings &&
  cargo test --locked
)
```

`npm run build` runs the TypeScript typecheck before Vite builds the frontend. `npm test` runs Vitest plus Node checks for hooks, model integrity, and ONNX Runtime thread options. The tests do not require a model download. Running the desktop app uses your actual library by default. See [AGENTS.md](../AGENTS.md) for isolated XDG directories, Xvfb commands, and a map of the source. [CONTRIBUTING.md](../CONTRIBUTING.md) covers commit hooks, Gitleaks, and the optional `SYLLEN_RUN_PREPUSH=1 git push` checks.

### Project layout

```text
src/                 app.tsx composes features. features/{transcription,library,settings,transcript,playback}/ own UI and hooks
src/lib/             shared transcript and caption helpers, wire types, byte formatting, resource presets, thermal controls
src-tauri/src/       lib.rs (setup and commands), jobs/ (job lifecycle and pipeline), library.rs (SQLite and audio),
                     media-server.rs (loopback server), thermal.rs (Linux thermal guard), contracts.rs (wire types)
src-tauri/sidecar/   Node bridge to Voz and model integrity checks
```

More context lives in [PRODUCT.md](../PRODUCT.md) (users, principles, constraints) and [DESIGN.md](../DESIGN.md) (visual system, typography, components).

### Build a bundle

From the repository root, run `npm run tauri:build` on each target OS. The preparation script copies the current Node binary, removes ONNX Runtime binaries for other platforms, and generates dependency notices. Tauri then bundles `src-tauri/sidecar/**` and `src-tauri/resources/bin/*` as resources. The app falls back to `node` on `PATH` if its bundled binary is missing. Cross-compiling a release is not supported because the Node binary, ONNX Runtime, and desktop libraries are platform-specific.

To bundle external tools, put `ffmpeg`, `ffprobe`, and optionally `yt-dlp` under `src-tauri/resources/bin/`. Use the `.exe` names on Windows. The app looks for its managed `yt-dlp` first, then bundled tools, then `PATH`. FFmpeg and ffprobe use the last two locations.

If you redistribute FFmpeg, check whether the build uses LGPL or GPL and include the notices for that build.

### Licenses and distribution

Syllen's [MIT license](../LICENSE) covers the application code. The [Voz](https://huggingface.co/desert-ant-labs/voz) and [Who](https://huggingface.co/desert-ant-labs/who) SDKs and weights have separate terms. Check the SDK license files shipped with the build and the model cards for the revisions you distribute. The repository's [third-party notices](../THIRD_PARTY_NOTICES.md) refer to [version 1.0](https://license.desertant.com/1.0). Desert Ant Labs also publishes [current terms](https://license.desertant.com/).

Keep the footer credit "Powered by Desert Ant Labs Voz and Who" in the app.

`yt-dlp` uses the Unlicense. FFmpeg uses LGPL or GPL depending on the build. The three interface fonts use the SIL Open Font License 1.1. The license texts are in [`public/fonts/`](../public/fonts/).

`npm run tauri:build` generates the Node.js and ONNX Runtime license notices during sidecar preparation and packages them with the sidecar resources. See [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md).

## Support and status

One maintainer works on Syllen in spare time. There is no guaranteed response time or support contract. Linux is the tested platform. Windows and macOS builds are unverified.

Small, focused pull requests and bug reports are welcome. Open an issue before a larger change. Keep private media, transcripts, and personal data out of public reports.

- [Contributing](../CONTRIBUTING.md) covers setup, checks and bug reports.
- [Security](../SECURITY.md) lists supported versions and links to the private advisory form.
- [Code of conduct](../CODE_OF_CONDUCT.md) explains how to report conduct problems.
