<p align="center">
  <img src="docs/readme-banner.svg" width="100%" alt="KOVA Cafe project banner" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Cormorant+Garamond&weight=600&size=20&duration=2700&pause=900&color=F4C56A&center=true&vCenter=true&width=760&lines=Good+coffee.+Better+days.;A+cinematic+cafe+web+experience.;Menu%2C+gallery%2C+and+reservation+interface." alt="Animated KOVA tagline" />
</p>

<p align="center">
  <a href="https://ka2410.github.io/KOVA-CAFE/"><img src="https://img.shields.io/badge/Live%20Preview-KOVA%20CAFÉ-F4C56A?style=for-the-badge&logo=googlechrome&logoColor=241015" alt="KOVA live preview" /></a>
  <a href="https://github.com/Ka2410/KOVA-CAFE/actions"><img src="https://img.shields.io/badge/Quality-GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="Quality checks" /></a>
</p>

<p align="center">
  <img src="assets/images/hero-poster.jpg" width="100%" alt="KOVA Cafe cinematic hero poster" />
</p>

## ☕ Project Story

KOVA CAFÉ is a bilingual, media-rich front-end concept built around a cinematic first impression and a clear path through the café story, menu, gallery, and reservation interface.

The visual direction uses a deep burgundy palette with warm gold accents, display typography, local photography, and motion details.

## ✨ Inside the Experience

| Experience | Details |
|---|---|
| Cinematic hero | Background video with poster fallback |
| Brand story | Café positioning and visual storytelling |
| Menu | Category-based menu content |
| Gallery | Filterable imagery and lightbox interactions |
| Reservation | Date, time, guest, and contact input interface |
| Language | English and Arabic controls |
| Responsive UI | Navigation and layout tuned for smaller screens |

<details>
  <summary><strong>Gallery preview</strong></summary>
  <p align="center">
    <img src="assets/images/gallery/gallery-1.jpg" width="31%" alt="KOVA gallery image one" />
    <img src="assets/images/gallery/gallery-2.jpg" width="31%" alt="KOVA gallery image two" />
    <img src="assets/images/gallery/gallery-3.jpg" width="31%" alt="KOVA gallery image three" />
  </p>
</details>

## 🧱 Technology

<p align="center">
  <img src="https://skillicons.dev/icons?i=html,css,js&perline=8" alt="HTML, CSS, JavaScript" />
</p>

- HTML5 and CSS3.
- Vanilla JavaScript for navigation, translations, gallery, and form interactions.
- Local video, image, and audio assets.
- Google Fonts for display and body typography.

## 🧭 Visitor Journey

```mermaid
flowchart LR
    A[Home / Hero] --> B[About the Cafe]
    B --> C[Menu]
    C --> D[Gallery]
    D --> E[Reservation Interface]
```

## ▶️ Run Locally

No package manager is required for a basic preview.

```bash
python -m http.server 8080
```

Open http://localhost:8080. Use an HTTP server so media, browser storage, and navigation can be tested on a predictable origin.

## ⚠️ Prototype Boundary

This repository describes the front-end experience. It does not prove that a real café is receiving reservations or newsletter subscriptions.

Before using the website for a real business, verify and configure the approved domain, phone, address, opening hours, menu and pricing, reservation handling, privacy notice, reviews, and media rights. The structured data must only contain real, approved business details.

## 🛠️ Quality Notes

- Keep a poster fallback for the hero video.
- Respect reduced-motion settings and avoid autoplay audio.
- Optimize video and image assets for mobile networks.
- Test the reservation journey end-to-end before describing it as a live booking system.

<p align="center"><sub>More than a page. A place to set the mood.</sub></p>
