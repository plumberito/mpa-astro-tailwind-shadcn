# mpa-astro-tailwind-shadcn

Template for a Multi-Page Application (MPA) using Astro 5 with Islands Architecture, Tailwind CSS v4, and Shadcn/ui (React islands). Intended to be used as a starting point — another LLM or developer can scaffold this template and have a production-ready structure from which end users can begin building immediately.

---

## Stack

| Layer | Technology |
|---|---|
| Framework | Astro 5 |
| Build tool | Vite (bundled into Astro) |
| Language | TypeScript |
| Router | File-based (Astro pages) |
| UI components | Shadcn/ui (as React islands) |
| UI integration | `@astrojs/react` |
| Styling | Tailwind CSS v4 (via `@tailwindcss/vite`) |
| Package manager | pnpm |
| Paradigm | Islands Architecture — zero JS by default, hydrate only what needs interactivity |

---

## Minimum requirements

### Dependencies

```json
{
  "dependencies": {
    "astro": "^5.0.0",
    "@astrojs/react": "^4.0.0",
    "react": "^19.0.0",
    "react-dom": "^19.0.0"
  },
  "devDependencies": {
    "@tailwindcss/vite": "^4.0.0",
    "@types/react": "^19.0.0",
    "@types/react-dom": "^19.0.0",
    "tailwindcss": "^4.0.0",
    "typescript": "~5.7.2"
  }
}
```

Shadcn/ui is installed component-by-component via its CLI. The minimum Shadcn setup requires:

```json
{
  "dependencies": {
    "class-variance-authority": "^0.7.0",
    "clsx": "^2.0.0",
    "tailwind-merge": "^3.0.0",
    "lucide-react": "^0.400.0",
    "@radix-ui/react-slot": "^1.0.0"
  }
}
```

---

## Project structure

```
/
├── public/
├── src/
│   ├── components/
│   │   └── ui/                # Shadcn components (React, used as islands)
│   ├── layouts/
│   │   └── Layout.astro       # Root HTML shell — fonts, global CSS, <slot />
│   ├── lib/
│   │   └── utils.ts           # cn() helper required by Shadcn
│   ├── pages/
│   │   └── index.astro        # Home route "/"
│   └── styles/
│       └── global.css         # Tailwind + @theme tokens
├── astro.config.mjs
├── components.json            # Shadcn/ui configuration file
├── tsconfig.json
└── package.json
```

---

## Key configuration files

### `astro.config.mjs`

React integration must be registered so Astro can process `.tsx` files. Tailwind is added as a Vite plugin (not a PostCSS plugin):

```js
import { defineConfig } from 'astro/config'
import react from '@astrojs/react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  integrations: [react()],
  vite: {
    plugins: [tailwindcss()],
  },
})
```

### `tsconfig.json`

Extends Astro's strict preset. `jsx` and `jsxImportSource` are required for React components:

```json
{
  "extends": "astro/tsconfigs/strict",
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    },
    "jsx": "react-jsx",
    "jsxImportSource": "react"
  }
}
```

### `components.json`

Shadcn configuration. Note `"rsc": false` — Astro pages are not React Server Components:

```json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "default",
  "rsc": false,
  "tsx": true,
  "tailwind": {
    "config": "",
    "css": "src/styles/global.css",
    "baseColor": "neutral",
    "cssVariables": true
  },
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils",
    "ui": "@/components/ui",
    "lib": "@/lib",
    "hooks": "@/hooks"
  },
  "iconLibrary": "lucide"
}
```

### `src/layouts/Layout.astro`

Root HTML shell shared by all pages. The frontmatter block imports the global CSS — Astro scopes and bundles it automatically:

```astro
---
import '../styles/global.css'
---

<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link
      href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700;800;900&family=JetBrains+Mono:wght@400;700&display=swap"
      rel="stylesheet"
    />
    <title>PLUMBERITO</title>
  </head>
  <body class="min-h-screen">
    <slot />
  </body>
</html>
```

### `src/pages/index.astro`

Home route at `/`. Pure Astro — zero JS shipped to the browser:

```astro
---
import Layout from '../layouts/Layout.astro'
---

<Layout>
  <div class="min-h-screen flex items-center justify-center">
    <div
      class="border-4 border-[#1e1b13] px-16 py-10"
      style="box-shadow: 8px 8px 0px 0px #1e1b13"
    >
      <h1
        class="text-[7rem] leading-none font-black uppercase tracking-tighter text-[#1e1b13] select-none"
        style="font-family: 'Space Grotesk', sans-serif"
      >
        PLUMBERITO
      </h1>
    </div>
  </div>
</Layout>
```

---

## Scaffold steps (for an LLM agent)

These are the ordered steps to bring this template to a working state from scratch:

1. `pnpm create astro@latest . --template minimal --typescript strict --no-install --no-git` — initialize minimal Astro project
2. Generate a `.gitignore` covering: `node_modules/`, `dist/`, `.astro/`, `*.tsbuildinfo`, `.env*`, `.pnpm-store/`, editor dirs (`.vscode/`, `.idea/`), OS files (`.DS_Store`, `Thumbs.db`), coverage output
3. `pnpm install` — install base Astro dependencies
4. Install React integration: `pnpm add @astrojs/react react react-dom` and `pnpm add -D @types/react @types/react-dom`
5. Install Tailwind v4: `pnpm add -D tailwindcss @tailwindcss/vite`
6. Update `astro.config.mjs` with the `react()` integration and `tailwindcss()` Vite plugin as shown above
7. Update `tsconfig.json` to add `jsx`, `jsxImportSource`, and the `@` alias — extend `astro/tsconfigs/strict`
8. Create `src/styles/global.css` with `@import "tailwindcss";` plus the `@theme` block and `body` noise texture
9. Create `src/layouts/Layout.astro` importing global CSS, Google Fonts, and `<slot />`
10. Create `src/pages/index.astro` using `Layout` and the PLUMBERITO home component
11. Install Shadcn minimum dependencies: `pnpm add class-variance-authority clsx tailwind-merge lucide-react @radix-ui/react-slot`
12. Create `src/lib/utils.ts` with the `cn()` helper
13. Create `components.json` with `"rsc": false` and point `tailwind.css` to `src/styles/global.css`
14. Run `pnpm dev` to verify

---

## Adding pages

Create a `.astro` file under `src/pages/`. Astro uses the filesystem as the route tree.

```
src/pages/about.astro          →  /about
src/pages/blog/index.astro     →  /blog
src/pages/blog/[slug].astro    →  /blog/:slug
```

## Using React islands

Import a React component into an `.astro` file and add a `client:*` directive to hydrate it:

```astro
---
import MyButton from '@/components/MyButton.tsx'
---

<!-- Renders on server only, no JS sent -->
<MyButton />

<!-- Hydrates on page load -->
<MyButton client:load />

<!-- Hydrates when visible in viewport -->
<MyButton client:visible />
```

Without a `client:*` directive, the component renders to static HTML only.

## Adding Shadcn components

```bash
pnpm dlx shadcn@latest add <component-name>
```

Components are added to `src/components/ui/` and can be imported as `@/components/ui/<component>`.

---

## Scripts

```json
{
  "scripts": {
    "dev": "astro dev",
    "build": "astro build",
    "preview": "astro preview"
  }
}
```
