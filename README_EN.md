[简体中文](README.md) | English | [日本語](README_JA.md)

# Juice Mou Ippai! · Fast AI Subtitling Tool

**果汁再来一杯！· 快速AI烤肉工具** / **ジュース もう 一杯！· 高速AI字幕作成ツール**

[![Release](https://img.shields.io/github/v/release/kikisukii/juice-mou-ippai-ai-subtitle?include_prereleases&label=Release&color=3b82f6)](https://github.com/kikisukii/juice-mou-ippai-ai-subtitle/releases)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6)
[![License](https://img.shields.io/badge/License-Freeware%20%28Non--Commercial%29-22c55e)](#disclaimer--license)

> **Windows 10 / 11 x64** · Supports **简体中文 / 日本語 / English** · **Completely Free · Beware of Unauthorized Paid Resale**

**Juice Mou Ippai! · Fast AI Subtitling Tool** (brand name: **Juice Mou Ippai**) is a desktop AI media transcription and subtitle translation tool for Windows. Ready to use out of the box with bundled FFmpeg / FFprobe, it brings together three core workflows—**One-Click Subtitling**, **Media Transcription**, and **Subtitle Translation**—along with robust **checkpoint recovery**. You can deploy local MOSS / Whisper engines for offline speech recognition or connect online ASR and LLM translation APIs.

> [!IMPORTANT]
> **Important Path Requirement**: Always extract and place this tool in an **English-only (ASCII) path** (for example, `D:\Juice-Mou-Ippai`). Avoid Chinese, Japanese, or other non-ASCII characters in the folder path, or invoking local transcription engines and models may fail with errors.

### Key Highlights

- **Three Flexible Workflows**: Run **One-Click Subtitling** on video/audio to produce translated subtitles directly, use **Media Transcription** to generate timestamped SRT files, or import an existing SRT into **Subtitle Translation**.
- **Local Multi-Engine + Online API Support**: Locally supports **MOSS** and four **Whisper** inference engines (`Purfview Faster-Whisper-XXL`, `Whisper CTranslate2`, `WhisperX (CPU)`, and `whisper.cpp`). Prefer zero local setup? Connect online ASR and translation APIs instead.
- **Pause Anytime & Switch Engines or Models Mid-Task**: Transcription saves progress at natural segment boundaries, and translation checkpoints every confirmed subtitle line. After pausing, you can switch transcription engines/models, change translation services/models, or toggle reasoning, and resume from where you left off.
- **Context-Aware, Customizable Translation**: Supply **Characters & Forms of Address**, **Show / Program Name**, **Scene / Episode Info**, **Recap / Context**, **Translation Presets**, and a global custom **Translation Prompt** to reduce name mistranslations and preserve conversational tone.
- **Built-In Mirror Acceleration & Strict Verification**: Local runtimes and models are deployed on demand, with one-click switching between **Prefer China mirrors** and **Official sources**, multi-connection chunked resume, automatic source fallback, and SHA256 integrity checks.
- **Local Privacy Protection**: API keys are encrypted via **Windows DPAPI** bound to your current Windows user account, and working data stays centralized in the app's data folder.

---

## Interface Preview

The main window opens to the **One-Click Subtitling** workbench—simply pick your media file, transcription method, and translation configuration to start the automated pipeline:

![One-Click Subtitling Main Interface](docs/screenshots/en-US/01-oneclick.png)

---

## ⚡ Super Quick Start (Understand It in 30 Seconds)

> [!IMPORTANT]
> **Always extract and place this tool in an English-only (ASCII) path** (for example, `D:\Juice-Mou-Ippai`). Avoid Chinese, Japanese, or other non-ASCII characters in the folder path, otherwise invoking local transcription engines and models may fail with errors.

1. **Download, Extract, and Launch**: Grab the Windows x64 ZIP from the [Releases page](https://github.com/kikisukii/juice-mou-ippai-ai-subtitle/releases), extract the entire archive into a writable **English-only folder**, and double-click `Juice-Mou-Ippai.exe` (no Python or FFmpeg setup required).
2. **Choose on First Launch**:
   - Want **offline local recognition**? Click **Yes, Deploy Now** in the prompt and download MOSS or a Whisper engine/model for your hardware under **Settings → Environments & Models** (**Prefer China mirrors** is selected by default when the UI is in Simplified Chinese; **Official sources** otherwise).
   - Prefer **online APIs or translating an existing `.srt`**? Click **No, Maybe Later** to enter the main window, and configure your provider and API key under **Settings → API Services**.
3. **Pick the Right Workflow**:
   - **Video/Audio → Translated Subtitles directly** → **One-Click Subtitling** (supports dropping media files or `.srt` directly), configure transcription & translation, then click **Start Subtitling**.
   - **Extract source-language timed SRT only** → **Media Transcription**; **Translate an existing `.srt` only** → **Subtitle Translation**.
4. **Pause & Switch Models Anytime**: Click **Pause** at any point during a task—completed progress is preserved, and you can resume from the current page or **Task History**, even after switching transcription engines or translation models.

---

## Quick Start (Download & First Launch)

For end users, this project is distributed exclusively as a **portable Windows x64 ZIP package** via **GitHub Releases**—no command-line installation or manual Python environment setup is needed.

### 1. Download & Launch

1. Go to the project's [Releases page](https://github.com/kikisukii/juice-mou-ippai-ai-subtitle/releases) and download the latest Windows x64 ZIP archive (e.g., `juice-mou-ippai-ai-subtitle-v0.1.0-rc1-windows-x64.zip`).
2. **Extract the entire archive** to a **writable English-only (ASCII) folder** (e.g., `D:\Juice-Mou-Ippai`; avoid Chinese, Japanese, or other non-ASCII characters so local transcription engines and models do not error out; do not run it directly inside an archive viewer, and do not move `.exe` out of the folder on its own).
3. Double-click `Juice-Mou-Ippai.exe` inside the extracted folder to launch.
4. The UI supports **Simplified Chinese**, **Japanese**, **English**, or **Follow System**, configurable under **Settings → General Settings** (takes effect after restart).

### 2. Directory Layout

The base package already includes the Python / Qt runtime, bundled FFmpeg / FFprobe, environment probe tool, and three-language resources. Please keep the full folder structure intact:

```text
Juice-Mou-Ippai/
├─ Juice-Mou-Ippai.exe       # Main application executable; double-click to launch
├─ README.txt                  # Concise quick-start notes included with the release
├─ LICENSE.txt                 # Free-use notice and license terms
├─ THIRD-PARTY-NOTICES.txt     # Index for third-party open-source & FFmpeg licenses
├─ tools/
│  ├─ WorkbenchProbe.exe       # Environment detection utility
│  └─ ffmpeg/                  # Bundled FFmpeg / FFprobe and license files
├─ _internal/                  # App runtime libraries, default configs, manifests, and MOSS worker
├─ config/                     # Generated after first use: preferences, API service configs, etc.
└─ runtime/                    # Generated after first use: working data, logs, checkpoints, and deployed runtimes
```

> **Note**: `config/` and `runtime/` are created automatically as you use the app and store your personal configuration, encrypted credentials, and task history. If you share the app with others, please share the **original Releases ZIP archive** so you do not include your personal data.

### 3. First-Launch Wizard

On first launch, a prompt asks: **"First launch detected. Would you like to deploy a local transcription model?"**

- **Yes, Deploy Now**: Opens **Settings → Environments & Models** so you can download local transcription engines and models on demand.
- **No, Maybe Later**: Enters the main interface directly. If you plan to use **online APIs** for transcription/translation or translate **existing `.srt` files** first, you can skip local deployment and install local models later anytime from **Settings → Environments & Models**.

### 4. Supported Media & Subtitle Formats

The file picker and drag-and-drop area support the following formats (media containers must contain a readable audio track; decoding is handled automatically by the bundled FFmpeg):

| Category | Supported Extensions |
|---|---|
| **Video** | `.mp4`, `.mkv`, `.mov`, `.avi`, `.webm`, `.flv`, `.mpeg`, `.mpg`, `.ts`, `.m4v`, `.wmv` |
| **Audio** | `.wav`, `.mp3`, `.m4a`, `.aac`, `.flac`, `.ogg` (underlying audio detection also lists `.opus`, `.wma`, `.aiff`) |
| **Subtitles** | `.srt` |

---

## Three Core Workflows

### 1. One-Click Subtitling (Media → Target-Language Subtitles)

Ideal when you want to drop in a media file and get finished translated subtitles in one go:

- **Automatic Input Detection**: Importing a video or audio file runs **Audio Preparation → Transcription → Subtitle Translation** in sequence. Dropping an `.srt` file directly skips transcription and goes straight to translation.
- **Transcription Options**: Choose between local **MOSS**, local **Whisper** (selectable engine, matching-format model, and recognition mode), and **Online API (Beta)**. Local choices dynamically reflect registered and available engines/models. MOSS defaults to a **Batch Size** of `15` (with rolling slot scheduling), which can be lowered if VRAM is tight.
- **Translation Config & Extra Context**: Choose your translation model, **Translation Presets** (shared with the **Subtitle Translation** page; selecting one loads its preset languages and hidden notes, while manually adjusted page languages take priority), **Source Language**, **Target Language**, **Model Reasoning** (off by default), and **Max request size per batch** (defaults to `500`; when using slower-responding models such as the Gemini 4 series, large batches can exceed the 60s response wait and time out—lowering this value, e.g., to `50`, is recommended). You can also add episode-specific notes in **More Content Info** (mapped to prompt placeholder `{{more_info}}`, working alongside preset `{{background}}` and `{{extra_notes}}`, with empty sections omitted automatically).
- **Pause & Adjust Mid-Task**: The bottom bar displays confirmed progress by stage (e.g., *"Transcription complete; translation paused (confirmed/total)"*). The primary button cycles through **Start / Pause / Resume**—pausing saves confirmed output at natural boundaries, and **Start Over** appears alongside **Resume**. While paused, you can change the transcription method/engine/model or switch translation service/model/reasoning and continue the remaining work.
- **Monitoring & Output**: Open **Live API Response** or **View Logs** at any time, and click **Open Folder** once finished.

---

### 2. Media Transcription (Audio / Video → Timestamped SRT)

Ideal when you only need a source-language timed `.srt` file or want to inspect/adjust timestamps before translating:

![Media Transcription Page](docs/screenshots/en-US/02-transcription.png)

- **Multi-Engine & Multi-Mode**: Supports local **MOSS**, four local **Whisper** engines, and **Online ASR API (Beta)**. Whisper's engine and model selectors sit on one row, with recognition mode and language directly below; **Advanced Settings** reveals parameters supported by the selected engine.
- **Three Recognition Modes**:
  - **Balanced (Default)**: VAD enabled (threshold `0.35`), `no_speech 0.85`, `logprob -1.0`, `compression_ratio 2.8`, condition-on-previous-text off, `beam size 5`, `temperature 0`, `patience 2`.
  - **Variety / BGM (High Sensitivity)**: Reduces missed lines in audio with background music, overlapping speech, or lively chatter.
  - **Clean Speech**: Tuned for studio recordings, solo narration, or clean interviews.
  > Parameters are passed through per each engine adapter's capabilities (for example, `WhisperX` batched inference omits the three decoding filter thresholds, while `whisper.cpp` maps parameters to its CLI flags).
- **Hardware & Acceleration**: Auto device selection tries available NVIDIA CUDA first and picks precision based on the runtime package's capabilities. `Whisper CTranslate2` supports on-demand CUDA 12 acceleration libraries and safely falls back to CPU / INT8 when unavailable. Currently, the `WhisperX (CPU)` and `whisper.cpp` standalone bundles run in CPU mode by default.
- **Checkpoint Resume & Cross-Engine Continuation**: Progress saves start time, end time, text, completed audio range, and engine configuration at natural segment/chunk boundaries. If you pause and switch to another engine or model before resuming, the tool slices the remaining untranscribed audio, runs the new engine, and merges results with the proper time offset while keeping all valid completed segments.
- **Smooth Handoff**: Once the `.srt` is generated, click **Open Folder** or **Go to Translation** to send it straight to the translation page.

---

### 3. Subtitle Translation (SRT → Target-Language SRT)

Ideal for context-rich translation of existing `.srt` files or newly transcribed subtitles:

![Subtitle Translation and Context Settings](docs/screenshots/en-US/03-translation.png)

- **Strict Timeline Preservation & ID Validation**: Importing an `.srt` validates subtitle IDs, text, and timestamps. Only subtitle IDs and text are sent to the model; the output `.srt` strictly preserves the original timestamps, merges results by ID verification, and supports targeted re-translation for any problematic IDs.
- **Batch & Context Modes**:
  - Default auto batch size is `500`, customizable along with max per-batch requests in Advanced Settings.
  - **Full Context Mode**: Carries forward conversation history across batches (using the default 2-line boundary context fallback), suited for series and long-form interviews where continuity matters.
  - **Partial Context Mode**: Rebuilds each batch request and includes the last 10 confirmed translations from the previous batch by default, keeping token costs predictable and avoiding long-context degradation on huge files.
- **Context Fields & Translation Presets**: Fill in or load via presets: **Source Language** / **Target Language** (accepts free text or language codes like `ja`, `zh-TW`), **Content Type**, **Translation Style**, **Show / Program Name**, **Episode Title**, **Characters & Forms of Address**, **Scene / Episode Info**, **Background Info / Proper Nouns**, **Recap / Context**, and **Additional Notes**. Empty fields are omitted automatically.
- **Global Custom Prompt**: Customize the global prompt under **Settings → Translation Prompt** (with a shortcut inside Subtitle Translation's Advanced Settings). The default prompt includes rules for ASR homophone correction, consistent character names/honorifics, lyrics handling, context coherence, Chinese subtitle punctuation, and strict ID alignment.
- **Model Reasoning & Resume**: **Model Reasoning** is off by default. When enabled, the adapter sends the provider-specific toggle and separates streaming `reasoning` / `reasoning_content` from the final translation `content`. Resuming from pause or interruption continues from the last confirmed checkpoint entry (e.g., lines 1–33 confirmed → continues from line 34, while still repairing flagged IDs). Switching translation services, models, or reasoning tiers rebuilds usable context from confirmed lines and continues seamlessly.

---

### 4. Task History, Checkpoint Recovery & Live Monitoring

#### Task History & Recovery

![Task History and Checkpoint Recovery](docs/screenshots/en-US/07-task-history.png)

- Under **Task History**, view recent tasks with output file, processing mode, status, and timestamp, alongside actions for **Open Folder**, **Live API Response**, **View Logs**, **Resume Translation**, **Resume Transcription**, **Advanced Recovery**, **Recover Subtitles from API Results**, and removing single or all history entries.
- If the original translation service was deleted or its credentials expired, recovery validates the SRT and checkpoint data and loads an editable form so you can choose another valid service/model before continuing.
- Translation checkpoints are isolated by both source SRT and task ID—starting over on the standalone **Subtitle Translation** page will not overwrite the checkpoint of an earlier **One-Click Subtitling** task.

#### Live API Response & Task Logs

![Live API Response Window](docs/screenshots/en-US/04-api-monitor.png)

- **Live API Response**: Streams translated text in real time during translation, or shows readable text, chunk index, status, and token `usage` during online transcription. Errors longer than 1,000 characters show a concise summary in the UI while saving the full payload to disk; auto-scroll follows the latest output and pauses if you scroll up to inspect history.
- **View Logs**: Displays concise media metadata, engine checks, and per-word warnings in the UI, while full execution logs are saved to per-task log files.

---

## Local Model Deployment, Management & Download Acceleration

Under **Settings → Environments & Models**, you can deploy local transcription engines and models with one click or manage them individually:

![Environments and Models in Settings](docs/screenshots/en-US/05-environment-deploy.png)

### Local Whisper Engines & Model Formats

Four built-in Whisper inference engines are supported, with the following model formats and auto-deployed versions:

| Engine | Model Format | Auto-Deployed Version | Highlights |
|---|---|---|---|
| **Purfview Faster-Whisper-XXL** | `[CT2]` | r245.4 (Windows `.7z`) | Auto-download/deploy support, local directory & alias loading, strong GPU performance |
| **Whisper CTranslate2** | `[CT2]` | 0.5.7 (Subtitle Edit bundle) | Prefers `float16` when CUDA + CUDA 12 libraries are available; safely falls back to CPU / INT8 |
| **WhisperX (CPU)** | `[CT2]` | standalone v1.0.1 (WhisperX 3.8.6) | Currently CPU-only; downloads VAD / wav2vec2 word-alignment assets on first use |
| **whisper.cpp** | `[GGML]` | v1.9.2 (CPU x64) | Loads local GGML `.bin` models, including Q5 quantized models in the catalog |

- **Format Compatibility & Coexistence**: All three `[CT2]` engines share compatible CTranslate2 models, while `whisper.cpp` uses `[GGML]` models. `[CT2]` and `[GGML]` versions of the same model can coexist side by side; format tags and install statuses are shown in management and download dialogs.
- **Importing Local / Custom Models**: Use **Manage Models → Add Local Model** to pick a `.bin` file—the tool validates the GGML magic header automatically, or, if you pick `model.bin` alongside `config.json` and at least one vocabulary file (`tokenizer.json` / `vocabulary.txt` / `vocabulary.json`), registers its parent folder as a CT2 model. Model status distinguishes **Available locally** from **Verified against the deployment manifest**.
- **MOSS Local Runtime**: MOSS deploys into its own isolated Python 3.11.9 environment (with 28 pinned packages and pinned source/model revisions) from **Environments & Models**, keeping it cleanly separated from the main app and Whisper engines.

### General Settings & Download Acceleration

![General Settings and About Page](docs/screenshots/en-US/08-settings-about.png)

- **General Settings**: Change UI language, customize **Data Storage Location** (defaults to `runtime/`; takes effect after restart while existing tasks remain in the previous folder), and run **Clear Cache** to clean temporary files without touching task history or finished subtitles.
- **Download Source & Mirror Fallback**: In any deployment/download dialog, choose between **Official sources** and **Prefer China mirrors** (saved in `config/download_source.local.json`; defaults to **Prefer China mirrors** on first launch in Simplified Chinese, and **Official sources** in other languages).

| File Origin | Prefer China Mirrors Fallback Order |
|---|---|
| **Pinned PyPI Packages** | TUNA → USTC → Official PyPI |
| **Pinned Hugging Face Models** | HF-Mirror → Official Hugging Face |
| **PyTorch / torchaudio Wheels** | Alibaba Cloud → NJU → Official Wheel URL |
| **Python 3.11.9 Embedded** | Huawei Cloud → npmmirror → Official Python |
| **GitHub Releases / Source Archives** | `ghfast.top` → `gh-proxy.com` → Official GitHub |
| **VC++ Redistributable** | Official `aka.ms` URL |

- **Fast, Resilient Downloads**: Files ≥ 2 MiB with Range support use a dynamic chunk queue sharing up to 16 connections across files. `429`/`503` responses trigger automatic backoff and step-down retries, switching sources preserves verified chunks, and completed files undergo merge, strict **SHA256** verification, and installation health checks.

---

## Model & Engine Selection Guide

Click **★ About choosing transcription models in this tool · Click here** at the top of the workspace anytime to view the built-in guide:

![Transcription Model Selection Guide Dialog](docs/screenshots/en-US/06-model-guide.png)

> Not sure which setup to pick? Just share your PC specs with an AI assistant (like ChatGPT, Gemini, or Doubao) for advice.

### 🚀 TL;DR (Quick Picks)

- **Dedicated GPU (NVIDIA)**: Best all-around choice is **Purfview Faster-Whisper-XXL + Large V2** (handles Chinese, Japanese, and English well; pick **Large V3 Turbo** if you want faster speed). For long Japanese videos with faster speed and better segmentation, choose **MOSS**.
- **Ultrabook / Low VRAM / CPU-only**: With smaller VRAM, choose **Whisper CTranslate2 + Medium**; for CPU-only or no dedicated GPU, choose **whisper.cpp + Large V3 Turbo Q5** (if RAM allows) or **Base / Small** (low-spec PCs).
- **Don't want to set up a local environment / No GPU**: Use an **Online ASR API** directly—just enter your Alibaba Cloud Bailian or Google AI Studio API key.

---

### MOSS Model (Local Deployment)

- **Tool Adaptation Notes**: The native MOSS model supports multi-speaker recognition, but to fit the subtitling workflow and significantly boost transcription speed, this tool uses a custom-modified inference pipeline for MOSS, so **speaker diarization is not supported**.
- **Hardware, VRAM and Speed**: Deployment requires installing many Python runtime dependencies and places moderate demands on PC specs and disk space. Under the default setting **Batch Size = 15**, transcription requires **at least 7.5 GB of dedicated GPU VRAM** (shown as *"Dedicated GPU memory"* in Windows Task Manager). If VRAM is insufficient or an out-of-memory error occurs, reduce **Batch Size** to lower VRAM usage. While MOSS technically supports CPU transcription, it is very slow and strongly recommended only for users with a dedicated GPU. When hardware requirements are met, overall transcription speed for long videos is usually faster than Whisper.
- **Recognition Characteristics**: Japanese segmentation is excellent and closely matches manual subtitle timing; however, recognition stability may drop in segments where multiple languages such as Chinese, Japanese, and English are mixed frequently.

---

### Whisper Models (Local Deployment)

Whisper is currently the most mainstream open-source speech recognition family, with noticeable differences in speed, VRAM usage, and segmentation across models and inference engines:

- **Main Model Selection**: In actual subtitling tests, whether for Japanese or English, **Large V2** is the best all-around choice—its accuracy is very high, and its segmentation quality and subtitle suitability are generally better than Large V3. **Large V3** also performs well in some English-only scenarios, but has some timestamp drift and hallucination issues; test and compare as needed.
- **Turbo Version**: **Large V3 Turbo** is a streamlined variant optimized for speed, delivering dramatically faster transcription while keeping accuracy close to Large V3—ideal when efficiency is the priority.

#### Currently Supported Whisper Engines and Recommended Model Pairings

| Recommended Pairing | Engine | Local Model | Notes |
|---|---|---|---|
| **Lightweight** | `whisper.cpp` | `Base` / `Small` | Suitable for CPU or low-spec devices |
| **Balanced** | `Whisper CTranslate2` | `Medium` | Balances speed, resource usage, and recognition accuracy |
| **High Quality** | `Purfview Faster-Whisper-XXL` | `Large V2` / `Large V3` | Suitable for devices with sufficient GPU/VRAM (V2 recommended for general use) |
| **High Quality + Faster** | `Purfview Faster-Whisper-XXL` | `Large V3 Turbo` | Prioritizes speed while maintaining high recognition accuracy |
| **Word-level timestamps** | `WhisperX (CPU)` | `Medium` / `Large V3 Turbo` | Adds word-level alignment via wav2vec2 (CPU-only execution is slow; Medium or Turbo is recommended for long videos) |
| **Quantization** | `whisper.cpp` | `Large V3 Q5` / `Turbo Q5` | Reduces model file size and runtime memory usage |

#### Additional Whisper Parameter Notes

- **VRAM and Memory Reference**: Larger models generally produce better results, but consume more resources. Reference VRAM usage for original OpenAI models: `tiny / base` ~1 GB, `small` ~2 GB, `medium` ~5 GB, `large` ~10 GB, `turbo` ~6 GB (actual usage varies with inference engine, compute precision, and hardware).
- **Timestamps and Alignment**: If you have strict requirements for per-line start/end timestamps, compare outputs across different engines. On first use, `WhisperX` automatically downloads VAD / wav2vec2 alignment models to the app data directory; note that the currently provided `WhisperX` standalone and `whisper.cpp` standalone bundles run in **CPU mode** by default.
- **Model Formats and Acceleration**: `XXL`, `Whisper CTranslate2`, and `WhisperX` all use CTranslate2-format (labeled `[CT2]`) models; `whisper.cpp` uses GGML-format (labeled `[GGML]`) models. GPU acceleration depends on the selected Runtime and your local NVIDIA driver/CUDA environment.

---

### Online ASR Model API (Beta)

- **How It Works**: No local GPU compute required. The tool automatically extracts audio, splits it into segments according to specific rules, and uploads them to the cloud for transcription, bypassing per-request audio duration limits of online models. **When configuring, make sure to select a model that supports timestamp output.**
- **Issue Feedback**: Because different APIs have varying limits and the remaining online models already added to the Adapter have not yet undergone full end-to-end testing, smooth execution across all models and long-video segmentation cannot be guaranteed. If you encounter errors, duration limit exceeded, timestamp parsing failures, or format incompatibilities when calling other online ASR APIs, feel free to contact the author with feedback—future versions will gradually test and improve support.
- **Models Tested and Verified for Direct Connection**:
  - **Alibaba Cloud Bailian**: `fun-asr-flash-2026-06-15`, `qwen-audio-3.0-asr-flash`
  - **Google AI Studio**: `models/gemini-3.5-transcribe`

---

## FAQ

<details>
<summary><strong>1. Nothing happens when double-clicking Juice-Mou-Ippai.exe, or missing-file errors appear?</strong></summary>

Make sure you **extracted the entire ZIP archive** from GitHub Releases into a **writable, English-only (ASCII) folder** (for example, `D:\Juice-Mou-Ippai`, without Chinese, Japanese, or other non-ASCII characters so local transcription engines and models work properly). Do not launch the `.exe` directly inside an archive preview window, and do not move `Juice-Mou-Ippai.exe` elsewhere on its own—`_internal/` and `tools/` must stay in the same directory next to the executable.

</details>

<details>
<summary><strong>2. Can I use this tool without a dedicated GPU (or with very low VRAM)?</strong></summary>

Yes. You have three options:
1. **CPU-only local transcription**: Use `whisper.cpp` with `Base` / `Small` (low-spec PCs) or `Large V3 Turbo Q5` (if you have enough RAM).
2. **Online ASR API transcription**: Enter an Alibaba Cloud Bailian or Google AI Studio API key under **Settings → API Services**—no local GPU needed.
3. **Translate existing subtitles only**: If you already have an `.srt` file, use **Subtitle Translation** directly.

</details>

<details>
<summary><strong>3. MOSS ran out of VRAM—what should I do? Why is speaker diarization missing?</strong></summary>

- **Out of VRAM**: At the default **Batch Size = 15**, MOSS requires at least **~7.5 GB** of dedicated GPU memory. Lower **Batch Size** in the transcription settings and try again.
- **No speaker diarization**: To optimize MOSS for subtitling workflows and significantly accelerate long-video transcription, this tool modifies the inference pipeline and does not include multi-speaker diarization.

</details>

<details>
<summary><strong>4. What is the difference between Whisper [CT2] and [GGML] models? Can I import my own local models?</strong></summary>

`Purfview Faster-Whisper-XXL`, `Whisper CTranslate2`, and `WhisperX (CPU)` use `[CT2]` (CTranslate2) models, whereas `whisper.cpp` uses `[GGML]` models. Both `[CT2]` and `[GGML]` versions of the same model can be installed at the same time.
You can import local or third-party fine-tuned models via **Settings → Environments & Models → Whisper → Manage Models → Add Local Model** by picking a `.bin` file: GGML files are verified by their magic header, and selecting `model.bin` inside a folder containing `config.json` and a valid vocabulary file registers its parent directory as a CT2 model.

</details>

<details>
<summary><strong>5. Local engine or model downloads are slow or failing—what can I do?</strong></summary>

Switch **Download source** to **Prefer China mirrors** (or **Official sources** depending on your network) inside the deployment/download dialog. The downloader automatically falls back along each source chain (e.g., Hugging Face → HF-Mirror, PyPI → TUNA/USTC, GitHub → `ghfast.top` / `gh-proxy.com`) and supports chunked resume—already verified files and valid partial chunks are reused automatically.

</details>

<details>
<summary><strong>6. If I pause transcription or translation halfway, can I switch models and continue?</strong></summary>

Yes.
- **Media Transcription**: Pausing preserves completed natural segment boundaries. If you switch to another Whisper engine or model and resume, the tool slices the remaining untranscribed audio and merges new results with the correct time offset.
- **Subtitle Translation**: Pausing preserves all confirmed subtitle lines. You can pick a different translation service, model, or reasoning mode on the page or in **Task History**, and the app will rebuild usable context from confirmed lines and resume from the checkpoint.

</details>

<details>
<summary><strong>7. Why do some advanced transcription settings seem to have no effect on certain engines?</strong></summary>

In **Media Transcription**, advanced settings are passed through by each engine's adapter only within what that engine supports (for example, `WhisperX` batched inference does not use the three decoding filter thresholds, and `whisper.cpp` maps parameters to its supported CLI flags). In addition, changes to UI language or **Data Storage Location** in **General Settings** take effect after **restarting the application**.

</details>

<details>
<summary><strong>8. What should I do if translation API requests keep timing out?</strong></summary>

By default, the app sends up to `500` subtitle lines per batch. With slower-responding models such as the **Gemini 4 series**, large batches may exceed the 60-second response wait and time out before returning a reply. Lower **Max request size per batch** directly on the **One-Click Subtitling** page (or under Advanced Settings in **Subtitle Translation**)—for example, to `50`—for much higher reliability.

</details>

---

## Privacy & Usage Data

- **Data Processing Boundary**: Local engines process your media files entirely offline on your machine. Online ASR uploads segmented audio chunks to the configured provider, and online translation sends subtitle text along with any context fields you entered. Deploying local models requires internet access to fetch files from the selected download sources.
- **Credential Security**: API keys are encrypted via **Windows DPAPI**, bound to the current Windows user account.
- **Data Folders**: Service settings, task checkpoints, logs, and runtime data are stored by default in `runtime/` inside the app directory (preferences and download source settings are stored in `config/`). You can change the data directory under **Settings → General Settings**.

---

## Disclaimer & License

- **Author**: GitHub [@kikisukii](https://github.com/kikisukii)
- **Project Homepage**: https://github.com/kikisukii/juice-mou-ippai-ai-subtitle

> This software is a free tool developed by an individual and is released exclusively through its official GitHub page. Do not purchase it from any paid channels.
>
> Without the author's permission, any form of commercial sale, paid repackaging, removal of attribution, or redistribution under another name is prohibited. Third-party open-source engines and models invoked by this software are governed by their respective licenses.
>
> This software itself is completely free. Any usage fees incurred from third-party online API services are charged by the respective platforms and are solely the user's responsibility.

Full license texts and notices for bundled third-party components (including Python, PySide6 / Qt, BtbN FFmpeg / FFprobe Windows x64 LGPL static, and on-demand NVIDIA cuBLAS / open-source inference engines) can be found in `LICENSE.txt` and `THIRD-PARTY-NOTICES.txt` inside the release package.
