# RiffSona system requirements

RiffSona runs on a Windows x64 PC. Playback, the instrument composer, AI song generation, and lyric timing have different requirements.

| Feature | What you need |
| --- | --- |
| Play saved music | Windows 11 x64, the Microsoft Edge WebView2 Evergreen Runtime for the desktop window, and an audio output. The installed app can play saved WAV files without an AI model or a dedicated GPU. |
| Compose with instruments | The desktop requirements above. The built-in synthesizers run on the CPU. The separate instrument pack provides the recorded instruments. |
| Generate new AI songs or instrumentals | The RiffSona model (set up by the installer), an NVIDIA CUDA GPU with **6.25 GiB of free GPU memory** (8 GB laptop GPUs work; below 8 GiB free the text encoder runs on the CPU), **2.5 GiB of available system RAM** when the model loads (Windows pages out idle apps as needed; a 16 GB laptop running Chrome and OBS works), and **2 GiB of free workspace disk space**. A render stops only if free system RAM stays below **0.5 GiB** for 8 seconds. |
| Sing with the RiffSona native singer (preview) | English lyrics and a supported NVIDIA CUDA GPU. Allow **6 GiB of free GPU memory** and **10 GiB of free system RAM** at startup, plus about **4 GiB of disk space** for the installed singing pack. The Windows supervisor stops the singer if free system RAM drops below **5 GiB**. |
| Scroll lyrics from the recording | The optional local lyric timing runtime. The basic English recognizer runs on the CPU. Vocal isolation uses the ACE-Step Python environment and CUDA when enough memory is available. The larger optional recognizer also needs additional free RAM. |

The current desktop build has been exercised on Windows 11. [Microsoft WebView2 requirements and downloads](https://learn.microsoft.com/en-us/microsoft-edge/webview2/)

## Recommended setup for AI generation

- A Windows 11 x64 PC with **16 GB of RAM** or more, a CUDA-capable NVIDIA GPU with **8 GB of dedicated GPU memory** or more (12 GB recommended), and an SSD. The development PC has 32 GB of RAM and an RTX 4070 with 12 GB of VRAM. These are practical starting specifications. The app checks available memory when generation begins, so other running apps affect readiness.
- On the development PC, the native singer took about **10 minutes 24 seconds** and peaked at **2.63 GiB of GPU allocation** on a two-minute test score. That time includes the vocal render, lyric checks, and re-singing selected lines.
- About **40 GiB of free SSD space** if you want the full instrument library and local AI runtime together. The nine instrument archives use about **8.6 GiB** and the extracted library adds about **8.6 GiB**. The tested ACE-Step code, Python environment and three required checkpoint folders use another **12.3 GiB**. Allow additional space for saved tracks, build caches, and downloads you choose to keep.
- The supported ACE-Step checkout starts at revision `ca1e85fe`. Its `weights` directory needs `acestep-v15-turbo`, `vae`, and `Qwen3-Embedding-0.6B`. Follow the setup instructions for the supported `silence_latent.safetensors` copy. [ACE-Step 1.5 model](https://huggingface.co/ACE-Step/Ace-Step1.5)

In RiffSona, open **Settings**, select the ACE-Step folder and its `venv\Scripts\python.exe`, then select **Check GPU & readiness**. **Free system RAM** is the memory available right now. **Free GPU memory** is the available memory on the NVIDIA card. Both checks must pass for local AI rendering.

## Other GPU and operating system estimates

These are starting points for hardware testing. The Windows 11 RTX 4070 with 12 GB VRAM is the verified setup.
AMD GPUs have not been tested with RiffSona's AI generation. Use the dedicated NVIDIA setup above for the recommended generation experience. Listen to generated tracks before sharing. Generated music can contain unexpected sounds, uneven vocals, or lyrics that differ from the words you entered.

| Hardware | Estimated requirement and current status |
| --- | --- |
| NVIDIA RTX with 8 GB VRAM | Borderline for the current build. Windows, browsers and other apps can leave less than the required 7 GiB free. Validate one short candidate before a four-minute job. |
| NVIDIA RTX with 12–16 GB or more | Recommended starting point for another Windows card with a driver compatible with the pinned CUDA runtime. Get a measured result on each card family before publishing support. |
| AMD Radeon | Evaluate ROCm-capable cards with 12–16 GB VRAM, starting on Linux. Check the exact card, OS and PyTorch version in AMD's compatibility matrix. Windows ROCm requires its own validation. The current RiffSona build ships a CUDA-oriented integration. [AMD ROCm compatibility](https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html) |
| Intel Arc or integrated graphics | Intel Arc needs a separate XPU runtime and audio I/O validation. Test a discrete 12–16 GB card first. Integrated graphics and CPU-only systems can run playback and the instrument composer. Native singing requires a supported NVIDIA GPU. [ACE-Step installation guide](https://github.com/ace-step/ACE-Step-1.5/blob/main/docs/en/INSTALL.md) |
| Apple Silicon | Start MLX evaluation on a Mac with 24 GB of unified memory, with 32 GB preferred for longer tracks and multitasking. Unified memory is shared by the CPU and GPU. ACE-Step's upstream MLX support is available, and RiffSona still needs an MLX integration. [ACE-Step GPU guide](https://ace-step.github.io/ACE-Step-1.5/en/GPU_COMPATIBILITY) |

The [macOS and Linux preview guide](PORT-PREVIEW.md) covers browser playback and CPU instrument composition on Apple Silicon, Intel Macs, and x64 and ARM64 Linux desktops. [CPU-only vocal test results](CPU-SHOWCASE-QA.md) cover the separate GGML experiment.

## Install and troubleshoot

1. Keep `sound-packs` beside the setup executable when installing the recorded instruments. The folder includes the manifest and all nine archive parts.
2. Open **RiffSona** from the Windows Start menu. If audio plays and the window is blank, check the WebView2 Evergreen Runtime first. [Microsoft WebView2 Runtime download](https://developer.microsoft.com/microsoft-edge/webview2/#download-section)
3. If generation stops while loading, open **Settings → Check GPU & readiness**. For the exact job details, use the log in **Create music**. Desktop startup and installation logs are `startup.log` and `install.log` in `%APPDATA%\ai-music`.

The Windows release includes the app and Studio scripts. The ACE-Step Python environment and model weights are installed separately. The optional lyric timing installer is `scripts\install-lyric-sync.ps1` in the project. It downloads its models during setup and processes recordings locally afterward. Automatic lyric timing can cover fewer lines when the recording changes a word, skips a line, or contains vocals the recognizer cannot confidently transcribe.
