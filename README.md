<div align="center">

<img src="assets/icon.svg" alt="WanderPath Logo" width="128" height="128">

# WanderPath Travel Booking

### A portfolio-grade travel booking website built with **pure HTML5** — no CSS, no JavaScript, no frameworks.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222?style=for-the-badge&logo=github&logoColor=white)](https://pages.github.com/)
[![Version](https://img.shields.io/badge/version-1.0.0-green?style=for-the-badge)](https://github.com/MuhammadShahsawar/HTML-Travel-Booking/releases)
[![Accessibility](https://img.shields.io/badge/WCAG-Semantic%20HTML-purple?style=for-the-badge)](https://www.w3.org/WAI/standards-guidelines/wcag/)

[Live Demo](https://html-travel-booking.roboticela.com) · [Report Bug](https://github.com/MuhammadShahsawar/HTML-Travel-Booking/issues) · [Request Feature](https://github.com/MuhammadShahsawar/HTML-Travel-Booking/issues)

</div>

---

## Description

**WanderPath** is a fully functional, multi-page travel booking website that demonstrates modern **semantic HTML5** markup in a real-world context. Search flights, browse hotels, rent cars, explore destinations, complete bookings, and contact support — all using nothing but plain HTML files.

This project is designed as a **portfolio-worthy open-source repository**, showcasing web standards, accessibility best practices, and professional repository organization without relying on CSS, JavaScript, or any external libraries.

---

## Features

- **7 complete pages** — Home, Flights, Hotels, Cars, Destinations, Booking, and Contact
- **100% HTML5** — Zero CSS, JavaScript, frameworks, or build tools
- **Semantic structure** — `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`
- **Rich forms** — Search, booking, and contact forms with validation attributes
- **Data presentation** — Tables with `caption`, `thead`, `tbody`, `tfoot`, and scoped headers
- **Interactive elements** — `<details>`/`<summary>` FAQ sections (no JS required)
- **Media support** — `<audio>`, `<video>`, `<picture>`, and `<figure>` elements
- **Accessibility** — Skip links, ARIA labels, semantic landmarks, and keyboard-friendly forms
- **SEO ready** — `sitemap.xml`, `robots.txt`, canonical URLs, and meta descriptions
- **GitHub Pages** — Automatic deployment via GitHub Actions on push to `main`
- **Custom branding** — Original SVG logo, favicon, and social preview graphic

---

## Screenshots

<div align="center">

### Home Page
<img src="assets/preview.svg" alt="WanderPath Travel Booking — Home page preview" width="800">

### Project Icon
<img src="assets/icon.svg" alt="WanderPath icon" width="96">

*The site uses browser-default styling to prove that semantic HTML alone can deliver a complete, navigable web experience.*

</div>

---

## Live Demo

| Resource | URL |
|----------|-----|
| **Production** | [https://html-travel-booking.roboticela.com](https://html-travel-booking.roboticela.com) |
| **GitHub Pages** | [https://muhammadshahsawar.github.io/HTML-Travel-Booking/](https://muhammadshahsawar.github.io/HTML-Travel-Booking/) |
| **Repository** | [https://github.com/MuhammadShahsawar/HTML-Travel-Booking](https://github.com/MuhammadShahsawar/HTML-Travel-Booking) |

---

## Installation

No dependencies. No package manager. No build step.

### Option 1 — Clone the repository

```bash
git clone https://github.com/MuhammadShahsawar/HTML-Travel-Booking.git
cd HTML-Travel-Booking
```

### Option 2 — Download ZIP

Download the latest release from [GitHub Releases](https://github.com/MuhammadShahsawar/HTML-Travel-Booking/releases) and extract the archive.

---

## Usage

### Local development

Open `index.html` in any modern web browser:

```bash
# Windows
start index.html

# macOS
open index.html

# Linux
xdg-open index.html
```

Or serve locally with Python (optional):

```bash
python -m http.server 8080
# Visit http://localhost:8080
```

### Navigation

| Page | Path |
|------|------|
| Home | `/index.html` |
| Flights | `/pages/flights.html` |
| Hotels | `/pages/hotels.html` |
| Cars | `/pages/cars.html` |
| Destinations | `/pages/destinations.html` |
| Booking | `/pages/booking.html` |
| Contact | `/pages/contact.html` |

### GitHub Pages deployment

1. Push this repository to GitHub
2. Go to **Settings → Pages → Build and deployment**
3. Set source to **GitHub Actions**
4. Push to the `main` branch — the workflow in `.github/workflows/deploy.yml` handles the rest

---

## Project Structure

```
HTML-Travel-Booking/
├── .github/
│   └── workflows/
│       └── deploy.yml          # GitHub Pages CI/CD pipeline
├── assets/
│   ├── icon.svg                # Project logo (128×128)
│   ├── favicon.svg             # Browser favicon (32×32)
│   └── preview.svg             # Social / README preview (1200×630)
├── pages/
│   ├── flights.html            # Flight search and results
│   ├── hotels.html             # Hotel search and listings
│   ├── cars.html               # Car rental search and fleet
│   ├── destinations.html       # Destination guides
│   ├── booking.html            # Full booking form
│   └── contact.html            # Contact and support
├── index.html                  # Home page
├── sitemap.xml                 # XML sitemap for search engines
├── robots.txt                  # Crawler directives
├── README.md                   # This file
├── LICENSE                     # MIT License
└── .gitignore                  # Git ignore rules
```

---

## HTML Features Demonstrated

This project intentionally uses a wide range of HTML5 elements across its pages:

| Category | Elements |
|----------|----------|
| **Structure** | `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, `hr` |
| **Text** | `h1`–`h6`, `p`, `strong`, `em`, `mark`, `small`, `sub`, `sup`, `q`, `blockquote`, `cite` |
| **Lists** | `ul`, `ol`, `li`, `dl`, `dt`, `dd`, `dfn` |
| **Links & Media** | `a`, `img`, `picture`, `source`, `figure`, `figcaption`, `audio`, `video` |
| **Tables** | `table`, `caption`, `thead`, `tbody`, `tfoot`, `tr`, `th`, `td` |
| **Forms** | `form`, `fieldset`, `legend`, `label`, `input`, `select`, `option`, `textarea`, `button`, `datalist`, `output` |
| **Interactive** | `details`, `summary` |
| **Metadata** | `meta`, `link`, `title`, `time`, `data`, `abbr`, `address`, `code`, `pre`, `samp`, `kbd`, `var` |
| **Progress** | `meter`, `progress` |
| **Internationalization** | `ruby`, `rt`, `bdi`, `wbr` |
| **Edits** | `ins`, `del` |

---

## Accessibility Features

- **Skip navigation link** on every page (`Skip to main content`)
- **Semantic landmarks** — screen readers can jump between regions
- **ARIA labels** on navigation (`aria-label`, `aria-current`, `aria-labelledby`)
- **Form labels** — every input is associated with a `<label>`
- **Table headers** — `scope="col"` and `scope="row"` for proper associations
- **Abbreviations** — `<abbr title="...">` for expanded meanings
- **Alternative text** — descriptive `alt` attributes on all images
- **Keyboard accessible** — all interactive elements are native HTML controls
- **No JavaScript dependency** — content is available without script execution

---

## Browser Support

| Browser | Minimum Version |
|---------|----------------|
| Chrome | 90+ |
| Firefox | 88+ |
| Safari | 14+ |
| Edge | 90+ |
| Opera | 76+ |

All modern browsers fully support the HTML5 elements used in this project. The site degrades gracefully in older browsers — content remains accessible even without advanced form input types.

---

## Contributing

Contributions are welcome! Please follow these steps:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

### Contribution guidelines

- Maintain **HTML5-only** constraint — no CSS, JS, or external libraries in page files
- Use **semantic HTML** — prefer `<article>` over `<div>`, `<button>` over styled links for actions
- Ensure **accessibility** — labels, alt text, and ARIA where appropriate
- Keep pages **consistent** — match existing navigation and footer patterns
- Update `sitemap.xml` if adding new pages

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## Author

**Muhammad Shahsawar**

- GitHub: [@MuhammadShahsawar](https://github.com/MuhammadShahsawar)
- Email: [muhammad@roboticela.com](mailto:muhammad@roboticela.com)
- Website: [html-travel-booking.roboticela.com](https://html-travel-booking.roboticela.com)

---

## Acknowledgements

- [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTML) — HTML5 reference and best practices
- [W3C](https://www.w3.org/) — Web standards and accessibility guidelines
- [GitHub Pages](https://pages.github.com/) — Free static site hosting
- [GitHub Actions](https://github.com/features/actions) — Continuous deployment pipeline
- The open-source community for inspiration and collaboration

---

<div align="center">

**Repository Metadata**

| Field | Value |
|-------|-------|
| **Repository Name** | `` |
| **Description** |  |
| **Version** | `1.0.0` |
| **License** | MIT |
| **Domain** | [html-travel-booking.roboticela.com](https://html-travel-booking.roboticela.com) |

**Topics:** `html5`, `travel-booking`, `semantic-html`, `accessibility`, `github-pages`, `static-website`, `portfolio-project`, `no-javascript`, `no-css`, `web-standards`

**Keywords:** travel, booking, flights, hotels, car rental, destinations, HTML5, semantic markup, accessible web, static site, open source, portfolio

<br>

Made with ❤️ using only HTML5

</div>
