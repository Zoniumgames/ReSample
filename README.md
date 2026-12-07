# ReSample v0.3.0 — Visual Editing Update
Windows x64 VST3 + Standalone. JUCE 8.0.4 / C++17. Manual GitHub Actions workflow.

Drag a file into the waveform or use Open file. Root note is detected on load; use arrows to change it. Purple keyboard stripe marks the root. Playback modes are buttons. Drag loop handles directly; playback starts at the natural beginning (reverse starts at the end). Drag waveform to select; Shift-drag bypasses loop handles. Click to place the insertion cursor. Cut removes selection; Trim keeps selection. Fades, normalize and reverse affect selection or entire sample if none. Silence inserts one second at cursor. Undo/Redo retain up to eight edits. Drag overview center to pan, edges to zoom, or use mouse wheel over waveform. ADSR graph follows knobs. White line shows a current playback voice.

Build: upload repository contents including .github, Actions > Windows x64 > Run workflow. No automatic builds. Previous v0.2.2 archive unchanged. Recording, external FX hosting and independent time stretching remain pending. Source revision has not been compiled or tested in Windows.
