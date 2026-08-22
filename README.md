![Slideshow-PE](assets/ogp.svg)

[![License](https://img.shields.io/github/license/watanabe3tipapa/slideshow-pe.svg)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/watanabe3tipapa/slideshow-pe.svg)](https://github.com/watanabe3tipapa/slideshow-pe/commits/main)
[![Stars](https://img.shields.io/github/stars/watanabe3tipapa/slideshow-pe.svg)](https://github.com/watanabe3tipapa/slideshow-pe/stargazers)

[English](README.md) | [日本語](README_ja.md)

# Slideshow-PE

A landing page and reveal-md slide template for creating and publishing slideshows on GitHub Pages.

Live demo: https://watanabe3tipapa.github.io/slideshow-pe/

## Summary

This repository provides a Tailwind-based landing/guide page plus a reveal-md-based Markdown → Reveal.js slide workflow. It includes scripts to preview and build the slides locally and a GitHub Actions workflow (under .github/workflows) intended for deploying to GitHub Pages.

## Key features

- Landing page with Tailwind CSS (includes dark mode, mobile navigation, and a scroll-spy style guide)
- reveal-md slides: Markdown converted to Reveal.js presentations
- Local npm scripts for previewing and building slides
- GitHub Actions workflow present for Pages deployment (see .github/workflows)
- Responsive, mobile-first design

## Screenshot

![Screenshot](assets/ogp.svg)

## Quick start (confirmed)

Clone and install dependencies:

```bash
git clone https://github.com/watanabe3tipapa/slideshow-pe.git
cd slideshow-pe
npm install
```

Available npm scripts (from package.json):

- Preview the landing page locally:

```bash
npm run dev
```

- Build reveal-md slides (generates static HTML under slides/docs):

```bash
npm run build
```

- Preview the built slides locally:

```bash
npm run preview
```

The above commands are the repository's provided scripts (see package.json for details).

## Project structure (excerpt)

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

## Stack (as listed in repository)

- reveal-md — Markdown → Reveal.js slide generator
- Reveal.js — HTML presentation framework
- Tailwind CSS — Utility-first CSS (via CDN)
- ECharts — Interactive comparison chart
- Mermaid — Diagram rendering
- Font Awesome — Icon set
- GitHub Actions — CI/CD for Pages

## Contributing

Contributions are welcome. The repository includes CONTRIBUTING.md and CODE_OF_CONDUCT.md (and Japanese equivalents). Typical workflow:

1. Fork the repository
2. Create a feature branch
3. Commit and push your changes
4. Open a Pull Request

Please refer to the included CONTRIBUTING documents for details.

## License

MIT License — see the LICENSE file for details.

## Contact

Repository: https://github.com/watanabe3tipapa/slideshow-pe

## Development status

Repository is not archived (last recorded update: 2026-05-14). See the commit history and .github/workflows for deployment automation details.
