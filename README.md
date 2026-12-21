# aaravdev.com

Personal portfolio website built with [Astro](https://astro.build/) and deployed at **[aaravdev.com](https://aaravdev.com)**. Designed to be fast, lightweight, and easy to maintain with zero runtime framework overhead.

## Overview

The site serves as a central hub for my software engineering background, academic research, game development projects, and resume. It uses a single-page main layout with smooth section navigation, tabbed content organization, and a dedicated theme system that defaults to dark mode.

## Features

- **Interactive Hero Section:** Full-viewport header featuring an HTML5 `<canvas>` animated network mesh background with a direct jump link to the main content.
- **Responsive About Section:** Two-column desktop layout pairing a profile card (photo, bio, and social links) with a tabbed panel for:
  - **Experience:** Roles, locations, timelines, and company badges/links
  - **Education:** Degrees and institutions
  - **Skills:** Categorized technology stacks organized by proficiency tier with Devicon/Simple Icons assets
  - **Interests:** Links and highlights outside of engineering
  - Automatically stacks vertically on mobile (`<= 768px`) with all four tabs aligned on a single non-scrolling row.
- **Projects Showcase:** Structured cards displaying project descriptions, collaborators, tech stacks, and uniform action buttons linking to live demos, PDF reports, and source repositories:
  - **Where’s My Angry Frog?** — Physics-based Unity/WebGL puzzle game (*Play in Browser* + [GitHub](https://github.com/angsoenW/ABD))
  - **Kepler DR25 Exoplanet Transit Classifier** — Multi-view 1D CNN with cross-attention fusion in PyTorch (*Read Report (PDF)* + [GitHub](https://github.com/yashp-1234/Kepler-Exoplanet-Transit-Classification))
  - **GNN Oversmoothing Study** — Depth evaluation across 32-layer Graph Neural Networks in PyTorch Geometric (*Read Report (PDF)*)
- **Dark / Light Theme Toggle:** Defaults to dark mode with user preference persisted in `localStorage` via `data-theme` attributes on `<html>`.
- **Custom Branding:** Stylized `AD` monogram favicon (`favicon.svg`) and custom typography/spacing rules.
- **Direct Resume Hosting:** Always accessible at [`/resume.pdf`](https://aaravdev.com/resume.pdf).
- **Travel Page:** Dedicated route (`/travel`) set up alongside the main portfolio.

## Tech Stack

- **Framework:** [Astro](https://astro.build/)
- **Frontend:** HTML5, CSS3, TypeScript, Vanilla JavaScript (inline scripts for canvas animation, tabs, and theme persistence)
- **Hosting & CI/CD:** GitHub Pages with automated builds on push via GitHub Actions
- **Domain & Email Routing:** Cloudflare DNS & Email Routing (`contact@aaravdev.com`)

## Project Structure

```text
├── public/
│   ├── logos/               # Organization & school logos (Experience / Education)
│   │   ├── fotr.png
│   │   ├── integem.jpeg
│   │   ├── mercury.png
│   │   ├── pac.jpeg
│   │   ├── roomready.jpeg
│   │   ├── ths.webp
│   │   ├── usc.png
│   │   └── utd.jpeg
│   ├── CNAME                # Custom domain config for GitHub Pages (aaravdev.com)
│   ├── favicon.svg          # Custom AD monogram favicon
│   ├── GNN_Report.pdf       # GNN Oversmoothing Study report
│   ├── Kepler_Report.pdf    # Kepler DR25 project report
│   ├── profile_pic.jpg      # About section avatar
│   └── resume.pdf           # Directly served resume
├── src/
│   ├── layouts/
│   │   └── Layout.astro     # Base HTML shell, metadata, and global imports
│   ├── pages/
│   │   ├── index.astro      # Main portfolio page (data, markup, and client scripts)
│   │   └── travel.astro     # Travel page route
│   └── styles/
│       └── global.css       # Theme variables, layout grids, buttons, and mobile breakpoints
├── AGENTS.md
├── astro.config.mjs
├── package.json
├── package-lock.json
├── README.md
└── tsconfig.json
```

## Local Development

### Prerequisites
- [Node.js](https://nodejs.org/) (v18+ recommended)
- `npm`

### Commands

```bash
# Install dependencies
npm install

# Start the local development server at http://localhost:4321
npm run dev

# Build the static site into ./dist/
npm run build

# Preview the production build locally
npm run preview
```

## Updating Content

- **Resume:** Replace `public/resume.pdf` with the new file (keeping the exact filename) and push to `main`.
- **Experience, Education, Skills & Projects:** Edit the data arrays and `<article class="project-card">` blocks in `src/pages/index.astro`.
- **Logos & Reports:** Add new organization logos under `public/logos/` and project PDFs under `public/`.
- **Styling & Mobile Breakpoints:** Edit `src/styles/global.css`. Mobile overrides for `.about-grid` and `.tabs-nav` are placed near the bottom of the stylesheet to preserve cascade order.

## Deployment

Every push to the default branch triggers a GitHub Actions workflow that runs `npm run build` and deploys the updated static output to GitHub Pages using `public/CNAME`. Cloudflare manages DNS records for `aaravdev.com` and forwards mail sent to `contact@aaravdev.com`.

## Contact

- **Website:** [aaravdev.com](https://aaravdev.com)
- **Email:** [contact@aaravdev.com](mailto:contact@aaravdev.com)
- **GitHub:** [@AaravDev26](https://github.com/AaravDev26)
