# Jatra Asian しょくどう — Restaurant Website

> Official website for **Jatra Asian Shokudo**, an authentic Asian restaurant located at イオンタウン松原 フードコート, Matsubara, Osaka, Japan.

---

## 📋 Overview

A fully responsive, single-page restaurant website built with vanilla HTML, CSS, and JavaScript. Designed in a warm editorial style inspired by the Loro restaurant website layout — featuring a dark red warm tone, serif typography, and a Netflix-style scrollable menu carousel.

---

## 🗂 Project Structure

```
project/
│
├── index.html               # Main HTML file
├── css/
│   └── style.css            # All styles
│
├── images/
│   ├── logo.png             # Restaurant logo / favicon
│   ├── boudhanath.jpg       # Background image (Boudhanath Stupa)
│   ├── flag-nepal.png       # Nepali flag
│   ├── flag-india.png       # Indian flag
│   ├── flag-thai.png        # Thai flag
│   ├── flag-japan.png       # Japanese flag
│   ├── crapes/              # Crape dish photos (1.png, 2.png, 3.png)
│   ├── nepali soup curry/   # Soup curry photos (1.png, 2.png, 3.png)
│   ├── curryrice/           # Rice curry photos (1.png–4.png)
│   ├── nancurry/            # Nan curry photos (1.png–4.png)
│   ├── thai/                # Thai cuisine photos (1.png–6.png)
│   ├── nepali/              # Nepali cuisine photos (1.png–7.png)
│   └── indian/              # Indian cuisine photos (1.jpg, 2.jpg)
│
└── miravisitingcard.png     # Owner visiting card (opens on Owner nav click)
```

---

## ✨ Features

### Navigation
- Fixed top bar with **Owner**, **Location**, and **Menu** links
- Owner link opens the visiting card in a new tab
- Location link smooth-scrolls to the Google Maps section
- Menu link smooth-scrolls to the menu section

### Hero Section
- Boudhanath Stupa background image blended with warm red gradient
- Topbar and hero share one continuous background as a single visual unit
- Restaurant name, Japanese script, ornament dividers, and motto
- Country flags (Nepal, India, Thailand, Japan) representing cuisines

### How To Order
- Three-step ordering guide in the Loro style with large faded step numbers

### Menu Section
- **Food / Drink / Happy Hour** rectangular tab buttons — scroll to each section
- **Food sub-categories**: Featured, Soup Curry, Rice Curry, Nan Curry, Thai Cuisine, Nepali Cuisine, Indian Cuisine, Crapes
- Each category shows only when its chip is clicked
- **Netflix-style carousel** — exactly 5 cards visible, left/right arrows appear automatically when more items exist, smooth JS-animated scrolling
- Hover underline animation on chips — expands from centre outward

### Location Section
- Embedded Google Maps iframe showing the exact JATRA restaurant pin
- Get Directions button (top-right of map) links to Google Maps navigation

### Contact Section
- Boudhanath background image blended with warm red gradient (matching hero)
- Restaurant logo, name in English and Japanese
- Landline: 072-248-7085
- Mobile: 090-9251-1379
- Email: km915972@gmail.com (clickable mailto)
- Address: 大阪府松原市新堂4丁目1154 / イオンタウン松原 フードコート

### Footer
- Copyright notice left, developer credit right
- Warm red-brown gradient background

---

## 🛠 Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Structure and content |
| CSS3 | Styling, animations, responsive layout |
| Vanilla JavaScript | Carousel, tab switching, smooth scroll |
| Google Maps Embed | Location display (no API key required) |
| Google Fonts | Playfair Display, Cormorant Garamond, Noto Serif JP |

---

## 🎨 Design System

### Colour Palette

| Variable | Hex | Usage |
|---|---|---|
| `--red-deep` | `#7a2020` | Primary red, arrows, borders |
| `--red-warm` | `#8b2e2e` | Active tabs, chip underlines |
| `--red-muted` | `#c0524a` | Section labels |
| `--cream` | `#f5ede3` | Text on dark backgrounds |
| `--parchment` | `#faf6f0` | Page background |
| `--gold` | `#c9a96e` | Ornaments, icons |
| `--gold-light` | `#e8c98a` | Highlighted text accents |
| `--ink` | `#1a0f0a` | Body text |

### Typography
- **Playfair Display** — headings, restaurant name, section titles
- **Cormorant Garamond** — body text, navigation, chips, contact details
- **Noto Serif JP** — Japanese script text

---

## 📱 Responsive Breakpoints

| Breakpoint | Behaviour |
|---|---|
| `> 900px` | Full desktop layout, 3-column hero, 5-card carousel |
| `≤ 900px` | Stacked single-column layout, 2-card carousel |
| `≤ 500px` | Reduced font sizes for small screens |

---

## 🗺 Google Maps

The map embed uses the verified **JATRA asian しょくどう** Google Maps listing. To update the embed:

1. Go to [maps.google.com](https://maps.google.com)
2. Search for **JATRA** in Matsubara, Osaka
3. Click **Share → Embed a map → Copy HTML**
4. Replace the `src` attribute in the `<iframe>` inside `index.html`

---

## 📸 Adding Menu Photos

Place photos in the correct subfolder inside `images/`. Naming must match exactly:

```
images/crapes/1.png, 2.png, 3.png
images/nepali soup curry/1.png, 2.png, 3.png
images/curryrice/1.png, 2.png, 3.png, 4.png
images/nancurry/1.png, 2.png, 3.png, 4.png
images/thai/1.png–6.png
images/nepali/1.png–7.png
images/indian/1.jpg, 2.jpg
```

Portrait orientation (1080×1600) recommended for best display in the carousel cards.

---

## 📞 Restaurant Information

| | |
|---|---|
| **Restaurant** | Jatra Asian しょくどう |
| **Owner** | Khadka Mira (カドカ ミラ) |
| **Company** | Maa Durga Company |
| **Address** | 大阪府松原市新堂4丁目1154, イオンタウン松原 フードコート |
| **Postal Code** | 〒580-0015 |
| **Landline** | 072-248-7085 |
| **Mobile** | 090-9251-1379 |
| **Email** | km915972@gmail.com |
| **Coordinates** | 34.566025, 135.552132 |

---

## 👨‍💻 Developer

**Rupak Khadka**

---

*© 2026 Jatra Asian Shokudo · Osaka, Japan · All rights reserved*
