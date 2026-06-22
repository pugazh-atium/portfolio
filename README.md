# Pugazhenthi Manikandan — Developer Portfolio

> Flutter Developer · Chennai, India — building cross-platform mobile apps end to end.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-r128-000000?logo=three.js&logoColor=white)
![No build step](https://img.shields.io/badge/build-none-2DD4BF)

An interactive, single-page portfolio with a 3D animated hero, a page-wide particle depth field, and project showcases. No framework build step — it's one self-contained HTML file plus assets.

**🔗 Live site:** https://pugazhenthi-manikandan.github.io

---

## ✨ Features

- **3D hero centerpiece** — a glowing, breathing icosahedron of particles with a wireframe and halo, rendered in [Three.js](https://threejs.org/)
- **Page-wide particle depth field** that drifts and parallaxes as you scroll
- **3D tilt** on skill and project cards that follows the cursor
- **Animated counters**, scroll-reveal sections, and an active-section nav
- **Project showcases** with phone-frame screenshots and a click-to-enlarge lightbox
- **WhatsApp contact form** — composes a pre-filled message straight to chat
- Fully **responsive** and respects `prefers-reduced-motion`

## 🛠 Built with

- HTML5, CSS3 (custom properties, grid, flexbox)
- Vanilla JavaScript
- Three.js (r128) for the WebGL scenes
- Google Fonts: Sora + JetBrains Mono

## 📂 Structure

```
.
├── index.html                  # the entire site (markup, styles, scripts)
├── weather-app-screenshot.jpg  # Weather & News preview
├── atium-app-screenshot.jpg    # ATIUM Sports preview
├── weather-demo.mp4            # demo video (large — consider a Release)
└── weather-news.apk           # app build (large — consider a Release)
```

> **Note:** `weather-news.apk` (~80MB) and `weather-demo.mp4` (~19MB) exceed GitHub's 25MB web-upload limit. Host them as **GitHub Release** assets (up to 2GB each) and point the buttons in `index.html` at the release URLs, e.g.
> `https://github.com/pugazh-atium/portfolio/releases/download/v1.0/weather-news.apk`

## 🚀 Run locally

No tooling needed — just open `index.html` in a browser. For the project screenshots and downloads to resolve, keep all files in the same folder. To run on a local server:

```bash
# Python
python3 -m http.server 8000
# then visit http://localhost:8000
```

## 🌐 Deploy (GitHub Pages)

1. Push these files to a repository.
2. **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, Folder = `/ (root)`.
3. Your site goes live at `https://pugazhenthi-manikandan.github.io`.

Or drag the folder onto [Netlify](https://app.netlify.com/) / [Vercel](https://vercel.com/) for instant hosting with no file-size friction.

## 📱 Featured projects

- **Weather & News** — location-aware Flutter app pairing real-time weather with mood-matched news. → [Repo](https://github.com/pugazh-atium/WeatherApp)
- **ATIUM Sports** — performance-intelligence platform for athletes and coaches (professional work at Scermlind Healthcare Innovations; source is private).

## 📬 Contact

- WhatsApp / Phone: +91 87781 62141
- Email: paripugal2001@gmail.com
- Location: Chennai, India

---

© Pugazhenthi Manikandan
