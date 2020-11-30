# Utility-First UI

A Next.js 10 page styled with Tailwind CSS 2, including responsive layout utilities and system dark-mode variants.

## Requirements

- Node.js 14.15
- npm 6

## Development

```sh
npm install
npm run dev
```

Open `http://localhost:3000` to view the page.

## Production build

```sh
npm run build
npm start
```

Tailwind scans JavaScript files under `pages/` when producing the optimized stylesheet. The project uses Tailwind's PostCSS 7 compatibility package because the surrounding build pipeline has not moved to PostCSS 8.

Dark mode follows the operating-system preference through `darkMode: 'media'` in `tailwind.config.js`.
