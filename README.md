# MedCare

> Expert medical care, redefined - a modern healthcare landing page

## Overview

MedCare is a responsive, single-page marketing website for a holistic medical care practice. It presents the clinic's approach, introduces specialists, highlights patient-focused services and guides visitors towards booking an appointment.

## Features

- Cinematic full-screen hero with background video
- Holistic care approach section with interactive hotspots
- Specialist profiles with portrait imagery
- Scroll-reveal animations for content sections
- Sticky navbar with scroll state and mobile menu
- Appointment call-to-action in the footer

## Tech Stack

- HTML5
- CSS3 (custom properties, grid, flexbox)
- Vanilla JavaScript (ES6)
- Google Fonts
- Pexels stock media

## Project Structure

```
index.html                  -> page markup and content sections
style.css                   -> layout, theme tokens and responsive rules
script.js                   -> navbar, mobile menu, scroll reveal and hotspots
hero_section_video/         -> background video used in the hero
people/ landscape/ etc.     -> image assets for sections and cards
CONTRIBUTORS.md             -> project contributors
```

## Getting Started

### Prerequisites

- Any modern browser
- Optional: a local static file server such as `npx serve` or `python -m http.server`

### Installation

```
git clone https://github.com/payalt2006/MedCare.git
cd MedCare
```

### Run

```
npx serve .
# or: python -m http.server 5500
```

## Usage

- Open `index.html` through a local server so the hero video and fonts load correctly.
- Use the top navigation to jump between Home, Approach, Specialists and Contact sections.
- Resize the browser to verify the mobile navigation and stacked layouts.

## Roadmap

- Working appointment booking form with validation
- Dedicated specialist detail modal or page
- Patient testimonials carousel
- Accessibility audit and focus-state improvements
- Optional CMS integration for non-technical editors

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Documentation Index

| Document | Description |
| --- | --- |
| [docs/SETUP.md](docs/SETUP.md) | Local setup and installation |
| [docs/USAGE.md](docs/USAGE.md) | Usage walkthrough and examples |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Architecture and data flow |
| [docs/CONFIGURATION.md](docs/CONFIGURATION.md) | Configuration reference |
| [docs/TESTING.md](docs/TESTING.md) | Testing guide |
| [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) | Deployment guide |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | Common issues and fixes |
| [docs/FAQ.md](docs/FAQ.md) | Frequently asked questions |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Project roadmap |
| [CHANGELOG.md](CHANGELOG.md) | Changelog |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Contributing guidelines |
