# GigsHive Brand Kit

Version 1.0. Everything the frontend needs for colour, logo, favicon, social card and icons. All logos and icons are SVG; PNG and ICO exist only where browsers and social networks require them.

![Brand kit preview](preview.png)

> These are the first-release brand assets and replace the neutral placeholder tokens in Frontend Blueprint FOI-05. Change a value in `tokens/colors.json` and `tokens/tokens.css` and the apps follow, because components use the semantic tokens, not raw hex values.

## Brand idea

A hexagon (a hive cell) holding a **G**. Honey amber is the brand colour; deep ink navy carries text and trust. The hive suggests many people doing small pieces of work together.

## Folder map

| Folder | Contents |
|---|---|
| `tokens/` | `colors.json` (full palette and light/dark semantic sets), `tokens.css` (CSS variables), `tailwind.preset.ts` (Tailwind preset) |
| `logo/` | Mark, horizontal logo, stacked logo, each in full colour, reversed, mono ink and mono white |
| `favicon/` | `favicon.svg`, `favicon.ico`, PNG app icons (180, 192, 512, maskable 512), SVG sources |
| `social/` | `og-image.svg` and `og-image.png` (1200x630) |
| `icons/` | 69 individual SVG icons, `sprite.svg`, `icons.json` (name list) |
| `images/` | Original SVG illustrations, avatars, portfolio art, empty states and a hex pattern, with a placement table (`images/README.md`) |
| `preview.html` / `preview.png` | One-page overview of everything above |

## Colour

| Role | Token | Value |
|---|---|---|
| Brand | honey-500 | #F5A000 |
| Brand ink | ink-900 | #0F1626 |
| Page background | `--gh-bg` | ink-50 #F4F6FA (light), ink-950 #090E1A (dark) |
| Primary button | `--gh-primary` with `--gh-primary-text` | honey-500 with ink-900 text |
| Secondary button | `--gh-secondary` with `--gh-secondary-text` | ink-900 with white text |
| Links | `--gh-link` | blue-600 #1D4ED8 |
| Success, danger, warning, info | `--gh-success`, `--gh-danger`, `--gh-warning`, `--gh-info` | green, red, orange, blue (each with a `-bg` tint) |

Honey is for fills, never for body text on white (its text contrast is too low). Use honey-600 or darker for any amber text.

Full scales (50 to 900, ink to 950) are in `tokens/colors.json`. Contrast of the semantic pairs (WCAG AA needs 4.5 for text):

| Theme | Pair | Ratio |
|---|---|---|
| light | text on bg | 16.69 |
| light | text on surface | 18.06 |
| light | text-muted on surface | 8.74 |
| light | text-subtle on surface | 5.53 |
| light | primary-text on primary | 8.52 |
| light | primary-text on primary-hover | 10.5 |
| light | secondary-text on secondary | 18.06 |
| light | link on surface | 6.7 |
| light | success on success-bg | 4.79 |
| light | danger on danger-bg | 5.91 |
| light | warning on warning-bg | 4.88 |
| light | info on info-bg | 6.16 |
| dark | text on bg | 17.82 |
| dark | text on surface | 16.69 |
| dark | text-muted on surface | 9.12 |
| dark | text-subtle on surface | 5.38 |
| dark | primary-text on primary | 10.5 |
| dark | primary-text on primary-hover | 12.03 |
| dark | secondary-text on secondary | 16.69 |
| dark | link on surface | 10.01 |
| dark | success on success-bg | 8.88 |
| dark | danger on danger-bg | 6.39 |
| dark | warning on warning-bg | 7.6 |
| dark | info on info-bg | 9.05 |

## Typography

- **Inter** for all interface text (Regular 400, Medium 500, SemiBold 600).
- **Poppins** Bold for the wordmark and large display headings only.
- Both are open-source Google Fonts. Load them with `next/font/google` so they are self-hosted.

## Logo rules

- Clear space: at least the height of the hexagon's G on every side.
- Minimum size: mark 16 px, horizontal logo 96 px wide.
- On white or light backgrounds use `gigshive-logo.svg`. On ink or dark photos use `gigshive-logo-reversed.svg`. On honey or in one-colour print use the mono files.
- Do not recolour, stretch, rotate, add effects, or retype the wordmark. The wordmark is outlined paths, so no font is needed.

## Using it in the apps

```ts
// tailwind.config.ts
import preset from '@/brand/tokens/tailwind.preset';
export default { presets: [preset], content: ['./src/**/*.{ts,tsx}'] };
```

```css
/* globals.css */
@import '../brand/tokens/tokens.css';
```

Dark mode follows the system setting, or force it with `data-theme="dark"` / `data-theme="light"` on `<html>`.

Icons use `currentColor`, so they take the text colour:

```tsx
// With SVGR (recommended): import Home from '@/brand/icons/home.svg';
<Home className="size-5 text-gh-text-muted" />
// Or the sprite:
<svg className="size-5"><use href="/icons/sprite.svg#gh-home" /></svg>
```

Icons are 24 px grid, 1.75 px stroke, round caps. Decorative icons are `aria-hidden`; icon-only buttons need an `aria-label`.

Metadata for each app:

```html
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="icon" href="/favicon.ico" sizes="48x48">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
<meta property="og:image" content="/og-image.png">
```

Web manifest icons: `icon-192.png`, `icon-512.png`, and `icon-maskable-512.png` (purpose `maskable`).

## Placeholder items

- The social card tagline ("Find work. Hire talent. Get paid safely.") is placeholder copy until the product owner supplies one.
- The logo and palette are the engineering lead's first release. If a designer replaces them, keep the file names and token names so nothing in the apps changes.
