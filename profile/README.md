# VoxErase

**Studio Humanization, Broadcast LUFS/ACX Mastering & Forensic Detection for AI Voice, 4K MP4 Video & 48kHz Music.**

[Website](https://voxerase.com/) · [Free On-Device Browser Tools](https://voxerase.com/tools/) · [2026 Audio Detection Benchmarks](https://voxerase.com/research/2026-ai-audio-detection-benchmarks/) · [Open-Source Header Inspector CLI](https://github.com/VoxErase/ai-audio-header-inspector) · [Support](https://voxerase.com/support/)

---

## What VoxErase Builds

Creators, independent musicians, audiobook narrators, and media teams run into two opposite failures in 2026:
1. **Unmastered AI & hybrid workflows** (ElevenLabs, OpenAI TTS, NotebookLM, Suno, Udio, CapCut) ship with embedded C2PA/JUMBF provenance tags, `24 kHz` spectral shelves, `-∞ dBFS` dead-zero pauses, or out-of-spec loudness that trigger YouTube, TikTok, Spotify/DistroKid, and Audible ACX rejections.
2. **Real human creators** using aggressive OBS, Premiere, or DaVinci noise gates routinely suffer false-positive AI flags when hard gate drops create mathematical `0.0000` digital silence between words.

**[VoxErase V2](https://voxerase.com/)** brings all three studio workflows under one roof—with a **free no-card trial** (3 Voice/Video + 3 AI Music exports + 3 daily 6-vector scans) and **24-hour ephemeral vault privacy (zero AI training on user files)**:

- **Voice & 4K MP4 Video Studio:** Humanizes voiceovers while stream-copying original 1080p/4K `.MP4`/`.MOV`/`.WebM` video frames with zero re-encoding loss and `1.0000x` lip-sync lock.
- **48kHz / 24-Bit AI Music Mastering:** Clears high-frequency shimmer and delivers `-14.0 LUFS / -1.0 dBTP` true-stereo masters with optional Exact-Key (`0.00` semitone) lock for DAW stems.
- **6-of-6 Audible ACX Chapter Mastering:** Automates exact `44.1 kHz · 192 kbps True-CBR MP3` chapters (`-20.2 dB RMS`, `≤ -3.2 dB Peak`, continuous studio room air, `0.75s` head / `2.0s` tail).
- **6-Vector AI & Scam Audio Detector:** Audits voiceovers, songs, WhatsApp voice notes, and MP4 videos with shareable `/verify/` SHA-256 verification pages.

---

## 5 Free Zero-Signup On-Device Browser Diagnostic Tools

Every tool below runs **100% locally in your browser** (`$0` cloud upload, zero login, files never leave your device):

| Tool | What It Measures Locally | Direct Link |
| :--- | :--- | :--- |
| **All 5 Free Checkers Hub** | Drop once, inspect across all 5 diagnostic engines | [voxerase.com/tools/](https://voxerase.com/tools/) |
| **C2PA & AI Metadata Inspector** | RIFF/WAVE, MP3/ID3, FLAC & MP4 `jumb`/`c2pa` provenance boxes, `Lavf`/`LAME` tags & X.509 signers | [voxerase.com/tools/c2pa-metadata-inspector/](https://voxerase.com/tools/c2pa-metadata-inspector/) |
| **ITU-R BS.1770-4 LUFS Meter** | Integrated, Short-Term (3s), Momentary (400ms) LUFS, 4x True Peak (`dBTP`), LRA & clipping headroom predictor | [voxerase.com/tools/lufs-loudness-meter/](https://voxerase.com/tools/lufs-loudness-meter/) |
| **6-Gate Audible / ACX Checker** | Exact `44.1 kHz`, `192+ kbps True-CBR MP3`, RMS (`-23` to `-18 dB`), `-3.0 dB` peak, room floor & head/tail padding | [voxerase.com/tools/acx-audio-checker/](https://voxerase.com/tools/acx-audio-checker/) |
| **0–24 kHz Spectrogram Analyzer** | Client-side 2048-pt FFT spectrogram, Nyquist cutoff shelf detection & PNG snapshot export | [voxerase.com/tools/audio-spectrogram-analyzer/](https://voxerase.com/tools/audio-spectrogram-analyzer/) |
| **Noise-Gate & Silence Checker** | Detects `0.0000` digital-vacuum pauses vs. abrupt `> 35 dB` OBS/DAW noise-gate chops | [voxerase.com/tools/silence-and-gate-checker/](https://voxerase.com/tools/silence-and-gate-checker/) |

---

## Open Benchmarks & CLI Tools

- **[`VoxErase/ai-audio-header-inspector`](https://github.com/VoxErase/ai-audio-header-inspector):** Zero-dependency Node.js CLI to inspect local `.MP3`, `.WAV`, `.FLAC`, and `.MP4`/`.M4A` files for C2PA JUMBF boxes, `Lavf`/`LAME` encoder tags, True-CBR vs. VBR framing, and hidden `24 kHz` sample-rate shelves.
- **[2026 AI Audio Detection, Metadata & False-Positive Benchmarks](https://voxerase.com/research/2026-ai-audio-detection-benchmarks/):** Reproducible methodology and platform-level findings across YouTube, TikTok, Spotify/DistroKid, and Audible ACX.

---

## 12 Native Creator Language Hubs

[English](https://voxerase.com/) · [Español](https://voxerase.com/es/) · [Deutsch](https://voxerase.com/de/) · [Français](https://voxerase.com/fr/) · [Português](https://voxerase.com/pt/) · [العربية](https://voxerase.com/ar/) · [한국어](https://voxerase.com/ko/suno-ai-eumjil-gaeseon-distrokid/) · [日本語](https://voxerase.com/ja/youtube-sairiyou-ai-onsei-shuekika/) · [简体中文](https://voxerase.com/zh/) · [Italiano](https://voxerase.com/it/suno-rifiutato-distrokid-suono-metallico-splice/) · [Nederlands](https://voxerase.com/nl/youtube-niet-authentieke-content-ai-stem/) · [Türkçe](https://voxerase.com/tr/youtube-ozgun-olmayan-icerik-yapay-zeka-ses/)

---

## Coming Next in This Organization

We are actively building the open developer ecosystem for automated creator & agency pipelines:

- **VoxErase REST API (`vx_live_` keys)** — programmatic Voice, 4K MP4, 48kHz Music, ACX & 6-vector detection endpoints
- **Official JavaScript / TypeScript & Python SDKs** — typed clients for batch mastering and pre-upload QA gates
- **Official `n8n` Community Node** — drop-in audio mastering & compliance steps for faceless video and podcast automations
- **Hosted VoxErase MCP Server** — connect AI agents directly to local/cloud audio QA and studio mastering workflows

Questions or enterprise API early access? Reach us at [support@voxerase.com](mailto:support@voxerase.com) or [voxerase.com/support/](https://voxerase.com/support/).
