# SYNESTHESIA v1.0 test
A browser-based visual instrument and musical exploration game by antiBliss.

## Play
Download **SYNESTHESIA v1.0 test.html** and open it in Chrome or Edge. You can also serve the folder with a local HTTP server. On Windows, with Python installed:
```
python -m http.server 8000
```
Visit http://localhost:8000. Connect a Yamaha PSR-295 or other USB MIDI controller, click **Connect Yamaha / MIDI**, grant access, and play.

All processing is local in the browser. If the synth interferes with your keyboard's own sound, choose **Visuals only**. Close other MIDI apps if the device is unavailable. MIDI hardware and driver behavior vary.

## Controls
- Pitch determines colour and geometry, velocity determines intensity.
- Low notes create mountains, middle notes create crystals, high notes create stars.
- Chords create blooms; discover colours and blooms to unlock four realms.
- Sustain pedal, MIDI pitch bend, note-on/off, and channels are supported.
- Computer keys A W S E D F T G Y H U J K O L P ; and apostrophe are a fallback; Z/X shift octave, Space sustains, Esc returns from immersive view.
- Capture saves a PNG of the landscape. Panic clears stuck notes. Free flight removes journey objectives.

Test build 1.0. This is original procedural artwork, using Canvas 2D and user-triggered Web Audio synthesis; no external runtime dependencies.
