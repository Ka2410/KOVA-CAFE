# KOVA CAFÉ — Digital Café Experience

A bilingual, media-rich front-end website concept for KOVA CAFÉ. The experience is built around a cinematic hero, café storytelling, menu browsing, a photo gallery, and a reservation-oriented interface.

## Experience overview

- Cinematic hero video with a poster fallback.
- English and Arabic language interface.
- Café story and brand presentation.
- Menu categories and interactive content.
- Image gallery and lightbox interactions.
- Reservation form UI and visit details.
- Responsive navigation and motion effects.

## Technology

- HTML5 for semantic page structure.
- CSS3 for responsive layout, visual styling, and transitions.
- Vanilla JavaScript for navigation, translations, gallery, forms, and interface behavior.
- Local media assets for video, images, and ambience audio.
- Google Fonts for display and body typography.

## Project structure

```text
.
├── assets/
│   ├── audio/       # Café ambience audio
│   ├── images/      # Hero, gallery, and social imagery
│   └── video/       # Hero video
├── css/
│   └── style.css
├── js/
│   └── script.js
└── index.html
```

## Run locally

No package manager is required for a basic preview.

```bash
python -m http.server 8080
```

Open http://localhost:8080.

Use a local HTTP server rather than relying on `file://` so browser media, storage, and navigation behavior can be tested in a predictable origin.

## Important production-readiness notes

This repository is a front-end experience, not proof of a live café operation. Before presenting it as a live business website, verify the real business identity and obtain approved values for:

- Public domain and canonical URL.
- Business address, phone number, and opening hours.
- Menu, pricing, ratings, and review counts.
- Reservation handling and confirmation workflow.
- Newsletter collection and privacy notice.
- Rights to all photographs, video, audio, and brand assets.

The current structured business metadata contains placeholder contact information and should not be treated as verified business data. The current canonical/social URLs also need to be aligned with the confirmed deployment URL before search indexing is enabled.

## Deployment

Deploy the repository root to a static host. Preserve the relative `assets/`, `css/`, and `js/` paths. When a production domain is confirmed, update canonical, Open Graph, Twitter Card, and JSON-LD URLs as one coordinated change.

## Maintenance

- Test the reservation flow end-to-end before claiming bookings are received.
- Provide captions or a meaningful fallback for important video content.
- Respect reduced-motion preferences and avoid autoplay audio.
- Keep large media optimized for mobile networks.
- Do not commit credentials, private customer information, or unlicensed media.
