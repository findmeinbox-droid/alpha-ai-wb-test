# Alpha AI — Privacy-First Offline Android AI Assistant

Alpha AI is a native Kotlin + Jetpack Compose Android application built on **Google LiteRT-LM** (`com.google.ai.edge.litertlm:litertlm-android:0.19.1`) that downloads a quantized multilingual language model once over HTTPS and runs all conversations completely offline on-device.

## 1. Architecture & Tech Stack

- **UI & Navigation**: Jetpack Compose + Material 3 (`AlphaAiTheme` with Deep Navy dark mode, Light mode, System theme, readable fonts, text scaling, and 4 accent palettes), Navigation Compose (`Chat`, `Chat History`, `Profile & Memory`, `AI Model Manager`, `Settings`, `About Alpha AI`), predictive back support.
- **Local LLM Inference**: [Google LiteRT-LM Kotlin API](https://developers.google.com/edge/litert-lm/android) ([GitHub](https://github.com/google-ai-edge/LiteRT-LM)) running on a dedicated single-thread executor (`Backend.CPU()` baseline with optional `Backend.GPU()` and automatic CPU fallback).
- **Persistence**: Room SQLite (`conversations`, `messages`, `memory_items`) + Jetpack DataStore Preferences.
- **Security & Privacy**:
  - `android:allowBackup="false"` and explicit cloud-backup/device-transfer exclusion rules.
  - Zero analytics SDKs, zero ad SDKs, zero cloud chat endpoints.
  - Encrypted local backup/restore (`BackupCryptoManager`) using **AES-256-GCM** with **PBKDF2WithHmacSHA256** (120,000 iterations) for portable password-protected backups and **Android Keystore** for device-bound backups.
- **Model Download**: OkHttp HTTPS resumable downloader (`Range` header), pause/resume/cancel/retry, `Content-Length` + SHA-256 (`X-Linked-Etag` / `ETag`) verification, and atomic move into `filesDir/models/`.

## 2. Model Comparison & Selection Report

Target baseline device: **Android 15, 6 GB RAM, 128 GB Storage**.

| Model | Artifact | Download Size | Context | License | CPU/GPU Speed & RAM Notes | Verdict |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **[Qwen3 0.6B INT4](https://huggingface.co/litert-community/Qwen3-0.6B)** | `Qwen3-0.6B_dynamic_wi4b32_afp32.litertlm` | **~345 MB (328 MiB)** | 4,096 | **Apache 2.0** | ~1.5–1.9 GB peak RSS; 13–22 tok/s CPU, 43–81 tok/s GPU (Pixel 8a / Galaxy S26). Strong English, Hindi & Hinglish. | **Selected Default** |
| **[Qwen3 1.7B INT4](https://huggingface.co/litert-community/Qwen3-1.7B)** | `Qwen3-1.7B_dynamic_wi4b32_afp32.litertlm` | ~1.0+ GB | 4,096 | Apache 2.0 | 2.5–3.4 GB peak RSS on CPU (high OOM risk on 6 GB phones); 6.7–17.7 tok/s CPU decode. | Too heavy for 6 GB baseline |
| **[Gemma3 1B IT](https://huggingface.co/litert-community/Gemma3-1B-IT)** | `Gemma3-1B-IT` variants | ~550–875+ MB | 4,096 | Gemma Terms | Higher RAM/storage than Qwen3 0.6B INT4; more restrictive redistribution license than Apache 2.0. | Good future optional model |
| **[Qwen2.5 1.5B Instruct](https://huggingface.co/litert-community/Qwen2.5-1.5B-Instruct)** | `Qwen2.5-1.5B-Instruct_multi-prefill-seq_q8_ekv4096.litertlm` | ~1.5+ GB | 4,096 | Apache 2.0 | INT8 weights consume significantly more storage and RAM on 6 GB devices. | Too large for first-time setup |

**Why `Qwen3-0.6B_dynamic_wi4b32_afp32.litertlm` was selected**:
1. **Fits 6 GB RAM comfortably** alongside Android 15 system processes.
2. **Small ~345 MB one-time download** over Indian mobile data or Wi-Fi.
3. **Apache 2.0 license** with no gated login required for HTTPS download.
4. **Multilingual support** for English, Hindi (Devanagari), and Hinglish.
5. **LiteRT-LM 0.19.1 compatibility** (fixes the v0.18.0/0.18.1 external-weights `SIGSEGV` on GPU).

## 3. Phone-Friendly GitHub Cloud-Build Procedure (No PC Required)

1. Create a free GitHub account and a new repository (e.g., `alpha-ai-android`) on your phone browser.
2. Upload the contents of the `AlphaAI/` folder (making sure `.github/workflows/build-apk.yml` is included).
3. Open the **Actions** tab in your GitHub repository.
4. Select **Build Alpha AI Debug APK** → tap **Run workflow** (or push to `main`).
5. Wait ~3–5 minutes for the green checkmark.
6. Scroll down to **Artifacts** → download `AlphaAI-debug-apk.zip`.
7. Unzip it on your phone, verify `app-debug.apk.sha256` if desired, and tap `app-debug.apk` to install.
