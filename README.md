<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/banner-dark.svg"><img src="docs/readme/banner-light.svg" width="100%" alt="Portfolio 2.0. A bilingual single-page portfolio styled as a collectible toy dossier, built with React, Vite and no backend."></picture>

<p align="center"><a href="#getting-started">Getting started</a> · <a href="https://github.com/nugrahalabib">More of my work</a> · <a href="https://nugrahalabib.com">nugrahalabib.com</a></p>

## Overview

Portfolio 2.0 is the second generation of Nugraha Labib Mujaddid's (Nugi's) personal site. It is one page in English and Indonesian, styled as a collectible toy crossed with a dossier: monospace labels, barcodes, scanlines, a mascot that changes outfit for each role, and one red accent.

Every word on the page lives in one typed file, src/config/portfolio.ts, with an English and an Indonesian value side by side. The sections render themselves from that data, so adding a project or a journey entry means editing data, not markup. There is no backend: contact runs through mailto and the chat orb answers from keywords.

**Three generations of nugrahalabib.com.** [1.0, ultimate-web-portfolio](https://github.com/nugrahalabib/ultimate-web-portfolio): Next.js 16 and Directus, retired in September 2026. 2.0, this repository: a static React and Vite single page. [3.0, web-portfolio-3.0](https://github.com/nugrahalabib/web-portfolio-3.0): the live site at [nugrahalabib.com](https://nugrahalabib.com). 3.0 grew out of this code base: the same React 19, Vite 8 and Tailwind 4 foundation and the same mascot, rebuilt with prerendering and a self-hosted CMS.

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/features-dark.svg"><img src="docs/readme/features-light.svg" width="100%" alt="What Portfolio 2.0 does: Seven-role animated hero, English and Indonesian, Content as data, Identity dossier, Journey and archives, Keyword chat orb, Two-mode contact console, Static and fast to host."></picture>

## Why it exists

Portfolio 2.0 is the second generation of Nugraha Labib Mujaddid's personal site: a single bilingual page with a strong visual identity, a collectible toy crossed with a dossier. It drops the CMS and the server of generation 1.0 and keeps every word in one typed file, so the whole site is a static build. Its React, Vite and Tailwind foundation and its mascot became the starting point of generation 3.0.

Generation 1.0 needed a running CMS and a server for every page view. For a personal site that changes a few times a month, that was more moving parts than the content needed.

Generation 2.0 trades the admin for simplicity: content as typed data next to the code, a static build that any host can serve, and a design with a clear point of view instead of a template.

| Who | What they do with it |
| --- | --- |
| **Visitors** | Read the profile, roles, skills, journey and archive in English or Indonesian on one page, and reach out by email. |
| **Owner** | Changes the content by editing one TypeScript file; the type checker catches missing translations or fields before the build. |

## Tour

### 1. Hero and identity

A typewriter cycles seven roles while a matching mascot video plays, next to the name and the two main actions. The About dossier adds count-up stats, a live Jakarta clock and key signals.

- Seven roles, seven mascot videos
- Monospace labels, barcodes and status lights as the design language

<img src="docs/readme/screens/01-hero.jpg" width="100%" alt="The hero with the rotating role and the mascot.">

<sub>The hero with the rotating role and the mascot.</sub>

<p><img src="docs/readme/screens/02-about-dossier.jpg" width="49%" alt="The About dossier with count-up stats."> <img src="docs/readme/screens/03-what-i-do.jpg" width="49%" alt="What I do, as dark system cards."></p>

<sub>Left: The About dossier with count-up stats. · Right: What I do, as dark system cards.</sub>

<p><img src="docs/readme/screens/04-skills.jpg" width="100%" alt="Skills with years of practice and a detailed matrix."></p>

<sub>Skills with years of practice and a detailed matrix.</sub>

### 2. Journey and archives

Scroll-snap carousels with category tabs, a progress gauge and detail panels. Journey covers ventures, experience, education, certifications and organisations; the archives cover projects and news.

- Tab counts are derived from the data
- Drag or use the chevrons to move through cards

<img src="docs/readme/screens/05-journey.jpg" width="100%" alt="Journey, experience tab.">

<sub>Journey, experience tab.</sub>

<p><img src="docs/readme/screens/06-archives.jpg" width="49%" alt="The archives, architecture and design tab."> <img src="docs/readme/screens/07-news-and-milestones.jpg" width="49%" alt="News and milestones."></p>

<sub>Left: The archives, architecture and design tab. · Right: News and milestones.</sub>

### 3. Contact and the chat orb

The contact console has Quick Connect and Compose modes, both built on email with no server. The chat orb answers from keyword rules with rich Markdown, tables and action buttons, and is clear that no model is called.

- Compose builds a mailto message from intent templates
- Orb eyes follow the cursor

<img src="docs/readme/screens/08-contact.jpg" width="100%" alt="The contact console.">

<sub>The contact console.</sub>

<p><img src="docs/readme/screens/09-chat-orb.jpg" width="100%" alt="The chat orb open over the hero."></p>

<sub>The chat orb open over the hero.</sub>

### 4. Two languages and phones

One toggle switches every string between English and Indonesian without a reload. The layout stacks into one column on phones.

- Every string is a LocalizedString with en and id values
- No router: one page, anchored sections

<img src="docs/readme/screens/10-indonesian.jpg" width="100%" alt="The hero in Indonesian.">

<sub>The hero in Indonesian.</sub>

<p><img src="docs/readme/screens/11-phone.jpg" width="100%" alt="The hero at phone width."></p>

<sub>The hero at phone width.</sub>

## How it is built

A Vite 8 single-page app in React 19 and TypeScript 6. src/config/portfolio.ts holds all content as typed data with English and Indonesian values side by side; a LanguageContext picks the value for the current language, and each section in src/sections renders from that data.

Tailwind CSS 4 is configured CSS first, with the brand tokens in an @theme block in src/index.css. Framer Motion drives the reveals, carousels and the orb. npm run build runs tsc -b before Vite, so type errors and unused imports fail the build.

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/architecture-dark.svg"><img src="docs/readme/architecture-light.svg" width="100%" alt="How Portfolio 2.0 is built."></picture>

### Decisions

| Decision | Why |
| --- | --- |
| Content as typed data | One file to edit, and the compiler checks that every entry has both languages and every field. |
| No backend | Contact goes through mailto and the chat orb runs in the browser, so the build can be served from any static host. |
| Honest mock assistant | Keyword rules give fast, on-brand answers without API keys or cost, and the README says it is a mock. |

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/stack-dark.svg"><img src="docs/readme/stack-light.svg" width="100%" alt="Portfolio 2.0 stack."></picture>

### Highlights

- The build type checks first, and noUnusedLocals is on, so an unused import fails the build before Vite bundles.
- Tailwind 4 is configured CSS first: brand colours and fonts live in an @theme block, with no tailwind.config file.
- The chat orb is honest about what it is: keyword rules in the browser, no API calls and no keys.
- The same code base became the foundation of Portfolio 3.0.

## Getting started

This is generation 2.0 of nugrahalabib.com. The live site is now
[web-portfolio-3.0](https://github.com/nugrahalabib/web-portfolio-3.0). Generation 2.0 is a static single page with no
backend, no database and no environment variables, so it runs with Node.js alone.

## Requirements

- Node.js 20.19 or newer (needed by Vite 8; tested with Node 22)

## Run it

```bash
npm install
npm run dev        # Vite dev server on http://localhost:5173
```

| Command | What it does |
| --- | --- |
| `npm run dev` | Vite dev server with hot reload |
| `npm run build` | `tsc -b`, then `vite build` into `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | ESLint (flat config) |

`tsconfig.app.json` turns on `noUnusedLocals` and `noUnusedParameters`, so an unused import fails `npm run build` even
when `npm run dev` still works. Check the build, not only the dev server.

## Change the content

Everything on the page comes from `src/config/portfolio.ts`. Each text is a `LocalizedString` with an `en` and an `id`
value. Projects are filtered by `mainCategory` and `subCategory`, timeline entries by `category`, and the tab counts are
computed from the data. Brand colours and fonts live in the `@theme` block of `src/index.css` (Tailwind CSS 4 has no
`tailwind.config` file here).

## Deploy

Upload the `dist/` folder to any static host. There is no CI or Docker setup in this repository. The mascot videos in
`public/assets` have spaces and `&` in their file names; some hosts need those URL-encoded.

## What was verified

On 26 November 2026, on a clean copy of the last commit: `npm ci`, `npm run dev` (all screenshots in this README come
from it), `npm run build` (passes; Vite warns that the main JavaScript chunk is larger than 500 kB) and `npm run lint`
(reports 17 errors and 2 warnings, mostly the React hooks rules about setting state inside effects; they do not block
the build).

Corrections to the previous README: the structure tree did not list `src/sections/Ventures.tsx` (present but not used
by `App.tsx`) or `src/App.css`; the status and build badges were static images, not live checks; this generation is no
longer the live site.

## Project structure

```text
src/
├── config/portfolio.ts      all content, English and Indonesian side by side
├── context/LanguageContext  current language (en or id)
├── sections/                Hero, About, WhatIDo, Skills, Timeline, Projects, Contact
├── components/              Navbar, Footer, Section, TechCorner, Barcode, PartnerTicker, AIChatWidget
├── index.css                Tailwind @theme tokens and keyframes
└── App.tsx                  page order and the custom cursor
public/docs/readme/               mascot image and the hero and role videos
```

Repository leftovers: `src/sections/*.tsx.bak` backup files, `print_full_keys.py` (a scratch script), and the Vite
template files in `src/assets`.

## License

All rights reserved. See [LICENSE](LICENSE). The mascot, the videos and the words belong to
Nugraha Labib Mujaddid; brand names belong to their owners.

---

<sub>Made by [Nugraha Labib Mujaddid](https://github.com/nugrahalabib) · [nugrahalabib.com](https://nugrahalabib.com) · [nugrahalabib@gmail.com](mailto:nugrahalabib@gmail.com)</sub>
