# Noël Atlas

One season. A world of traditions. Discover 100 destinations across six continents through the postcards and regional map views. The tree offers fourteen of those destinations as a starting point. Each visit adds a stamp to a passport stored on the current device.

## Run locally

Use Node.js 20.9 or newer and pnpm 10.

```sh
pnpm install --frozen-lockfile
pnpm dev
```

Open [localhost:3000](http://localhost:3000). Run `pnpm lint`, `pnpm exec tsc --noEmit`, and `pnpm build` to check the project. Use `pnpm start` to serve the production build.

## Deploy to Vercel

Import the repository into Vercel, select the Next.js framework preset, and deploy from the repository root. The atlas uses no environment variables, backend or account system.

## Artwork and sources

Each postcard links to its cultural sources and the original Wikimedia Commons photograph, including author and license. The local WebP copies preserve the source license and can be cropped for display. Map outlines are from [Natural Earth](https://www.naturalearthdata.com/about/terms-of-use/) and flags are from [flag-icons](https://github.com/lipis/flag-icons).

The built-in ImageGen tool created `public/images/winter-atlas.webp` using a prompt for panoramic 35 mm-style artwork with a snow-covered Christmas tree on the right, amber fairy lights, a golden star, distant Alpine villages, midnight-blue shadows and dark space on the left for the headline.

The interactive ornaments, animated Santa hat and synthesized soundtrack were created for Noël Atlas. The cursor is an original implementation inspired by [Christmas Cursor on 21st.dev](https://21st.dev/@dhxwhy/components/christmas-tree-cursor). The 21st.dev download limit prevented fetching the original source.
