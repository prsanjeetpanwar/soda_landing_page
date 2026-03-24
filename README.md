# 🥤 Fizzi — Interactive Soda Landing Page

![Next.js](https://img.shields.io/badge/Next.js-14-black?style=flat-square&logo=next.js)
![Three.js](https://img.shields.io/badge/Three.js-r3f-black?style=flat-square&logo=three.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?style=flat-square&logo=typescript)
![Prismic](https://img.shields.io/badge/CMS-Prismic-6B47ED?style=flat-square)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3-38B2AC?style=flat-square&logo=tailwind-css)

A visually rich, scroll-driven soda brand landing page built with **Next.js**, **React Three Fiber**, and **Prismic CMS**. Features 3D animated soda cans, smooth scroll interactions, and a fully component-driven architecture.

---

## ✨ Features

- **3D Soda Can Viewer** — Interactive floating cans rendered via `@react-three/fiber` and `@react-three/drei`, with per-flavor texture mapping and metallic material shading
- **Scroll-Driven Animations** — GSAP-powered scroll sequences that animate the 3D scene in sync with page scroll
- **Multi-Flavor Support** — Five distinct flavors (Black Cherry, Lemon Lime, Grape, Strawberry Lemonade, Watermelon) each with unique label textures
- **Prismic CMS Integration** — Content-managed buttons and links via `@prismicio/client` and `@prismicio/next`
- **Animated Logo & Circle Text** — SVG-based animated branding elements including a spinning circular tagline badge
- **Responsive Layout** — Mobile-first design using Tailwind utility classes throughout
- **ViewCanvas Architecture** — Fixed-position WebGL canvas that persists across page sections using `@react-three/drei`'s `View.Port`

---

## 🗂️ Project Structure

```
components/
├── Bounded.tsx          # Layout wrapper with max-width centering
├── Button.tsx           # CTA button powered by Prismic link fields
├── CircleText.tsx       # Spinning SVG circular text badge
├── FizziLogo.tsx        # Animated SVG brand logo with wave mask
├── FloatingCan.tsx      # R3F floating, rotating 3D soda can
├── Footer.tsx           # Footer with logo + circle text badge
├── Header.tsx           # Top nav with Fizzi logo
├── SodaCan.tsx          # Core 3D can mesh with GLTF + texture loading
├── TextSplitter.tsx     # Word/character splitter for GSAP text animations
└── ViewCanvas.tsx       # Global fixed WebGL canvas using R3F View
```

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Next.js 14 | App router, SSR, and page structure |
| React Three Fiber | Declarative 3D rendering in React |
| `@react-three/drei` | Float animation, GLTF loader, View system |
| Three.js | WebGL mesh, material, and texture handling |
| GSAP | Scroll-triggered animations |
| Prismic CMS | Headless CMS for slice-based content |
| Tailwind CSS | Utility-first responsive styling |
| TypeScript | Full type safety across all components |
| clsx | Conditional className composition |

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- A [Prismic](https://prismic.io) account and repository

### Installation

```bash
git clone https://github.com/your-username/fizzi-landing.git
cd fizzi-landing
npm install
```

### Environment Variables

Create a `.env.local` file at the project root:

```env
NEXT_PUBLIC_PRISMIC_ENVIRONMENT=your-prismic-repo-name
```

### Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the site.

### Build

```bash
npm run build
npm start
```

---

## 🎨 3D Can Flavors

The soda can model (`/public/Soda-can.gltf`) is shared across all flavors. Label textures are swapped dynamically:

| Flavor Key | Label File |
|---|---|
| `blackCherry` | `/labels/cherry.png` |
| `lemonLime` | `/labels/lemon-lime.png` |
| `grape` | `/labels/grape.png` |
| `strawberryLemonade` | `/labels/strawberry.png` |
| `watermelon` | `/labels/watermelon.png` |

To add a new flavor, add an entry to `flavorTextures` in `SodaCan.tsx` and place the corresponding texture in `/public/labels/`.

---

## 📐 Architecture Notes

- **`ViewCanvas`** mounts a single persistent WebGL `<Canvas>` fixed to the viewport. Individual page sections each declare a `<View>` region, and `View.Port` composites them all into the shared canvas — enabling zero-flicker 3D across scroll sections.
- **`TextSplitter`** wraps each character in an individually addressable `<span>`, enabling per-character GSAP stagger animations.
- **`FloatingCan`** wraps `SodaCan` inside `@react-three/drei`'s `<Float>` for idle bobbing and rotation, with configurable speed and intensity props.

---

## 📄 License

MIT — feel free to use this as a starting point for your own 3D product landing pages.

---

> Built with ❤️ using Next.js + React Three Fiber
