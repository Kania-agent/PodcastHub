# 🎧 PodcastHub

> Podcast Manager — AI-generated full-stack web application

Podcast discovery and playlist manager with episode queue, listening stats, and subscription feed aggregator.

**Built by [MiMo](https://100t.xiaomimimo.com/)** 🤖

---

## 📸 Screenshots

### Dashboard View
![PodcastHub Dashboard](screenshots/project_PodcastHub_dashboard.png)

### Full Page
![PodcastHub Full Page](screenshots/project_PodcastHub_full.png)

---

## ✨ Features

- Episode queue
- Listening time stats
- Subscription feed
- Playlist builder
- Category discovery
- Playback speed control

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────┐
│                  PodcastHub Frontend                  │
├─────────────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │
│  │ index.html│  │ style.css │  │  script.js   │  │
│  │  (Layout) │  │ (Styling) │  │ (Logic+Data) │  │
│  └──────────┘  └──────────┘  └──────────────┘  │
│        │              │              │           │
│        └──────────────┼──────────────┘           │
│                       │                          │
│              ┌────────▼────────┐                 │
│              │   DOM Rendering  │                 │
│              │   Event Handlers │                 │
│              │   Chart Canvas   │                 │
│              └─────────────────┘                 │
└─────────────────────────────────────────────────┘
```

---

## 🚀 Quick Start

```bash
# Clone
git clone https://github.com/Kania-agent/PodcastHub.git
cd PodcastHub

# Install & Run
npm install
npm start
```

---

## 🛠️ Tech Stack

- **HTML5** — Semantic markup
- **CSS3** — Flexbox + Grid layout, responsive design
- **JavaScript** (ES6+) — DOM manipulation, Canvas API
- **Canvas API** — Data visualization charts

---

## 📄 License

MIT © Kania-agent

---

*This project was built as part of the [MiMo](https://100t.xiaomimimo.com/) developer grant program.*
