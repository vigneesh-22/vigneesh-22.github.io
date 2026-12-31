<p align="center">
  <img src="./assets/portfolio-preview.svg" alt="vigneesh-22.github.io Personal Portfolio" width="100%" />
</p>

<p align="center">
  <a href="https://vigneesh-22.github.io/"><img src="https://img.shields.io/badge/Live_Site-vigneesh--22.github.io-3b5bdb?style=for-the-badge&logo=githubpages&logoColor=white" alt="Live Site" /></a>
  <img src="https://img.shields.io/badge/Stack-Pure_HTML_%2B_CSS_%2B_JS-c026d3?style=for-the-badge" alt="Pure Web" />
  <img src="https://img.shields.io/badge/Build_Step-None_(Single_File)-1f8a4c?style=for-the-badge" alt="Zero Build" />
</p>

Source repository for **[vigneesh-22.github.io](https://vigneesh-22.github.io/)** — a fast, zero-dependency personal portfolio built as a single self-contained `index.html` with 3D perspective tilt cards, an animated background canvas, collapsible floating navigation, and automatic dark/light theme support.

---

## Site & Publishing Architecture

```mermaid
flowchart LR
    DEV["Single File<br/>index.html"] -->|"git push main"| GH["GitHub Repository<br/>vigneesh-22.github.io"]
    GH -->|"GitHub Pages CDN"| LIVE["https://vigneesh-22.github.io"]

    subgraph CLIENT["Browser Rendering Pipeline"]
        THEME["CSS Custom Properties<br/>Auto Dark / Light Mode"]
        BG["HTML5 Canvas (#bg)<br/>Ambient Background Motion"]
        UI["Glassmorphic 3D Cards<br/>Hero · Projects · Skills · Contact"]
        NAV["Collapsible Side Nav<br/>Scroll-spy + Reduced Motion"]
    end

    LIVE --> THEME & BG & UI & NAV
```

---

## Design Features

- **Zero External Dependencies:** Pure HTML, CSS, and vanilla JavaScript — instant load time, no npm/bundler overhead.
- **3D Tilt & Scroll Reveal:** Subtle `perspective` / `rotateX` / `rotateY` card depth with `prefers-reduced-motion` accessibility fallback.
- **Status-Tagged Project Showcase:** Highlights builds with clear `BUILT`, `IN PROGRESS`, and `PLANNED` badges (Kernova, DrillPulse, SafeVel / Setix, Monify, and more).
- **Adaptive Theming:** Respects system `prefers-color-scheme` and supports explicit light/dark palette variables (`--accent`, `--accent2`).
- **Mobile-Ready:** Uses `env(safe-area-inset-*)` and responsive CSS grid layout.

---

## Local Preview

Since the site is a static single-page app with no build step:

```bash
git clone https://github.com/vigneesh-22/vigneesh-22.github.io.git
cd vigneesh-22.github.io
python3 -m http.server 8080
```

Then open `http://localhost:8080` in your browser.
