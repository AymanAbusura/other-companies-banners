# 🏢 HTML5 Banners Showcase — Multi-Brand

A multi-brand HTML5 banner showcase featuring animated ad creatives for **5 major Russian companies**, with a built-in real-time analytics tracker. Each brand has its own distinct visual identity and design system.

---

## 📸 Preview

<img width="1679" height="538" alt="Снимок экрана 2026-02-19 в 3 23 16 PM" src="https://github.com/user-attachments/assets/d1918e7d-9fa7-4636-8e2b-1669b7af15c3" />
<img width="1664" height="771" alt="Снимок экрана 2026-02-19 в 3 23 31 PM" src="https://github.com/user-attachments/assets/3814e4f5-a10c-40b7-b187-10901c35c654" />
<img width="1668" height="773" alt="Снимок экрана 2026-02-19 в 3 23 47 PM" src="https://github.com/user-attachments/assets/d22e7b30-deda-4cb9-8446-ecda9e62f06e" />
<img width="1673" height="716" alt="Снимок экрана 2026-02-19 в 3 23 58 PM" src="https://github.com/user-attachments/assets/891de7b7-a916-49aa-bec9-3587a31b31b2" />

---

## 🏷 Brands Included

| Brand | Style | Formats |
|-------|-------|---------|
| **Яндекс** | Editorial Warm | 300×250, 728×90 |
| **Сбер** | Brutalist Green | 300×250, 160×600 |
| **Ozon** | Neon Futuristic | 300×250, 728×90 |
| **Т-Банк** | Luxury Gold Editorial | 300×250, 728×90 |
| **Авито** | Fresh Mint Human | 300×250, 320×50 |

---

## ✨ Features

### 🎨 Design
- **5 unique visual identities** — each brand has its own typography, color palette, and layout language
- **10 banner formats** across display, leaderboard, skyscraper, and mobile sizes
- **GSAP entrance animations** — staggered reveals, scale-ins, slide transitions
- **CSS3 micro-interactions** — hover effects, shimmer sweeps, scan line loops (Ozon)

### 📊 Analytics Engine (built-in)
- **Real-time event tracker panel** — fixed overlay with live event log
- **IntersectionObserver** — automatic impression tracking at 50% visibility
- **Viewable impressions** — fires after 1 second in-view (IAB standard)
- **Click & CTA tracking** — separate events for banner click vs. CTA button
- **Hover tracking** — debounced, fires after 300ms
- **CTR calculation** — live clicks / impressions ratio
- **Simulated GTM dataLayer** — `window.dataLayer.push(...)` on every event
- **Simulated Yandex.Metrika** — `ym()` goal calls
- **Pixel beacon stub** — `1×1 gif` beacon on click events

---

## 🛠 Tech Stack

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=flat&logo=greensock&logoColor=black)

- **HTML5 / CSS3** — layout, animations, custom properties
- **Vanilla JavaScript** — IntersectionObserver, event delegation, tracker logic
- **GSAP 3.12.5** — all entrance and looping animations
- **Google Fonts** — Unbounded, Syne, DM Mono, Playfair Display, Barlow Condensed

---

## 🚀 Getting Started

No build tools required:

```bash
git clone https://github.com/AymanAbusura/other-companies-banners.git
cd other-companies-banners
open index.html
```

Open in any modern browser. The analytics tracker panel appears in the top-right corner automatically.

---

## 📁 Project Structure

```
other-companies-banners/
├── index.html       # All brands, styles, scripts, and tracker in one file
└── README.md
```

---

## 🎨 Design System Per Brand

| Brand | Primary Color | Typography | Design Language |
|-------|--------------|------------|-----------------|
| Яндекс | `#fc3f1d` | Playfair Display | Warm editorial, serif |
| Сбер | `#21A038` | Barlow Condensed | Brutalist, bold geometric |
| Ozon | `#0062ff` | Barlow Condensed | Dark neon, grid + glow |
| Т-Банк | `#f5c842` | Playfair Display | Luxury dark, gold accents |
| Авито | `#00AAFF` | Syne | Clean, friendly, mint gradient |

---

## 📊 Tracker Events

| Event | Trigger |
|-------|---------|
| `impression` | Banner enters 50% of viewport |
| `viewable` | 1 second after impression |
| `hover` | Mouse over banner for 300ms+ |
| `click` | Click anywhere on banner |
| `cta_click` | Click specifically on CTA button |

All events are logged to `console`, pushed to `window.dataLayer`, and displayed in the live panel.

---

## 📄 License

For portfolio and demonstration purposes only. All brand assets and trademarks belong to their respective owners.
