# BaWave

A real-time Web Audio spectrum analyzer, pitch detector, interactive piano visualizer, and engine RPM analyzer in a single `index.html` file.

## Features

- **Pitch Detector:** Chromatic tuner (`45 Hz – 2400 Hz`, `A4 = 440 Hz`) displaying the detected note, exact frequency, cents deviation (`±6¢` in-tune indicator), and live input level.
- **Spectrum (`Bars` & `Line`):** Logarithmic `45 Hz – 10 kHz` spectrum visualizer with falling peak caps, fundamental pitch marker, and an interactive crosshair to inspect any frequency and note.
- **Piano:** Live multi-octave keyboard (`C1–B6`) that highlights detected notes and plays synthesized reference tones when tapped.
- **Engine Analyzer:** Estimates RPM, firing/crank frequencies, `0.5×–6×` harmonic orders, smoothness, tone balance, and decel pops for 2-stroke (`2T`) and 4-stroke (`4T`) engines (`1–12` cylinders).
- **Controls:** `Hold / Resume` button to freeze the live display and a Dark / Light theme toggle.

## Notes

- **Microphone Access:** Runs directly in the browser via GitHub Pages (`HTTPS` is required by browsers for microphone input).
- **Privacy:** All audio analysis happens locally in your browser. No audio is recorded or sent anywhere.

## License

[MIT](LICENSE)