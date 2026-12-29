<div align="center">

<img src="https://raw.githubusercontent.com/RustinaCo/.github/main/assets/banner.svg" width="100%" alt="Rustina — Pure Rust Mobile Apps, ArtCraft Android Ports, and Native AI Inference">

# Rustina (`RustinaCo`)

### Rewriting essential desktop & creative software in pure Rust — and engineering lightweight native tools from the ground up.

[![Rustina Office v2.0.0](https://img.shields.io/badge/Rustina_Office-v2.0.0_Released-2563eb?style=for-the-badge&logo=android&logoColor=white)](https://github.com/RustinaCo/Office/releases/latest)
[![Rustina CaDroid v1.0.0](https://img.shields.io/badge/Rustina_CaDroid-v1.0.0_Released-e5242b?style=for-the-badge&logo=android&logoColor=white)](https://github.com/RustinaCo/Autocad/releases/latest)
[![Rustina Photos v1.0.0](https://img.shields.io/badge/Rustina_Photos-v1.0.0_Released-0E7EE8?style=for-the-badge&logo=android&logoColor=white)](https://github.com/RustinaCo/Photoshop/releases/latest)
[![Office Stars](https://img.shields.io/github/stars/RustinaCo/Office?style=for-the-badge&logo=github&label=Office%20Stars&color=f59e0b)](https://github.com/RustinaCo/Office)
[![rust-llama Beta](https://img.shields.io/badge/rust--llama-Beta-10b981?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/RustinaCo/llama.rs)
[![Pure Rust](https://img.shields.io/badge/Built_With-Pure_Rust-b7410e?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Lead Maintainer](https://img.shields.io/badge/Director-@programmer--1998-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/programmer-1998)

</div>

---

## What is Rustina?

**Rustina** is an open-source software organization dedicated to building and porting high-performance, zero-bloat applications in **pure Rust**.

Our focus is twofold:
1. **Porting open-source Rust creative & productivity suites to Android** — starting with the clean-room applications built by the **ArtCraft** team ([`storytold`](https://github.com/storytold)), adapted for touchscreens, tablets, and offline mobile workflows.
2. **Engineering lightweight Rust systems & AI software** — small, fast, dependency-minimal tools that run anywhere without heavy runtimes or cloud lock-in.

> Every application we ship prioritizes **offline privacy**, **tiny binary footprints**, **memory safety**, and **zero ads or subscriptions**.

---

## Flagship Initiative: ArtCraft Suites on Android

Our primary mission is bringing the **ArtCraft** open-source Rust desktop applications to **Android phones and tablets** — preserving full desktop capability while redesigning the shell, touch gestures, file pickers, and adaptive tablet layouts for mobile.

| Status | Rustina App | Upstream Engine | Description & Capabilities | Links |
| :---: | :--- | :--- | :--- | :--- |
| ✅ **Released (`v2.0.0`)** | **Rustina Office** | [WordCraft](https://github.com/storytold/wordcraft) · [GridCraft](https://github.com/storytold/gridcraft) · [DeckCraft](https://github.com/storytold/deckcraft) | Complete **Android Office Suite** (**Write** for Word `.docx`, **Tables** for Excel `.xlsx`, **Slides** for PowerPoint `.pptx`). **100% offline** with **zero internet permission**, full ribbon UI, 500+ spreadsheet formulas, charts, animations, PDF export, and automatic 8"+ tablet desktop mode. | [**Repository**](https://github.com/RustinaCo/Office) · [**Download APKs**](https://github.com/RustinaCo/Office/releases/latest) |
| ✅ **Released (`v1.0.0`)** | **Rustina Photos** | [PhotoCraft](https://github.com/storytold/photocraft) | Free, lightweight, **Photoshop-class layered image editor for Android 8+**. **100% offline** with **zero permissions** and **no ads**, Vulkan GPU canvas, PSD/PSB/PNG/JPG/RAW support, 14 real desktop panels, pinch-zoom brush guard, 22 Persian/Arabic RTL fonts, and illustrated EN/FA PDF guides. | [**Repository**](https://github.com/RustinaCo/Photoshop) · [**Download APKs**](https://github.com/RustinaCo/Photoshop/releases/latest) |
| ✅ **Released (`v1.0.0`)** | **Rustina CaDroid** | [CADCraft](https://github.com/storytold/cadcraft) | Free, lightweight, **AutoCAD-class 2D CAD drafting app for Android 8+**. **100% offline** with **zero permissions** and **no ads**, DXF/DWG/SVG/PDF support, floating precision crosshair, magnetic 26 dp OSNAP, partial deselection, 83 tools, 22 Persian/Arabic RTL fonts, and illustrated EN/FA PDF guides. | [**Repository**](https://github.com/RustinaCo/Autocad) · [**Download APKs**](https://github.com/RustinaCo/Autocad/releases/latest) |

---

## AI & Systems Lab (Beta)

Alongside our mobile application ports, Rustina develops native Rust infrastructure and local AI tooling:

| Status | Project | Highlights | Links |
| :---: | :--- | :--- | :--- |
| 🧪 **Beta** | **rust-llama** (`llama.rs`) | Featherweight, **CPU-only LLM inference engine in pure Rust** (~1 MB static binary, only 2 crate dependencies, zero C/C++ toolchain). Features x86-64 AVX2 SIMD kernels, GGUF quantized model execution (Qwen3 / Llama families), `prune-vocab` tooling, and a built-in OpenAI-compatible HTTP server. Currently in **active beta testing**. | [**Repository**](https://github.com/RustinaCo/llama.rs) · [**Issues & Feedback**](https://github.com/RustinaCo/llama.rs/issues) |

---

## Why Pure Rust?

- **Zero Bloat & Tiny Footprints**: Native machine code without heavy VM wrappers, Electron shells, or bloated runtime dependencies.
- **Offline & Privacy-First**: Apps like Rustina Office don't even request Android's `INTERNET` permission — your documents and data never leave your device.
- **Memory Safe & Reliable**: Rust's ownership model eliminates whole classes of crashes and memory bugs in complex document parsers, image pipelines, and inference kernels.
- **Open Source from Core to Shell**: Transparent codebases under permissive open-source licenses (`MIT` / `Apache-2.0`).

---

## Leadership & Maintainership

Rustina (`RustinaCo`) is founded and directed by **Sina Khanzadeh** ([@programmer-1998](https://github.com/programmer-1998)):

- **GitHub**: [@programmer-1998](https://github.com/programmer-1998)
- **Website**: [sina-khanzadeh.ir](https://sina-khanzadeh.ir)
- **Email**: [khanzadeh.1377@gmail.com](mailto:khanzadeh.1377@gmail.com)

---

## Get Involved

- ⭐ **Star our repositories** ([`RustinaCo/Office`](https://github.com/RustinaCo/Office), [`RustinaCo/Autocad`](https://github.com/RustinaCo/Autocad), [`RustinaCo/Photoshop`](https://github.com/RustinaCo/Photoshop), [`RustinaCo/llama.rs`](https://github.com/RustinaCo/llama.rs)) to support pure-Rust mobile and AI software.
- 📱 **Try Rustina Office, CaDroid & Photos on Android** — grab signed APKs from [Office v2.0.0](https://github.com/RustinaCo/Office/releases/latest), [CaDroid v1.0.0](https://github.com/RustinaCo/Autocad/releases/latest), or [Photos v1.0.0](https://github.com/RustinaCo/Photoshop/releases/latest).
- 🐛 **Report bugs or test beta builds** — open an issue or join [Discussions](https://github.com/RustinaCo/Office/discussions) to help shape future releases across the Rustina suite.
- 🤝 **Contribute** — see our organization [Contributing Guide](https://github.com/RustinaCo/.github/blob/main/CONTRIBUTING.md) and [Security Policy](https://github.com/RustinaCo/.github/blob/main/SECURITY.md).
