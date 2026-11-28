# 💻✨ Code Editor Lyric Visualizer — Studio Edition

An interactive, cinematic **HTML5 Canvas** lyric & music visualizer styled like a glowing dark-mode VS Code / TypeScript editor. Built for creating viral TikTok, Reels, and YouTube Shorts code-lyric edits directly in your browser—complete with dynamic 2.5D camera movements, Web Audio beat synchronization, custom lyric timestamps, and one-click video export.

---

## ✨ Key Features

- **🎬 Smooth 2.5D Cinematic Camera Rig:**
  - Frame-rate independent exponential damping (zero jitter, 60+ FPS).
  - Automatic cursor-tracking pan, subtle 2.5D perspective tilt, and dynamic zoom-in / zoom-out transitions per lyric line.
  - Switchable camera modes: **2.5D Tilt**, **Zoom Only**, or **Flat**.
- **🎵 Web Audio API Beat Sync & Built-in Synth:**
  - Upload any `.mp3` / `.wav` / `.ogg` track and watch the neon glow, camera pulse, and live bottom equalizer react to the bass frequencies in real time.
  - Includes a built-in chill beat synthesizer and mechanical keyboard typing SFX for instant previewing without an audio file.
- **🎨 Studio Visual Presets & Aspect Ratios:**
  - **4 Color Themes:** *Cyber Neon*, *Dracula Pro*, *Matrix Green*, and *Sunset Synth*.
  - **Frame Formats:** Preview and record directly in **9:16 (TikTok / Reels)**, **16:9 (YouTube)**, or **Full Screen**.
  - **Customizable FX:** Adjust Neon Glow intensity, font scale, playback speed (`0.75x`–`1.25x`), ambient particles, CRT scanlines, and mirrored glass reflections.
- **📝 Live Lyric, Filename & Creator Credit Editor:**
  - Customize lyric timestamps (`seconds | code line | optional error badge`).
  - Automatically syncs the editor tab title and exported video filename with your song title, and injects your custom `// dibuat oleh @username` credit line right before the closing brace.
- **📹 One-Click Video Export:**
  - Built-in `MediaRecorder` pipeline captures both the 60 FPS Canvas animation and audio stream directly into a downloadable `.mp4` / `.webm` video file.

---

## 🚀 Quick Start

Because the entire application is self-contained in a single `index.html` file with zero build steps or external dependencies required (besides Tailwind CSS & Google Fonts CDN), you can run it immediately:

1. **Clone this repository:**
   ```bash
   git clone https://github.com/username/code-editor-lyric-visualizer.git
   cd code-editor-lyric-visualizer
   ```
2. **Open in your browser:**
   - Double-click `index.html`, or
   - Serve it locally using VS Code **Live Server** or Python:
     ```bash
     python -m http.server 8080
     ```
3. **Customize & Export:**
   - Click **Upload MP3** to load your audio track.
   - Open **Settings** or **Lirik & Nama** to adjust your song title, `@username` credit, theme, and lyric timestamps.
   - Click **Download** to automatically record and save the final video.

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `Space` | Play / Pause animation & audio |
| `R` | Restart from `00:00` |
| `H` | Hide / Show bottom control dock (clean view) |

---

## 🛠️ Built With

- **HTML5 Canvas 2D API** — Custom syntax tokenizer, glow shaders, CRT reflections, and camera matrix transforms.
- **Web Audio API** — Real-time FFT frequency analysis, audio routing, and procedural synth/SFX generation.
- **MediaRecorder API** — In-browser canvas + audio stream video export.
- **Tailwind CSS** — Responsive dark-mode studio UI controls.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE). Feel free to fork, customize, and share your edits!
