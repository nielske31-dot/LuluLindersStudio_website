# Lulu Linders — Portfolio (Astro)

Minimal, elegant static portfolio for writer Lulu Linders. Inspired by floorsnels.nl and rickvanderklooster.com.

## Tech

- Astro (no JS frameworks)
- Plain CSS, system fonts (serif for titles, sans for body)

## Run locally

1. Install dependencies

```cmd
npm install
```

2. Start dev server

```cmd
npm run dev
```

3. Build for production

```cmd
npm run build
npm run preview
```

## Customize

- Edit `src/components/Header.astro` to change the name, role, and navigation.
- Update colors and typography in `src/styles/global.css`.
- Replace placeholder copy in pages under `src/pages/`.
- Swap `public/favicon.svg` with your own.

## Notes

- Background: `#f7f5f1`
- Text: `#1a1a1a`
- Accent hover: `#999`
- Layout: sticky top header with brand on the left, content centered with max width.
