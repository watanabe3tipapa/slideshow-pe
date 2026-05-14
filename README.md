![Slideshow-PE](assets/ogp.svg)

[![License](https://img.shields.io/github/license/watanabe3tipapa/slideshow-pe.svg)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/watanabe3tipapa/slideshow-pe.svg)](https://github.com/watanabe3tipapa/slideshow-pe/commits/main)
[![Stars](https://img.shields.io/github/stars/watanabe3tipapa/slideshow-pe.svg)](https://github.com/watanabe3tipapa/slideshow-pe/stargazers)

[English](README.md) | [日本語](README_ja.md)

# Slideshow-PE

A landing page and reveal-md slide template for creating and publishing slideshows on GitHub Pages.

## Features

- **Landing page** — Tailwind CSS guide site with dark mode, ECharts comparison chart, mobile hamburger menu, and scroll spy navigation
- **reveal-md slides** — Convert Markdown to professional Reveal.js presentations
- **Dual deployment** — GitHub Actions workflow builds both the landing page and slides for GitHub Pages
- **Automatic deployment** — Push to main triggers CI/CD pipeline via GitHub Actions
- **Responsive** — Mobile-first design with collapsible navigation

## Screenshot

![Screenshot](assets/ogp.svg)

## Installation

```bash
git clone https://github.com/watanabe3tipapa/slideshow-pe.git
cd slideshow-pe
npm install
```

## Usage

```bash
# Preview the landing page
npm run dev

# Build reveal-md slides
npm run build

# Preview the built slides
npm run preview
```

## Project Structure

```
slideshow-pe/
├── index.html            # Landing page / guide site
├── package.json          # npm scripts (dev / build / preview)
├── .github/workflows/    # GitHub Actions (deploy.yml)
├── assets/               # favicon, images
├── slides/
│   ├── md/slides.md      # Slide content (Markdown)
│   ├── css/custom.css    # Custom slide styles
│   └── docs/             # Built HTML output (gitignored)
```

## Stack

| Technology | Purpose |
|------------|---------|
| [reveal-md](https://github.com/webpro/reveal-md) | Markdown → Reveal.js slide generator |
| [Reveal.js](https://revealjs.com/) | HTML presentation framework |
| [Tailwind CSS](https://tailwindcss.com/) | Utility-first CSS (via CDN) |
| [ECharts](https://echarts.apache.org/) | Interactive comparison chart |
| [Mermaid](https://mermaid.js.org/) | Diagram rendering |
| [Font Awesome](https://fontawesome.com/) | Icon set |
| [GitHub Actions](https://github.com/features/actions) | CI/CD for Pages |

## Contributing

Contributions are welcome! Please read the [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) guidelines first.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

MIT License — see the [LICENSE](LICENSE) file for details.

## Contact

GitHub: [https://github.com/watanabe3tipapa/slideshow-pe](https://github.com/watanabe3tipapa/slideshow-pe)
