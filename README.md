## Pete McPherson – Portfolio (Astro + Tailwind)

This is a minimal, fast portfolio site for **Pete McPherson**, built with **Astro** and **Tailwind CSS** and optimized for deployment on **Cloudflare Pages**.

All text and imagery are **placeholder content** intended to be replaced with Pete's real copy and assets.

### Tech stack

- **Framework**: Astro (static output, minimal JavaScript)
- **Styling**: Tailwind CSS (via PostCSS)
- **Hosting**: Cloudflare Pages

### Getting started

#### 1. Install dependencies

```bash
npm install
```

#### 2. Run the dev server

```bash
npm run dev
```

Then open the URL printed in the terminal (usually `http://localhost:4321`).

#### 3. Build for production

```bash
npm run build
```

The static site will be output to the `dist` directory.

### Project structure

- `src/pages/index.astro` – Home page with hero + primary newsletter form
- `src/pages/about.astro` – About page with story sections + newsletter
- `src/pages/projects.astro` – Projects page with `ProjectCard` grid + newsletter
- `src/components/Header.astro` – Header with navigation and current-page highlight
- `src/components/Footer.astro` – Simple footer with dynamic year
- `src/components/NewsletterForm.astro` – Newsletter signup form (frontend only)
- `src/components/ProjectCard.astro` – Reusable project preview card
- `src/layouts/BaseLayout.astro` – Base page layout, meta tags, header/footer wrapper
- `src/styles/globals.css` – Global styles + Tailwind directives
- `public/robots.txt` – Basic robots rules + sitemap reference
- `public/favicon.svg` – Placeholder favicon

### Tailwind CSS

Tailwind is configured via:

- `tailwind.config.mjs` – Tailwind config (content paths, custom fonts, accent color)
- `postcss.config.mjs` – PostCSS pipeline with Tailwind + Autoprefixer
- `src/styles/globals.css` – Imports the Fontshare fonts and Tailwind layers

`globals.css` is imported once in `BaseLayout.astro`, so Tailwind utilities are available across all pages and components.

### SEO & sitemap

- Each page sets an appropriate `<title>` and `<meta name="description">` through `BaseLayout.astro`.
- `@astrojs/sitemap` is enabled in `astro.config.mjs`. Update the `site` URL there to your real domain (e.g. `https://petemcpherson.com`) before deploying so sitemap URLs are correct.
- `public/robots.txt` references the sitemap and allows crawling of all pages.

### Deploying to Cloudflare Pages

1. **Push the repo to GitHub, GitLab, or Bitbucket.**
2. In **Cloudflare Pages**:
   - Create a new project and connect it to this repository.
   - Set the **Framework preset** to **Astro** (or leave as "None" and configure manually).
   - Use the following settings:
     - **Build command**: `npm run build`
     - **Build output directory**: `dist`
3. Add a **Node.js version** in your Pages project settings if needed (e.g. `18.x`).
4. Deploy. Cloudflare Pages will run the build and serve the static output from `dist`.

After deploying, update the `site` value in `astro.config.mjs` and redeploy to ensure your sitemap and canonical URLs point at the correct production domain.

### Customizing the content

All copy in the `.astro` files is clearly written as **placeholder text**. To customize:

- Edit headlines, paragraphs, and button copy directly in:
  - `src/pages/index.astro`
  - `src/pages/about.astro`
  - `src/pages/projects.astro`
- Swap the placeholder `projects` array in `src/pages/projects.astro` with real project data.
- Replace `public/favicon.svg` with a final icon when ready.

The newsletter form in `NewsletterForm.astro` is frontend-only; connect it later to your email service provider or a custom backend endpoint.


