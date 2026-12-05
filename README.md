# nocosheet.github.io

Landing page for [nocosheet](https://github.com/nocosheet/nocosheet), built with Astro and deployed to GitHub Pages.

## Develop

```sh
pnpm install
pnpm dev
```

## Build

```sh
pnpm build
```

Pushing to `main` deploys through `.github/workflows/deploy.yml`. Set Pages source to GitHub Actions in the repository settings.

## Guide videos

`/guides` is built from `src/data/guides.ts`. To add or replace a video, copy it to
`public/videos/<module>/<lesson>.mp4` with a poster image next to it as `<lesson>.webp`. A new lesson also needs an
entry in `guides.ts` with the same slug.
