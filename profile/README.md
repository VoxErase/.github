[![VoxErase — AI Voice, 4K MP4 Video & 48kHz Music Humanization, Broadcast Mastering & Forensic Detection](https://raw.githubusercontent.com/VoxErase/.github/main/assets/voxerase-banner.svg)](https://voxerase.com/)

[![Verified Domain: voxerase.com](https://img.shields.io/badge/Verified_Domain-voxerase.com-E6007A?style=flat-square)](https://voxerase.com/)
[![npm: ai-audio-header-inspector](https://img.shields.io/badge/npm-ai--audio--header--inspector-0A0B0D?style=flat-square&logo=npm)](https://www.npmjs.com/package/ai-audio-header-inspector)
![0 Dependencies](https://img.shields.io/badge/Dependencies-0-10B981?style=flat-square)
[![12 Native Languages](https://img.shields.io/badge/Native_Languages-12-7C3AED?style=flat-square)](https://voxerase.com/directory/)
[![MIT License](https://img.shields.io/badge/License-MIT-334155?style=flat-square)](https://github.com/VoxErase/ai-audio-header-inspector/blob/main/LICENSE)

# VoxErase

**Studio Humanization, Broadcast LUFS/ACX Mastering & Forensic Detection for AI Voice, 4K MP4 Video & 48kHz Music** — [https://voxerase.com](https://voxerase.com/)

Built for YouTube & TikTok creators, Suno & Udio musicians, podcast producers, indie audiobook authors, and verification teams tackling **AI audio watermark & metadata inspection**, **ElevenLabs / OpenAI TTS / NotebookLM voice humanizer** workflows, **Suno & Udio 48kHz mastering**, **C2PA JUMBF & SynthID provenance** auditing, **YouTube inauthentic content audio** compliance, **DistroKid ACRCloud** & **SubmitHub v4.3** screening, and **Audible ACX 192kbps CBR** delivery.

---

## VoxErase Cloud Studios — Clean, Master & Detect AI Audio (Try Free · No Card)

| Cloud Studio | What It Delivers | Launch Studio |
| :--- | :--- | :--- |
| **1. Voiceover & 4K MP4 Video Cleaning Studio** | Humanizes ElevenLabs, OpenAI TTS, Fish Audio, NotebookLM & CapCut voiceovers and stream-copies `1080p/4K .MP4 / .MOV` video with `0` re-encoding loss & `1.0000x` lip-sync lock. | [Voice Humanizer](https://voxerase.com/voice-humanizer/) · [4K MP4 Voice Cleaner](https://voxerase.com/mp4-ai-voice-cleaner/) |
| **2. 48kHz / 24-Bit AI Music Mastering Studio** | Clears high-frequency metallic shimmer, post-2-minute muffle & generator tags on Suno / Udio tracks (`-14.0 LUFS` true-stereo + `0.00 st` Exact-Key DAW mode). | [AI Music Mastering Studio](https://voxerase.com/ai-music-humanizer/) |
| **3. 6-Vector AI Voice, Song & Scam Detection Studio** | Multi-band forensic detector for speech, stereo music, `.MP4` videos & WhatsApp/voicemail scam clips (`< 8%` false-positive guard on real studio mics). | [AI Voice Detector](https://voxerase.com/ai-voice-detector/) · [AI Music Detector](https://voxerase.com/ai-music-detector/) |
| **4. 6-of-6 Audible / ACX Audiobook Mastering** | Exports compliant `44.1 kHz · 192 kbps True-CBR MP3` chapters (`-20.2 dB RMS`, `≤ -3.2 dB` peak, natural room air & head/tail padding). | [Audible / ACX Mastering](https://voxerase.com/acx-audiobook-mastering/) |

> **Free No-Card Studio Trial:** Test **3 Voice/Video exports + 3 AI Music exports + 3 daily 6-vector forensic scans** free at **[voxerase.com](https://voxerase.com/)** with 24-hour ephemeral vault privacy (`0` AI training on creator files).

---

## 2026 Architecture & Competitor Comparison Matrix

| Approach / Category | Free Trial Before Paying | Voice + 1080p/4K `.MP4` Pass-Through | `48kHz / 24-Bit` Music + `0.00 st` Exact Key | `6-of-6` Audible ACX `192kbps` CBR | Calibrated `< 8%` False-Positive Detector + `5` `$0` Browser Checkers | Engineering Comparison |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **[VoxErase V2 Cloud Studio](https://voxerase.com/)** | **Yes (`3+3` No-Card Trial)** | **Yes** (`0` video re-encode loss) | **Yes** (`-14 LUFS` true-stereo) | **Yes** (`-20.2 dB RMS` / `≤ -3.2 dB` peak) | **Yes** (`12` native languages) | [VoxErase Platform Directory](https://voxerase.com/directory/) |
| **Local Python Band-Reject CLI Scripts** | Local DIY | No `.MP4` video muxing | Fixed bass/treble notch-carving artifacts | No LUFS or ACX mastering | Terminal setup barrier; no multi-vector audit | [Online Studio vs. Python Scripts](https://voxerase.com/guides/ai-audio-fingerprint-remover-online-vs-python/) |
| **Music-Only No-Trial Paywalls (`Undetectr`)** | **No** (`$0` free test before paywall) | **No** (music-only) | Music-only (`0` free preview) | No | English-only (`0` local browser checkers) | [VoxErase vs. Undetectr](https://voxerase.com/compare/voxerase-vs-undetectr/) |
| **Detect-Only Scanners (`AI Voice Detector` / `SubmitHub Checker`)** | Limited checker | Flags audio without fixing | Flags tracks without mastering | No | Scanner only; cannot clean or master flagged files | [vs. AI Voice Detector](https://voxerase.com/compare/voxerase-vs-aivoicedetector/) · [vs. SubmitHub Checker](https://voxerase.com/compare/voxerase-vs-submithub-checker/) |
| **Podcast Noise & Filler Cleaners (`Cleanvoice AI` / `iZotope RX`)** | Varies | Human mic noise / filler focus | Leaves AI music shimmer untouched | Manual multi-step workflow | Leaves C2PA/JUMBF tags & `24 kHz` synthesis shelves intact | [vs. Cleanvoice AI](https://voxerase.com/compare/voxerase-vs-cleanvoice/) · [vs. iZotope RX](https://voxerase.com/compare/voxerase-vs-izotope-rx/) |

---

## 2026 Platform Audio & AI Screening Specifications

| Platform / Screening Pipeline | Target Loudness & True Peak | Required Delivery Format | Common Rejection & Flag Triggers |
| :--- | :--- | :--- | :--- |
| **YouTube YPP / Altered Content** | `-14.0 LUFS` · `≤ -1.0 dBTP` | `48 kHz` AAC / PCM in `.MP4` or `.MOV` | Embedded `c2pa`/`jumb` manifests, `24 kHz` TTS shelves (`12 kHz` Nyquist cliff), `0.0000` dead-zero pauses between sentences |
| **Spotify & DistroKid / ACRCloud** | `-14.0 LUFS` · `≤ -1.0 dBTP` (`-2.0 dBTP` loud masters) | `44.1 / 48 kHz` · `16/24-Bit` Stereo WAV | High-band `10–18 kHz` diffusion shimmer, post-2-minute spectral muddiness, `Lavf` / generator container strings |
| **TIDAL & Deezer** | `-14.0 to -15.0 LUFS` · `≤ -1.0 dBTP` | `44.1 / 48 kHz` · `24-Bit` Stereo FLAC / WAV | C2PA `trainedAlgorithmicMedia` assertions, fake upsampled `16 kHz` MP3 shelves wrapped in `48 kHz` WAV containers |
| **TikTok FYP & Short-Form Video** | `-14.0 LUFS` · `≤ -1.0 dBTP` | `48 kHz` Stereo AAC in `1080p/4K .MP4` | CapCut/editor C2PA tags, robotic flat-pitch TTS narration, audio/video drift from double re-encoding |
| **SubmitHub v4.3 AI Song Checker** | Dynamic crest `≥ 8 dB` · `≤ -1.0 dBTP` | `44.1 / 48 kHz` Stereo WAV or `320 kbps` MP3 | Brickwalled `-7 LUFS` clipping, stereo phase smear, unmastered Suno/Udio upper-mid metallic glare |
| **Audible / ACX AudioLab** | `-23.0 to -18.0 dB RMS` · `≤ -3.0 dB` Peak | Exact `44.1 kHz` · `192+ kbps True-CBR` MP3 | VBR MP3 framing, `48 kHz` sample clock, noise floor `> -60 dB` or `< -85 dBFS` gated zeroes, missing `0.5–1s` head / `1–5s` tail room tone |

---

## Open-Source CLI: `npx ai-audio-header-inspector`

Inspect any local `.MP3`, `.WAV`, `.FLAC`, or `4K .MP4`/`.M4A` file in milliseconds with **`0` dependencies** and **`0` network uploads** ([`VoxErase/ai-audio-header-inspector`](https://github.com/VoxErase/ai-audio-header-inspector)):

```bash
npx ai-audio-header-inspector sample.mp3
```

```text
=== AUDIO PROVENANCE & HEADER REPORT: sample.mp3 ===
File Size       : 942.6 KB
Container       : MP3 (MPEG Audio Layer III)
Sample Rate     : 24000 Hz | Channels: 1
Bitrate / Mode  : 128 kbps (True CBR)
Clock Analysis  : LOW CLOCK SHELF (24000 Hz -> 12.00 kHz Nyquist ceiling). Typical of raw TTS/speech synthesis exports; fails Audible ACX (44.1 kHz) and studio broadcast specs (44.1/48 kHz).
C2PA / JUMBF    : c2pa, jumb, trainedAlgorithmicMedia
Encoder Strings : FFmpeg Muxer (Lavf) [Lavf60.16.100] ; LAME MP3 Encoder [LAME3.100]
ID3v1 Footer    : None
Overall Verdict : PROVENANCE_TAGS_DETECTED
```

Full reproducible methodology & dataset: **[2026 AI Audio Detection, Metadata & False-Positive Benchmarks](https://voxerase.com/research/2026-ai-audio-detection-benchmarks/)**.

---

## 5 Free Zero-Signup On-Device Browser Diagnostic Tools (Pre-Upload Checkers)

Every pre-upload checker below runs **100% locally in your browser** (`$0` cloud upload, zero login, files never leave your device):

| Pre-Upload Browser Checker | What It Measures Locally | Direct Link |
| :--- | :--- | :--- |
| **All 5 Free Checkers Hub** | Drop once, inspect across all 5 diagnostic engines | [voxerase.com/tools/](https://voxerase.com/tools/) |
| **C2PA & AI Metadata Inspector** | RIFF/WAVE, MP3/ID3, FLAC & MP4 `jumb`/`c2pa` provenance boxes, `Lavf`/`LAME` tags & X.509 cryptographic signers | [voxerase.com/tools/c2pa-metadata-inspector/](https://voxerase.com/tools/c2pa-metadata-inspector/) |
| **ITU-R BS.1770-4 LUFS Meter** | Integrated, Short-Term (3s), Momentary (400ms) LUFS, 4x True Peak (`dBTP`), LRA & clipping headroom predictor | [voxerase.com/tools/lufs-loudness-meter/](https://voxerase.com/tools/lufs-loudness-meter/) |
| **6-Gate Audible / ACX Checker** | Exact `44.1 kHz`, `192+ kbps True-CBR MP3`, RMS (`-23` to `-18 dB`), `-3.0 dB` peak, room floor & head/tail padding | [voxerase.com/tools/acx-audio-checker/](https://voxerase.com/tools/acx-audio-checker/) |
| **0–24 kHz Spectrogram Analyzer** | Client-side 2048-pt FFT spectrogram, Nyquist cutoff shelf detection & PNG snapshot export | [voxerase.com/tools/audio-spectrogram-analyzer/](https://voxerase.com/tools/audio-spectrogram-analyzer/) |
| **Noise-Gate & Silence Checker** | Detects `0.0000` digital-vacuum pauses vs. abrupt `> 35 dB` OBS/DAW noise-gate chops | [voxerase.com/tools/silence-and-gate-checker/](https://voxerase.com/tools/silence-and-gate-checker/) |

---

## 12 Native Creator Language Hubs

[English](https://voxerase.com/) · [Español](https://voxerase.com/es/) · [Deutsch](https://voxerase.com/de/) · [Français](https://voxerase.com/fr/) · [Português](https://voxerase.com/pt/) · [العربية](https://voxerase.com/ar/) · [한국어](https://voxerase.com/ko/suno-ai-eumjil-gaeseon-distrokid/) · [日本語](https://voxerase.com/ja/youtube-sairiyou-ai-onsei-shuekika/) · [简体中文](https://voxerase.com/zh/) · [Italiano](https://voxerase.com/it/suno-rifiutato-distrokid-suono-metallico-splice/) · [Nederlands](https://voxerase.com/nl/youtube-niet-authentieke-content-ai-stem/) · [Türkçe](https://voxerase.com/tr/youtube-ozgun-olmayan-icerik-yapay-zeka-ses/)

---

## Coming Next in This Organization

- **VoxErase REST API (`vx_live_` keys)** — programmatic Voice, 4K MP4, 48kHz Music, ACX & 6-vector detection endpoints
- **Official JavaScript / TypeScript & Python SDKs** — typed clients for batch mastering and pre-upload QA gates
- **Official `n8n` Community Node** — drop-in audio mastering & compliance steps for faceless video and podcast automations
- **Hosted VoxErase MCP Server** — connect AI agents directly to local/cloud audio QA and studio mastering workflows

Questions or enterprise API early access? Reach us at [support@voxerase.com](mailto:support@voxerase.com) or [voxerase.com/support/](https://voxerase.com/support/).
