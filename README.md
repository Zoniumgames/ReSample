# ReSample 0.6.1 — Visual Polish
C++17 / JUCE 8.0.4, Windows x64 VST3 and Standalone. Derived from the user-validated 0.5.2. Warp stays Coming Soon. Orbitron is fetched by CMake as in 0.5.2.

## 0.6.1 fixes (derived from the user-tested 0.6.0)
- Integer display for pan, sustain and milliseconds without altering parameter resolution.
- Piano octave labels use MIDI 60 = C4, matching root note readout.
- ADSR continuously scaled time axis with live knob values and readable adaptive grid.
- Save button uses a floppy disk icon and keeps the existing Save action.
- Waveform uses min/max over each pixel's sample interval, cached peak blocks and cached rendered images; no abrupt switch to single-sample preview at the former cache threshold. FFT palette and stereo lanes retained.
- Preset, FX and audio engine behavior unchanged. Windows build and host verification still required for this revision.

## 0.6.0 features
- Add FX, shared on-disk catalog at Documents/Zonium/ReSample/FXCatalog.xml, background scan progress, category submenus, search and manual rescan, automatic editor opening.
- ADSR uses a seconds/milliseconds grid with a 250 ms illustrative sustain hold. Numeric controls format units and allow typed input via editable value boxes.
- Stereo waveform lanes, optional FFT dominant-band coloring, background analysis, mono duplication and stereo average, undo/redo for conversions.
- Preset menu in header: Save / Save As, search by name, category submenus, import/export, rename/delete. Self-contained .rspreset is a JUCE ValueTree binary including PCM float data, parameters, FX descriptions and state, and display settings. Shared library in Documents/Zonium/ReSample/Presets. DAW state uses the same serialization; old 0.5.2 state remains readable. External unrendered VST3 FX require the original plugin installation.

## Build
Manual GitHub Actions workflow only. No Windows compilation or runtime test was possible in the authoring environment (JUCE download unavailable). The scan worker, FX state restore, preset operations, editable controls and spectral renderer need real host testing. No sandboxing of external FX. Category quality depends on plugin metadata. Preset name-change tracking and previous/next navigation are not implemented. No migration of external FX state from old projects that never stored it. The scan is in-process; faulty plugins can crash or stall it.
