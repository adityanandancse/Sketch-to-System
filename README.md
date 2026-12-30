<div align="center">

<img src="./docs/banner.png" width="100%" alt="Sketch to System" />

# Sketch to System

**Portfolio of Aditya Nandan — from first sketch to shipped system.**

[Live site](https://aditya.aditeraction.com) · [Features](#-highlights) · [Tech Stack](#-tech-stack) · [Getting Started](#-getting-started)

[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Three.js](https://img.shields.io/badge/Three.js-0.187-000000?style=for-the-badge&logo=threedotjs&logoColor=white)](https://threejs.org/)
[![GSAP](https://img.shields.io/badge/GSAP-3-88CE02?style=for-the-badge&logo=greensock&logoColor=black)](https://gsap.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38BDF8?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=for-the-badge&logo=cloudflareworkers&logoColor=white)](https://workers.cloudflare.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-E2231A?style=for-the-badge)](#-license)

</div>

## 📖 About

**Sketch to System** is the personal portfolio of Aditya Nandan, a full-stack software engineer. The name is the thesis: one continuous line from the first sketch on paper to software running in production, with no hand-offs where intent gets lost.

The site is a single scrolling page that moves through an interactive hero, an about statement, project case studies, an approach breakdown, experience, impact and contact. It is built as a static export and served from Cloudflare Workers.

## ✨ Highlights

- **Fluid hero:** a WebGL fluid-dye simulation reacts to the pointer behind the headline, written as a custom Three.js shader pipeline.
- **Work case studies:** each project carries its own facts, stats and outcomes, with transitions rendered on a dedicated WebGL canvas.
- **Scroll choreography:** GSAP `ScrollTrigger` and `SplitText` drive section reveals, synced to Lenis smooth scrolling.
- **Motion that respects the user:** every animation, the smooth scroll and the 3D scenes check `prefers-reduced-motion` and fall back to a static layout.
- **Lazy 3D:** the fluid and work canvases are dynamically imported and images lazy-load, so heavy WebGL work never blocks first paint.
- **Content in one place:** all copy and project data live in a single typed `site.ts`, with a draft mode that shows unfinished content only in development.

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router, static export) |
| Language | TypeScript 5 |
| UI | React 19 |
| Styling | Tailwind CSS 4 (Turbopack loader) |
| 3D / WebGL | Three.js, @react-three/fiber, @react-three/drei |
| Animation | GSAP (@gsap/react, ScrollTrigger, SplitText), motion |
| Smooth scroll | Lenis |
| Deployment | Cloudflare Workers via Wrangler |
| Tooling | ESLint 9, Bun |

## 🗂️ Project Structure

```
sketch-to-system/
├── docs/                   # README assets (banner)
├── public/                 # Static assets: icons, images, audio, resume, llms.txt
├── src/
│   ├── app/                # App Router: layout, page, robots, sitemap, 404
│   ├── components/
│   │   ├── providers/      # SmoothScroll (Lenis + GSAP) and context
│   │   ├── sections/       # Hero, About, Works, Approach, Experience, Impact, Contact, Footer
│   │   ├── three/          # FluidDye and WorkCanvas WebGL scenes
│   │   └── ui/             # TopBar, RollText, DraftBadge
│   ├── content/            # site.ts — all copy and project data
│   ├── hooks/              # useISTClock, usePinnedLayout
│   └── lib/                # fonts, draft mode, structured data, textures
├── next.config.ts          # Static export config
└── wrangler.jsonc          # Cloudflare Workers deployment
```

## 🚀 Getting Started

### Prerequisites

- [Bun](https://bun.sh/) `1.4.4` (the pinned package manager) — or Node.js with your own package manager
<!-- TODO: confirm minimum Node.js version if Node is the intended fallback -->

### Install

```bash
bun install
```

### Scripts

| Command | What it does |
|---|---|
| `bun run dev` | Start the Next.js dev server |
| `bun run build` | Build the static export (`out/`) |
| `bun run start` | Serve the production build |
| `bun run lint` | Run ESLint |
| `bun run preview` | Build, then preview on Wrangler locally |
| `bun run deploy` | Build, then deploy to Cloudflare Workers |

## ♿ Performance & Accessibility

- **Reduced motion:** animations, smooth scroll and WebGL scenes are disabled when the visitor prefers reduced motion, and pinned layouts collapse to a normal scroll.
- **Deferred 3D:** the fluid hero and work canvas are code-split via dynamic imports; project images use native lazy loading.
- **Capped render cost:** the WebGL scenes clamp device pixel ratio and simulation resolution to keep the fluid simulation affordable on lower-end hardware.
- **Static export:** the whole site ships as static HTML/CSS/JS from the edge — no server runtime on the request path.

## 📄 License

MIT © 2026 Aditya Nandan — see [LICENSE](./LICENSE).

---

<div align="center">

Built by Aditya Nandan · [GitHub](https://github.com/adityanandancse) · [LinkedIn](https://www.linkedin.com/in/theadityanandan/)

</div>
