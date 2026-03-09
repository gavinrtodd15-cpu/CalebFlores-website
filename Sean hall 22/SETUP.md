# Coach Sean Hall — React / shadcn Migration Guide

## Current State
The site is plain HTML/CSS. The shader background has been added via
vanilla Three.js (loaded from CDN) so it works **right now** in the browser.

The React component source files are saved in:
```
components/ui/background-paper-shaders.tsx
components/ui/demo.tsx
```

---

## To fully migrate to Next.js + shadcn (recommended for future components)

### 1. Prerequisites
Install Node.js (https://nodejs.org/) if not already installed.

### 2. Create a new Next.js + shadcn project

```bash
npx create-next-app@latest sean-hall-react --typescript --tailwind --eslint --app --src-dir=no --import-alias="@/*"
cd sean-hall-react
```

### 3. Initialize shadcn/ui

```bash
npx shadcn@latest init
```

When prompted:
- Style: **Default**
- Base color: **Slate**
- CSS variables: **Yes**

This creates `components/ui/` — the required folder for all shadcn components.
> **Why `components/ui/` matters:** shadcn resolves component imports from this
> path by convention. All UI primitives (Button, Card, etc.) and custom
> components like the shader background live here so imports work consistently.

### 4. Install the NPM dependencies for the shader component

```bash
npm install three @react-three/fiber @paper-design/shaders-react
npm install -D @types/three
```

### 5. Copy the component files

Copy `components/ui/background-paper-shaders.tsx` and
`components/ui/demo.tsx` from this folder into the new project's
`components/ui/` directory.

### 6. Replace `app/globals.css` with the provided theme

Replace the contents of `app/globals.css` with the theme CSS from the task
(the oklch-based dark theme with shadcn variable names).

### 7. Use the demo component in your hero page

In `app/page.tsx`:

```tsx
import DemoOne from "@/components/ui/demo"

export default function Home() {
  return <DemoOne />
}
```

Or wrap it as a background layer behind existing content:

```tsx
import { MeshGradient } from "@paper-design/shaders-react"

export default function HeroSection() {
  return (
    <section className="relative min-h-screen flex items-center">
      {/* Shader background */}
      <MeshGradient
        className="absolute inset-0 w-full h-full"
        colors={["#000d1a", "#001540", "#002868", "#0a1f52"]}
        speed={1.0}
        backgroundColor="#000d1a"
      />
      {/* Hero content goes on top */}
      <div className="relative z-10">
        {/* ... */}
      </div>
    </section>
  )
}
```

### 8. Run the dev server

```bash
npm run dev
```

---

## What's already done (vanilla HTML version)

| File | What it does |
|---|---|
| `js/hero-shader.js` | Vanilla Three.js port of all shaders — loads via ES module |
| `index.html` | Loads `hero-shader.js` as `<script type="module">` |
| `css/style.css` | shadcn theme tokens appended + z-index fixes for shader canvas |
| `components/ui/background-paper-shaders.tsx` | Original React component (ready for React migration) |
| `components/ui/demo.tsx` | Original demo component (ready for React migration) |
