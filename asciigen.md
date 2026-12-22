# 🎨 HD Colored ASCII Art & Video Generator

A zero-dependency, browser-based **HD Colored ASCII Art Generator** built with pure HTML5 Canvas and Vanilla JavaScript. Convert any photo into a high-resolution, vibrant colored ASCII art piece with a smooth 4.5-second randomized reveal animation—and export your creation directly as a **PNG image** or an **MP4 video**.

---

## ✨ Features

- **True RGB Color Preservation:** Samples exact pixel colors with subtle saturation and brightness boosting so details pop against the dark background.
- **Micro-Detail 70-Character Ramp:** Uses a dense 70-level ASCII character gradient for smooth tonal shading across skin tones, hair, and shadows.
- **Edge-Preserving Sharpening:** Built-in unsharp mask filter (`Edge Boost`) keeps facial contours, eyelashes, and fine textures crisp.
- **Adjustable Detail Resolution:** Slide dynamically between `140` and `360` columns (up to 60,000+ characters) in real time.
- **Animated Reveal Effect:** Randomized character fade-in animation with one-click or `Spacebar` replay.
- **Direct `.PNG` & `.MP4` Export:**
  - **Download PNG:** Exports the complete 100% revealed frame in crisp HD resolution.
  - **Download MP4:** Records a 6-second 12 Mbps H.264 `.mp4` animation directly in the browser using the MediaRecorder API.
- **100% Client-Side & Responsive:** Works offline with no backend or external libraries required, and adapts seamlessly to desktop and mobile screens.

---

## 🚀 Quick Start

1. **Clone or download** this repository:
   ```bash
   git clone https://github.com/your-username/colored-ascii-generator.git
   cd colored-ascii-generator
   ```
2. **Open `color-ascii.html`** directly in any modern browser (Chrome, Edge, Brave, or Safari).
3. Click **Select Photo**, adjust the **Detail** slider if desired, and export as **PNG** or **MP4**.

---

## 🛠️ Tech Stack

- **HTML5 Canvas API** (2D offscreen pixel sampling & high-DPI rendering)
- **Vanilla JavaScript (ES6+)** (Luminance convolution sharpening, percentile contrast stretching, `requestAnimationFrame`)
- **MediaRecorder API** (Native browser H.264 `.mp4` video encoding)
- **Responsive CSS3** (Flexbox, CSS Grid, `100dvh` mobile viewport support)

---

## 📸 Tips for Best Results

- **Portraits & Close-ups:** Tightly cropped portraits with good lighting produce the sharpest facial details.
- **High Detail Mode:** Slide **Detail** up to `300–360` for near-photorealistic clarity when viewed on larger screens.
- **MP4 Support:** Native `.mp4` recording works best on the latest versions of Google Chrome, Microsoft Edge, Brave, or Safari.

---

## 📄 License

Copyright © 2026 — Created by [@electrifyingcodes](https://www.instagram.com/electrifyingcodes/)

Feel free to fork, customize, and credit `@electrifyingcodes` if you share your creations!