# AlphaCut ✂️

**Free, open-source background removal and text animation tool that runs in your browser.**
Nothing to install, no sign-up, no watermark. Your video never leaves your computer.

👉 **Use it here:** https://dilliedits.github.io/alphacut/

## Features

### 🟩 Green / Blue screen removal
- Pick the key colour by clicking the video (🎯 Pick button)
- Similarity, Smoothness (soft edges) and Spill removal (cleans the green glow)
- Real-time preview with GPU (WebGL)

### 🤖 AI auto cut (no green screen needed)
- Cuts out people from any background using Google MediaPipe
- Two models: **Quality** (hair + body) and **Fast** (selfie)
- Threshold, edge softness and invert controls

### ✨ Text animation
- 9 presets: Pop Bounce, Slide Up Mask, Typewriter, Blur Reveal, Drop Bounce, Wave, Glitch RGB, Kinetic Zoom, Highlight Box
- Out animation, outline, shadow, custom colours
- Tamil fonts that render correctly (Noto Sans Tamil, Anek Tamil, Baloo Thambi 2), plus Poppins and Bebas Neue
- 16:9, 9:16 (Reels / Shorts) and 1:1 canvas

### 📦 Transparent export
- **PNG sequence (.zip)**: works in Premiere Pro, DaVinci Resolve and After Effects
- **Transparent WebM**: fast real-time export (best for web / OBS)

## Importing into your editor

| Editor | How |
|---|---|
| Premiere Pro | Import → select the first PNG → tick **Image Sequence** |
| DaVinci Resolve | Drag the folder into the Media Pool; it is detected as a sequence |
| After Effects | File → Import → tick **PNG Sequence** |

Need a single `.mov` with alpha (ProRes 4444)? Run this in the unzipped folder:

```bash
ffmpeg -framerate 30 -i frame_%05d.png -c:v prores_ks -profile:v 4444 -pix_fmt yuva444p10le out.mov
```

## Run it locally

It is a single file. Download `index.html` and open it in **Google Chrome**.
An internet connection is needed the first time, to load the fonts and the AI model.

## Roadmap
- [ ] Video transitions pack
- [ ] DaVinci Resolve Fusion macros (`.setting`) export
- [ ] After Effects script (`.jsx`) export for text animations
- [ ] Higher-quality AI roto (hair-level edges) in a desktop version

## Contributing
Pull requests and ideas are welcome. Open an issue to suggest a new effect or text animation.

## License
[MIT](LICENSE): free for personal and commercial use.
