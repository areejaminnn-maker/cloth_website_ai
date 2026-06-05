# Shopamp! — Clothing Store Website Template

A clean, fully responsive clothing store landing page built with pure **HTML5** and **CSS3** — no frameworks, no build tools, just open the file and go.

---

## Live Preview

> Open `ai_web.html` directly in any modern browser to see the full page.

---

## Features

- **Fixed Navigation Bar** with logo, dropdown menus, and a CTA button
- **Hamburger Menu** for mobile — slides in from the right with animated open/close
- **Hero Section** — full-viewport background image with a fade-up text animation
- **About Section** — 3-column card grid with image zoom-on-hover and badge labels
- **Sale Banner** — parallax-style full-width promotional section
- **Features Grid** — icon-based 2×2 grid highlighting store advantages (Sales, Delivery, Clients, Warranty)
- **Products Section** — 2×2 product card grid with hover overlay and price display
- **Newsletter Section** — email subscription bar
- **Photo Gallery** — CSS Grid masonry-style collection layout with social overlay on hover
- **Testimonials Slider** — manual prev/next JavaScript slider with 3 customer reviews
- **Location Section** — contact info, store photo, and embedded Google Map side by side
- **Footer** — brand description, social icons, and quick-link columns
- **Copyright Bar**

---

## File Structure

```
├── ai_web.html      # All page sections and inline JavaScript
└── ai_web.css       # All styles including responsive breakpoints
```

No dependencies to install. All external resources are loaded via CDN links already in the HTML.

---

## External Resources Used

| Resource | Purpose |
|---|---|
| [Google Fonts — Poppins](https://fonts.google.com/specimen/Poppins) | Typography |
| [Font Awesome 6.5.1](https://fontawesome.com/) | Icons (tags, truck, heart, chevrons, social icons) |
| [Unsplash](https://unsplash.com/) | Placeholder product & background images |
| [Random User API](https://randomuser.me/) | Testimonial avatar images |
| Google Maps Embed | Location iframe |

All CDN links are already included in the `<head>` of `ai_web.html` — no manual setup needed.

---

## Responsive Breakpoints

The layout adapts across three breakpoints defined in `ai_web.css`:

| Breakpoint | Behaviour |
|---|---|
| `> 992px` | Full desktop layout — multi-column grids |
| `≤ 992px` | Tablet — reduced columns, stacked features |
| `≤ 768px` | Mobile — single column, hamburger menu enabled |
| `≤ 500px` | Small mobile — scaled-down typography and gallery |

---

## JavaScript Functionality

All JavaScript is written inline at the bottom of `ai_web.html` (no external JS files required):

- **Testimonial Slider** — cycles through 3 review cards using previous/next buttons
- **Hamburger Menu Toggle** — adds/removes the `.open` class to show/hide the mobile nav
- **Mobile Dropdown Toggles** — tapping a nav item with a submenu expands it on screens ≤ 768px
- **Outside-click Close** — clicking anywhere outside the header automatically closes the mobile menu

---

## How to Use

1. Clone or download this repository
2. Open `ai_web.html` in your browser — that's it

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
# Open ai_web.html in your browser
```

To customise:
- Replace Unsplash image URLs with your own product photos
- Update brand name, prices, contact details, and copy directly in `ai_web.html`
- Adjust colours (primary blue `#1a56db`, accent green `#10b981`) in `ai_web.css`
- Swap the Google Maps embed `src` URL with your own store location

---

## Color Palette

| Role | Hex |
|---|---|
| Primary Blue | `#1a56db` |
| Accent Blue | `#3f8cff` |
| Brand Green | `#10b981` |
| Background Light | `#f5f5f9` |
| Text Dark | `#222222` |
| Text Muted | `#999999` |

---

## Browser Support

Works in all modern browsers: Chrome, Firefox, Safari, Edge. No polyfills required.

---

## link  for video 
https://youtu.be/oQUhQPyihdE?si=4FJIEDU5sMGJAYyD
