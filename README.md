# ReSample v0.2.2 — Zonium
Experimental native C++17 / JUCE 8.0.4 sampler for Windows x64.

Upload the contents of this directory (including .github) to a GitHub repository. Enable Actions, run Windows x64, download the artifact. Copy the entire ReSample.vst3 bundle into C:\Program Files\Common Files\VST3 and rescan in your DAW. Standalone is included.

Implemented source: file loading, MIDI keyboard, 32 voices, linear interpolation, ADSR, velocity, root detection, start/end and loop markers, gate/one-shot/forward/ping-pong/reverse, gain/pan/tune/speed, waveform, silence insertion at cursor, whole-sample fades, normalize, reverse, trim, embedded PCM project state. Root detection is heuristic; speed changes pitch. No recording, nested FX hosting, undo, glide, independent stretching or loop crossfade yet. No compiled binary or runtime validation is included. The engine uses a try-lock during audio processing; further realtime optimization is needed. Large samples increase project size. JUCE licensing applies; choose a compatible license before distribution.

### 0.2.2
Defer editor resize setup until controls exist; guard early resized callbacks. Stop timer before editor teardown. Windows runtime validation pending.
