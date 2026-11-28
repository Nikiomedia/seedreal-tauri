# Seedreal Shader Studio (Windows Desktop Edition)

Eigenständige Windows-Desktop-App für **Seedreal Shader Studio** – gebaut mit **Tauri 2 + Rust (Axum/Tokio)**, eingebettetem WebGL2/WebGPU-Frontend (inkl. **echter Live-HDR-Vorschau**) und direktem **FFmpeg-GPU-Export**.

Alles läuft 100 % lokal auf dem eigenen Rechner: kein Browser-Tab, kein Node.js, kein Konto, keine Cloud.

## Highlights

- **12 prozedurale GLSL-Shader-Familien × 4 Demoscene-Detailklassen (`1K` / `4K` / `16K` / `64K`)**: Apollonian, Mandelbox/KIFS, Gyroid, Plasma, Kaleido, Menger, Warp, Mandelbulb, Cyber-Gitter, Singularität, Neon-Megacity & Kristall-Grotte – inkl. Live-GLSL-Editor, 9er-Zufalls-Galerie, Multi-Scene-Übergängen und nahtlosen Loops.
- **Echte Live-HDR-Vorschau**: 60-FPS-Vorschau über WebGPU (`rgba16float` + Extended Tone Mapping) direkt auf Windows-HDR-Monitoren sowie Nits-Heatmap.
- **Prozedurale Musik & eigene Songs**: 8 Genres (Psytrance, Acid Techno, Synthwave, DnB, Cyberpunk, Deep House, Glitch/IDM, Ambient) über Web Audio `OfflineAudioContext` oder Drag & Drop eigener Songs (MP3, WAV, FLAC, OGG, M4A) mit 120-Hz-Beat-Sync.
- **High-Speed Video- & Bild-Export**:
  - **MP4 SDR (8-Bit H.264)** & **HDR10 (PQ) / HLG (10-Bit HEVC & AV1)** über NVENC GPU oder CPU (x264 / x265 / SVT-AV1)
  - **Stereo 3D** (Full/Half Side-by-Side & Top-Bottom + Anaglyph-Vorschau)
  - **16-Bit HDR-PNG** (`cICP` / `mDCv` / `cLLi`), SDR-PNG, **24-Bit WAV** und kompakte **Standalone-HTML-Demos**

## Download (Releases)

Unter **Releases** stehen zwei Varianten bereit:

1. **`SeedrealShaderStudio-v1.1.0-win64-with-ffmpeg.zip`** *(Empfohlen)* — Komplettpaket inkl. statischem `ffmpeg.exe` & `ffprobe.exe`. Einfach in einen Ordner entpacken und `SeedrealShaderStudio.exe` starten.
2. **`SeedrealShaderStudio.exe`** — Einzelne Portable-`.exe` (~10,5 MB) für Systeme, auf denen FFmpeg bereits installiert ist (oder wenn kein MP4-Export benötigt wird).

## Selbst bauen

Voraussetzungen: Windows 10/11 (Edge WebView2 ist vorinstalliert), Rust-Toolchain + MSVC Build Tools.

```powershell
cargo test --release
cargo build --release
```

Das fertige Binary liegt anschließend unter `target\release\SeedrealShaderStudio.exe`.  
Wenn das Web-Repo als Nachbarordner `..\Seedreal` vorhanden ist, synchronisiert `build.rs` die Frontend-Dateien beim Build automatisch in `frontend/`.
