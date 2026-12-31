<p align="center">
  <img src="./assets/portfolio-preview.svg" alt="vigneesh-22.github.io Personal Portfolio" width="100%" />
</p>

<p align="center">
  <a href="https://vigneesh-22.github.io/"><img src="https://img.shields.io/badge/Live_Site-vigneesh--22.github.io-3b5bdb?style=for-the-badge&logo=githubpages&logoColor=white" alt="Live Site" /></a>
  <img src="https://img.shields.io/badge/Stack-HTML_%2B_CSS_%2B_JS_%2B_Three.js-c026d3?style=for-the-badge" alt="Web Stack" />
  <img src="https://img.shields.io/badge/Icons-Devicon_%2B_Inline_SVG-0ea5a4?style=for-the-badge" alt="Icons" />
</p>

Source repository for **[vigneesh-22.github.io](https://vigneesh-22.github.io/)** — a responsive, zero-build personal portfolio with a **featured PodGuard spotlight**, **interactive project filters**, **skill icons**, **animated typing hero**, **scroll progress & reveal animations**, **light/dark theme toggle**, and a **Three.js 3D background**.

---

## Site & Publishing Architecture

```mermaid
flowchart LR
    DEV["Single File<br/>index.html"] -->|"git push main"| GH["GitHub Repository<br/>vigneesh-22.github.io"]
    GH -->|"GitHub Pages CDN"| LIVE["https://vigneesh-22.github.io"]

    subgraph CLIENT["Browser Experience"]
        THEME["Light / Dark Toggle<br/>Saved in localStorage"]
        BG["Three.js WebGL Layer<br/>Wireframe + Particle Drift"]
        FILT["Interactive Filter Chips<br/>All · Systems · AI · IoT · Apps"]
        PG["Featured PodGuard Card<br/>Animated 4-Stage Pipeline"]
        SK["Skills Grid<br/>Devicon + Custom SVG Icons"]
    end

    LIVE --> THEME & BG & FILT & PG & SK
```

---

## Highlights

- **PodGuard Spotlight:** Dedicated featured card with an animated 4-stage pipeline (`firewalld :8080 → Nginx → Flask API → Postgres 16 LVM/XFS`).
- **Clear Project Filtering:** One-click chips for *All Projects*, *Linux & DevOps*, *AI & Vision*, *IoT & Robotics*, and *Mobile & Apps*.
- **Visual Skill Icons:** Every skill displays a recognizable **Devicon** or crisp inline SVG icon (Linux, RHEL 9, Ubuntu, Bash, SELinux/RHCSA, LVM/XFS, Podman, Quadlet, Docker, AWS, Nginx, Git, GitHub, Ollama, OpenCV, YOLO, Faster-Whisper, Raspberry Pi, ESP32, ROS 2, LoRa/GSM, Java, Python, C, C++, Dart, Flutter, FastAPI, Flask, PostgreSQL, SQLite).
- **Accessible Motion:** Smooth typing effect, scroll progress bar, gentle 3D card tilt, and full `prefers-reduced-motion` support.

---

## Local Preview

```bash
git clone https://github.com/vigneesh-22/vigneesh-22.github.io.git
cd vigneesh-22.github.io
python3 -m http.server 8080
```

Open `http://localhost:8080` in your browser.
