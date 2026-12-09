<div align="center">

# ReSample

### More than a sampler. Your sound design workflow in one plugin.

**A free, modern chromatic sampler and audio editor by Zonium.**

![Version](https://img.shields.io/badge/version-0.6.2-B49AF0?style=for-the-badge)
![Status](https://img.shields.io/badge/status-BETA-F0B95B?style=for-the-badge)
![Price](https://img.shields.io/badge/price-FREE-78C6A3?style=for-the-badge)

![Windows](https://img.shields.io/badge/Windows-x64-0078D4?style=flat-square&logo=windows&logoColor=white)
![VST3](https://img.shields.io/badge/VST3-Instrument-B49AF0?style=flat-square)
![Standalone](https://img.shields.io/badge/Standalone-Available-34343E?style=flat-square)
![C++](https://img.shields.io/badge/C%2B%2B-17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![JUCE](https://img.shields.io/badge/JUCE-8.0.4-83B819?style=flat-square&logo=juce&logoColor=white)

[Features](#-features) · [Analog Studio](#-analog-studio-interface) · [Installation](#-installation) · [Roadmap](#-roadmap) · [Build from source](#-build-from-source) · [Feedback](#-feedback)

<img src="assets/resample-analog.png" alt="ReSample v0.6.2 Analog theme with brushed aluminum panel, metallic knobs and spectral waveform" width="900">

<sub>ReSample v0.6.2 — Analog theme. Actual plugin screenshot.</sub>

</div>

---

## 🎹 Overview

ReSample combines the immediacy of a classic chromatic sampler with an integrated waveform editor, a five-slot external VST3 effects rack, and a self-contained preset library.

Turn a recording, a drum hit, a vocal, or a synthesizer sample into a playable instrument. Edit it, shape its envelope, audition your favorite effects, render the FX chain into the audio, and save the result as a reusable instrument — without leaving ReSample.

Built for producers who enjoy hands-on sound design, fast experimentation, and a clean, focused workflow.

> **Beta v0.6.2 — Analog Studio Update:** The latest Windows build has passed hands-on testing in REAPER, including theme switching, presets and FX. Wider DAW, system, and third-party plugin compatibility testing is welcome.

## 🎨 Analog Studio Interface

A hardware-inspired interface, entirely rendered in C++ and JUCE. The Analog Studio Update brings the tactile look of professional studio equipment to ReSample while preserving its existing sampling and editing workflow.

- **Analog:** brushed aluminum control panel and machined metallic knobs (default).
- **Analog Dark:** dark metal finish with the same hardware-inspired details.
- **Modern:** the original minimalist interface.
- Procedural metal finishes, angular reflections, engraved details, beveled buttons, subtle indicator lights and recessed parameter displays.
- Cached static artwork and live parameter indicators — no external textures, PNGs, SVG assets or pre-rendered 3D graphics are required by the plugin interface.
- Theme preference is saved locally, independently of instrument presets.

<div align="center">
<img src="assets/resample-analog-dark.png" alt="ReSample v0.6.2 Analog Dark theme with stereo spectral waveform and metallic knobs" width="900">
<br>
<sub>Analog Dark — actual plugin screenshot from v0.6.2.</sub>
</div>

### ✨ A little hidden feature

Click the **ReSample logo** in the upper-left corner to open the appearance menu. Hovering over the logo subtly brightens it. Choose Analog, Analog Dark or Modern to change the interface instantly — no additional toolbar button and no restart required.

> The interface artwork is generated in code. The screenshots in this README are documentation images, not assets used by the plugin.

## ✨ Features

### 🎛️ Sampler engine

- Up to 32 voices of polyphony and MIDI-controlled chromatic playback.
- Gate, One Shot, Forward Loop and Ping Pong playback modes.
- Reverse and Loop Only controls.
- Gain, pan, pitch tuning and playback speed controls.
- Automatic root-note detection with manual adjustment and a visual MIDI keyboard.
- Interactive sample and loop boundaries.

### 🌈 Advanced waveform display

- Classic and Spectral waveform modes.
- FFT-based color visualization of dominant frequency bands.
- Separate left and right waveform lanes for stereo samples.
- Smooth zoom and navigation with a waveform overview.
- BPM-synchronized musical grid and optional snapping.
- Cached peak rendering for consistent amplitude visualization across zoom levels.

### 📐 Envelope and audio editor

- Attack, Decay, Sustain and Release controls with a live, adaptive time-scale graph.
- Editable parameter values with readable units.
- Normalize, trim, cut, fade in/out and insert silence.
- Reverse the entire sample or a selected region.
- Mono to Stereo and Stereo to Mono conversion.
- Undo and Redo for supported audio editing operations.

### 🔌 External VST3 effects rack

One of ReSample's defining features: bring your own compatible VST3 effects into the sampler.

- Five FX slots with individual plugin editor windows.
- Searchable, categorized FX browser.
- Background scanning, progress indication and manual rescanning.
- Persistent plugin catalog shared across sessions and instances.
- FX auditioning and offline processing directly into the sample.
- Recall unrendered effects and their saved settings when loading presets, provided the original plugins are installed and compatible.

### 💾 Sound library and presets

- Self-contained `.rspreset` files containing sample audio, instrument parameters and saved FX states.
- Save, Save As, Search, Import, Export, Rename and Delete.
- Shared preset library across ReSample instances.
- Organized categories: BASS, SYNTH, LEAD, BELL, PAD, PLUCK, DRUM, KEYS, FX and OTHER.
- DAW project state serialization for restoring your instrument and settings.
- CLEAR resets the current instrument without deleting your preset library or FX catalog.

## ⚡ Workflow

```text
Import audio → Edit sample → Shape ADSR → Add VST3 FX
                                ↓
                  Audition / Render FX chain
                                ↓
                   Play & save your instrument
```

Load a sample, set its root note and playback mode, shape the sound, and store your creation as a portable ReSample preset. Render effects when you want the processed sound baked into the sample, or preserve the FX settings for later editing.

## 🖥️ Platform support

| Platform | Architecture | Format | Status |
| :--- | :--- | :--- | :--- |
| 🪟 Windows | x64 | VST3 / Standalone | ✅ Available in beta |
| 🐧 Linux | To be confirmed | Planned | 🚧 Coming soon |
| 🍎 macOS | To be confirmed | Planned | 🚧 Coming soon |

**Linux and macOS are on the roadmap.** Native builds, packaging and host compatibility must be validated before release. No release dates have been announced.

## 📦 Installation

### Windows — VST3

1. Download the latest Windows build from this repository's [**Releases**](../../releases) section. Alternatively, build from source using the instructions below.
2. Extract the downloaded archive.
3. Copy the entire `ReSample.vst3` bundle into:

   ```text
   C:\Program Files\Common Files\VST3\
   ```

4. Rescan VST3 plugins in your DAW.
5. Add ReSample as a virtual instrument on a MIDI or instrument track.

### Windows — Standalone

Extract the standalone build and run `ReSample.exe`. Configure the audio device and MIDI input as needed. A DAW is not required.

### 📂 Local data

```text
Documents/
└── Zonium/
    └── ReSample/
        ├── Appearance.txt
        ├── FXCatalog.xml
        └── Presets/
            ├── BASS/
            ├── SYNTH/
            ├── LEAD/
            ├── BELL/
            ├── PAD/
            ├── PLUCK/
            ├── DRUM/
            ├── KEYS/
            ├── FX/
            └── OTHER/
```

## 🗺️ Roadmap

The roadmap is a development guide, not a fixed release schedule. Features and version numbers may change based on beta feedback.

| Milestone | Focus | Status |
| :--- | :--- | :--- |
| v0.6.0 | Advanced waveform, FX browser and sound library | ✅ Complete |
| v0.6.1 | Visual polish, zoom, ADSR and root-note fixes | ✅ Complete |
| v0.6.2 | Analog Studio, procedural UI, hidden theme menu and Warp text fix | ✅ Current beta |
| v0.6.x | Broader compatibility, performance and stability testing | 🔬 Beta testing |
| v0.7.x | Warp and independent time stretching | 📋 Planned |
| v0.8.x | Loop crossfade and resonant filters | 📋 Proposed |
| v0.9.x | Modulation and additional sound-design tools | 📋 Proposed |
| v1.0.0 | First stable public release | 🎯 Goal |

### 🚀 Coming soon

- [ ] **Warp:** time stretching independent of pitch.
- [ ] Loop crossfade for smoother loop transitions.
- [ ] Low-pass, high-pass and band-pass filters.
- [ ] LFO-based parameter modulation.
- [ ] Linux native builds.
- [ ] macOS native builds.
- [ ] Broader DAW and external VST3 compatibility testing.
- [ ] Improved FX scanning resilience and error recovery.

## 🆕 What's new in v0.6.2

- Introduced Analog and Analog Dark alongside the original Modern theme.
- Added realistic, code-generated metallic knobs, brushed panels, beveled controls and shaded piano keys.
- Added a hidden appearance menu accessible from the ReSample logo, with subtle hover feedback.
- Saved the last selected appearance between sessions.
- Corrected the Warp placeholder text to `WARP - COMING SOON`.
- Retained the existing sampling engine, waveform editor, FX hosting and preset system from v0.6.1.

## 🧪 Beta notes

- Windows x64 is the currently tested target; other platforms are not yet supported.
- REAPER is the primary validated DAW. Other VST3 hosts may work but have not been comprehensively tested.
- Sample import currently accepts files up to five minutes long. Mono and stereo audio are supported; available codecs depend on the build.
- External FX run in-process. A faulty or incompatible third-party plugin may cause instability or interrupt scanning.
- Unrendered effects in presets require the corresponding compatible VST3 plugins on the destination system. Rendered audio does not require those effects to reproduce the baked-in processing.
- Warp is not implemented in the current beta.

Keep a backup of important projects and presets while testing beta builds.

## 🛠️ Build from source

### Requirements

- Git
- CMake 3.22 or newer
- Visual Studio 2022 with the Desktop development with C++ workload and Windows SDK
- Internet access for JUCE and the Orbitron font dependencies

ReSample is written in C++17 using JUCE 8.0.4. The CMake configuration fetches its dependencies automatically.

Run these commands from the repository root in a configured Windows development environment:

```powershell
cmake -S . -B build -A x64
cmake --build build --config Release --parallel 2
```

Build outputs:

```text
build/ReSample_artefacts/Release/VST3/
build/ReSample_artefacts/Release/Standalone/
```

### 🤖 GitHub Actions

The included Windows x64 workflow is manually triggered:

1. Open the repository's **Actions** tab.
2. Select **Windows x64**.
3. Click **Run workflow**.
4. Once the build succeeds, download the generated artifact.

## 💬 Feedback

Beta feedback is welcome! Open an issue in the repository to report bugs, suggest improvements or share compatibility results.

For bug reports, please include:

- ReSample version, operating system and DAW version.
- VST3 or standalone format.
- Steps to reproduce and expected versus actual behavior.
- Screenshots or logs, when available.
- Names and versions of any third-party FX involved.

## 📜 License and credits

ReSample is developed by **Zonium** and intended to be available free of charge. Free distribution does not itself establish an open-source license. The current source snapshot does not include a project license; consult the repository's license terms once published before redistributing or modifying the project. Third-party dependencies retain their own licenses.

- [JUCE](https://juce.com/) — audio application and plugin framework.
- [Orbitron](https://fonts.google.com/specimen/Orbitron) — typeface, distributed under the SIL Open Font License.

---

<div align="center">

**ReSample by Zonium**

*Create. Transform. Resample.*

⭐ If ReSample becomes part of your workflow, consider starring the repository.

</div>
