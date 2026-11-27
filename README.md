# Nikah Invitation Website Template

A complete, self-contained wedding / Nikah digital invitation template scraped and preserved from [aiza-hamza-nikah.vercel.app](https://aiza-hamza-nikah.vercel.app/).

## Features

- **Interactive Opening Screen**: Click / tap / press space to unfold the invitation with opening animations.
- **Background Music**: Autoplay with interactive audio controls (play/pause toggle).
- **Hero Video & Poster**: Looping high-quality background video banner.
- **Scratch-to-Reveal Date Card**: Interactive canvas where guests scratch to reveal the wedding date, triggering celebratory petal showers.
- **Interactive Story Gallery**: Smooth carousel with touch swipe support and dot navigation.
- **Live Countdown Timer**: Counts days, hours, minutes, and seconds until the Nikah ceremony.
- **Event Program Timeline**: Schedule of ceremony and dinner events.
- **Venue & Google Maps Integration**: Direct links to ceremony and venue locations.
- **Dress Code & Color Swatches**: Interactive festive dress palette preview.
- **Pre-Wedding Festivities**: Detailed cards for Mehendi, Qawwali, Walima, etc.
- **Fully Local & Offline Ready**: All media, music, videos, graphics, and web fonts (`assets/fonts/`) are bundled locally.

---

## File Structure

```text
.
├── index.html                  # Main invitation webpage
├── favicon.svg                 # Site icon
├── og-image.jpg                # Social sharing Open Graph image
├── assets/
│   ├── css/
│   │   ├── styles.css          # Main stylesheet & animations
│   │   └── fonts.css           # Local Google Fonts definitions
│   ├── fonts/                  # Self-hosted WOFF2 font files
│   ├── images/
│   │   ├── floral-divider.webp # Floral section divider graphics
│   │   └── scratch-frame.webp  # Scratch card decorative frame
│   └── js/
│       ├── config.js           # Client content configuration (names, dates, colors)
│       └── app.js              # Interactive features, audio, canvas scratch, gallery
└── media/
    ├── intro-placeholder.mp4   # Hero background video
    ├── intro-placeholder.webp  # Hero poster placeholder
    ├── music-placeholder.mp3   # Background audio track
    └── gallery/
        ├── 01.webp             # Gallery image 1
        ├── 02.webp             # Gallery image 2
        └── 03.webp             # Gallery image 3
```

---

## How to Customize

All client-specific texts, dates, images, and colors can be modified directly in **`assets/js/config.js`**:

```javascript
window.INVITATION_CONFIG = {
  couple: {
    bride: { name: "Your Bride Name", parents: "..." },
    groom: { name: "Your Groom Name", parents: "..." }
  },
  wedding: {
    isoDate: "2026-10-18T19:00:00+05:30",
    date: "October 18, 2026",
    day: "Sunday",
    time: "07:00 PM"
  },
  theme: {
    ivory: "#F1E3CE",
    plum: "#3A070C",
    lavender: "#6F0B17",
    mauve: "#A51520",
    champagne: "#C9A35F"
  }
  // ... more settings in config.js
};
```

---

## How to Run Locally

You can run this project locally using any local web server:

### Option 1: Python
```bash
python -m http.server 8000
```
Then open [http://localhost:8000](http://localhost:8000) in your browser.

### Option 2: Node.js (npx serve)
```bash
npx serve .
```

### Option 3: Direct File
Double-click `index.html` to open it directly in modern browsers (Chrome, Edge, Firefox, Safari).
*(Note: Running via a local HTTP server is recommended for media audio/video autoplay).*
