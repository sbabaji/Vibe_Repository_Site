# AGENTS.md - Pete McPherson Portfolio Documentation

## Project Overview

This is a minimal, bold portfolio website for Pete McPherson built with Astro and Tailwind CSS. The site focuses on educating visitors about Pete's background and accomplishments while encouraging newsletter signups through prominent CTAs.

**Primary Goals:**
- Educate visitors about Pete McPherson
- Drive newsletter signups (primary CTA)
- Showcase projects and background
- Maintain clean, minimal aesthetic with bold red accents

**Tech Stack:**
- **Framework:** Astro 5.16.6 (static site generator, ships zero JS by default)
- **Styling:** Tailwind CSS 3.4.0
- **Build Tool:** Astro's built-in Vite-based bundler
- **Deployment:** Cloudflare Pages (configured for free plan)

---

## Project Structure

```
Vibe/
├── public/
│   ├── favicon.svg          # Placeholder favicon (PM monogram)
│   └── robots.txt           # SEO robots file
├── src/
│   ├── components/
│   │   ├── Footer.astro     # Site footer component
│   │   ├── Header.astro     # Navigation header component
│   │   ├── NewsletterForm.astro  # Email capture form component
│   │   └── ProjectCard.astro      # Project display card component
│   ├── layouts/
│   │   └── BaseLayout.astro # Main layout wrapper with Header/Footer
│   ├── pages/
│   │   ├── index.astro      # Home page (/)
│   │   ├── about.astro      # About page (/about)
│   │   └── projects.astro   # Projects page (/projects)
│   └── styles/
│       └── globals.css      # Global styles + Tailwind imports
├── astro.config.mjs         # Astro configuration
├── tailwind.config.mjs      # Tailwind CSS configuration
├── postcss.config.mjs       # PostCSS configuration
├── package.json             # Dependencies and scripts
├── README.md                # Setup and deployment instructions
└── AGENTS.md                # This documentation file
```

---

## Configuration Files

### `package.json`

**Dependencies:**
- `astro`: ^5.16.6 - Core framework
- `@astrojs/sitemap`: ^3.0.0 - Automatic sitemap generation

**Dev Dependencies:**
- `tailwindcss`: ^3.4.0 - Utility-first CSS framework
- `postcss`: ^8.4.0 - CSS processing
- `autoprefixer`: ^10.4.0 - Automatic vendor prefixing

**Scripts:**
- `npm run dev` - Start development server (typically http://localhost:4321)
- `npm run build` - Build for production (outputs to `dist/`)
- `npm run preview` - Preview production build locally
- `npm run lint` - Placeholder lint script (currently just echoes)

### `astro.config.mjs`

```javascript
import { defineConfig } from 'astro/config';
import sitemap from '@astrojs/sitemap';

export default defineConfig({
  site: 'https://example.com',  // ⚠️ UPDATE THIS before production deployment
  integrations: [sitemap()],
  srcDir: 'src',
  outDir: 'dist'
});
```

**Key Settings:**
- `site`: Base URL for sitemap generation (must be updated to production domain)
- `integrations`: Includes sitemap plugin for automatic SEO sitemap generation
- `srcDir`: Source directory (`src/`)
- `outDir`: Build output directory (`dist/`)

### `tailwind.config.mjs`

**Custom Theme Extensions:**

1. **Colors:**
   - `violentRed: '#E10600'` - Bold red accent color for CTAs and highlights

2. **Font Families:**
   - `heading: ['Khand', 'system-ui', 'sans-serif']` - Bold, uppercase headings
   - `body: ['Switzer', 'system-ui', 'sans-serif']` - Clean body text

3. **Max Width:**
   - `content: '60rem'` (960px) - Maximum content width for centered layout

**Content Paths:**
- Scans all `.astro`, `.html`, `.js`, `.jsx`, `.ts`, `.tsx`, `.vue`, `.svelte` files in `src/`

### `postcss.config.mjs`

Configures PostCSS to process Tailwind CSS and apply autoprefixer for vendor prefixes.

---

## Styling System

### Design Philosophy

- **Clean & Minimal:** Lots of white space, no clutter
- **Bold Accents:** Violent red (#E10600) used sparingly for CTAs and important elements
- **Typography:** Khand for headings (bold, uppercase), Switzer for body text
- **Layout:** Max-width 960px centered, generous padding/margins

### Color Palette

- **White:** `#ffffff` - Background
- **Black:** `#000000` - Primary text
- **Violent Red:** `#E10600` - Accent color (CTAs, active states, links)

### Typography

**Fonts loaded from Fontshare:**
```html
<link href="https://api.fontshare.com/v2/css?f[]=switzer@400&f[]=khand@700&display=swap" rel="stylesheet">
```

- **Headings:** Khand (700 weight) - Uppercase, impactful
- **Body:** Switzer (400 weight) - Clean, readable

### Global Styles (`src/styles/globals.css`)

```css
@import url('https://api.fontshare.com/v2/css?f[]=switzer@400&f[]=khand@700&display=swap');

@tailwind base;
@tailwind components;
@tailwind utilities;

body {
  @apply bg-white text-black font-body antialiased;
}

a {
  @apply text-violentRed underline-offset-4 hover:underline;
}

button {
  @apply font-body;
}
```

**Key Points:**
- Imports Fontshare fonts
- Includes Tailwind directives
- Sets base body styles (white bg, black text, Switzer font)
- Styles links with red color and hover underline
- Ensures buttons use body font

---

## Components

### `BaseLayout.astro`

**Location:** `src/layouts/BaseLayout.astro`

**Purpose:** Main layout wrapper used by all pages. Handles HTML structure, SEO meta tags, and includes Header/Footer.

**Props:**
- `title: string` - Page title (used in `<title>` tag)
- `description: string` - Meta description (used in `<meta name="description">`)

**Structure:**
- HTML5 document structure
- SEO meta tags (charset, viewport, title, description)
- Favicon link (`/favicon.svg`)
- Header component at top
- Main content area with max-width container and padding
- Footer component at bottom
- Flexbox layout ensures footer stays at bottom

**Usage:**
```astro
---
import BaseLayout from '../layouts/BaseLayout.astro';
---

<BaseLayout title="Page Title" description="Page description">
  <!-- Page content here -->
</BaseLayout>
```

### `Header.astro`

**Location:** `src/components/Header.astro`

**Purpose:** Site navigation header with logo and menu links.

**Features:**
- Site title/logo: "Pete McPherson" (links to home)
- Navigation menu: Home, About, Projects
- Active page highlighting (red text + red underline bar)
- Responsive design (smaller text on mobile)
- Sticky header with subtle backdrop blur

**Active State Logic:**
- Home (`/`): Active only when pathname is exactly `/`
- Other pages: Active when pathname starts with the href (e.g., `/about` or `/about/anything`)

**Styling:**
- Uses `font-heading` (Khand) for logo
- Uses `font-body` (Switzer) for nav links
- Active link: `text-violentRed` with red underline bar
- Inactive link: `text-black`

### `Footer.astro`

**Location:** `src/components/Footer.astro`

**Purpose:** Simple footer with copyright information.

**Features:**
- Dynamic year calculation (`new Date().getFullYear()`)
- Centered text: "© {year} Pete McPherson. All rights reserved."
- Minimal styling matching site aesthetic

### `NewsletterForm.astro`

**Location:** `src/components/NewsletterForm.astro`

**Purpose:** Email capture form component for newsletter signups.

**Structure:**
- Semantic `<section>` with `aria-labelledby` for accessibility
- Heading: "Join the Newsletter"
- Description text explaining the newsletter
- Email input field (`type="email"`, `required`)
- Submit button: "Join Newsletter" (bold red CTA styling)
- Note: Currently frontend-only (no backend integration)

**Styling:**
- Black background section (`bg-black`)
- White text (`text-white`)
- Red CTA button (`bg-violentRed`, white text, hover effects)
- Responsive padding and spacing

**Usage:**
```astro
---
import NewsletterForm from '../components/NewsletterForm.astro';
---

<NewsletterForm />
```

**Future Enhancement:**
- Connect to email service (e.g., Mailchimp, ConvertKit, or custom API)
- Add form validation and success/error states
- Implement loading states during submission

### `ProjectCard.astro`

**Location:** `src/components/ProjectCard.astro`

**Purpose:** Reusable card component for displaying project previews.

**Props:**
- `title: string` - Project title (required)
- `description: string` - Project description (required)
- `role?: string` - Optional role/tag (e.g., "Founder", "Designer")

**Structure:**
- Card container with border and hover effects
- Optional role badge (if `role` prop provided)
- Project title (Khand font, uppercase)
- Project description (Switzer font)

**Styling:**
- Border: `border border-black/10`
- Hover: Border color changes to `border-violentRed`
- Responsive padding
- Clean typography hierarchy

**Usage:**
```astro
---
import ProjectCard from '../components/ProjectCard.astro';
---

<ProjectCard 
  title="Project Name" 
  description="Project description here..."
  role="Founder"
/>
```

---

## Pages

### Home Page (`index.astro`)

**Route:** `/`

**Purpose:** Landing page with hero section and primary newsletter CTA.

**Structure:**

1. **Hero Section:**
   - Small "PLACEHOLDER INTRO" label
   - Large heading introducing Pete (placeholder text)
   - Supporting paragraph describing Pete's focus (placeholder)
   - **Primary CTA:** NewsletterForm component embedded directly

2. **Secondary Section:**
   - Heading: "Learn More"
   - Paragraph with brief intro (placeholder)
   - Button linking to `/projects` page (outlined style, uppercase)

**SEO:**
- Title: "Pete McPherson | Portfolio"
- Description: "Portfolio website of Pete McPherson. Learn about my background, projects, and join my weekly newsletter."

**Key Features:**
- Newsletter form is the primary focus (hero section)
- Clear call-to-action to explore projects
- Generous white space for minimal aesthetic

### About Page (`about.astro`)

**Route:** `/about`

**Purpose:** Tell Pete's story, background, and current work.

**Structure:**

1. **Intro Section:**
   - Heading: "About Pete"
   - Overview paragraph (placeholder)

2. **Background Section:**
   - Heading: "Background & Story"
   - Multiple paragraphs with narrative content (placeholders)

3. **Current Work Section:**
   - Heading: "What Pete is Working on Now"
   - Paragraphs describing current projects/focus (placeholders)

4. **Newsletter Section:**
   - Heading: "Stay in the Loop"
   - Invitation text
   - NewsletterForm component

**SEO:**
- Title: "About Pete McPherson"
- Description: "Learn about Pete McPherson's background, story, and current projects."

**Key Features:**
- Structured sections for easy content replacement
- Newsletter signup near bottom (secondary CTA)
- Narrative-style placeholder content

### Projects Page (`projects.astro`)

**Route:** `/projects`

**Purpose:** Showcase Pete's projects in a grid layout.

**Structure:**

1. **Page Header:**
   - Heading: "Projects"
   - Brief intro paragraph (placeholder)

2. **Projects Grid:**
   - Responsive grid (1 column mobile, 2 columns desktop)
   - Uses ProjectCard components
   - Currently displays 3 placeholder projects

3. **Newsletter Section:**
   - Heading: "Follow Future Projects"
   - Text tying projects to newsletter
   - NewsletterForm component

**Projects Data:**
Currently defined inline as an array:
```javascript
const projects = [
  {
    title: "Project One",
    role: "Founder",
    description: "Placeholder description for project one..."
  },
  // ... more projects
];
```

**SEO:**
- Title: "Projects | Pete McPherson"
- Description: "Explore Pete McPherson's projects and work."

**Key Features:**
- Responsive grid layout
- Clean card-based design
- Newsletter signup at bottom

**Future Enhancement:**
- Move projects to a separate data file or CMS
- Add project detail pages
- Include project images
- Add filtering/categorization

---

## SEO & Meta Tags

### Per-Page SEO

Each page uses `BaseLayout` with custom `title` and `description` props:

- **Home:** "Pete McPherson | Portfolio" + description
- **About:** "About Pete McPherson" + description
- **Projects:** "Projects | Pete McPherson" + description

### Sitemap

- **Plugin:** `@astrojs/sitemap` integrated in `astro.config.mjs`
- **Generation:** Automatic during build process
- **Output:** `dist/sitemap-index.xml` and `dist/sitemap-0.xml`
- **Requirement:** `site` URL in `astro.config.mjs` must be set to production domain

### Robots.txt

**Location:** `public/robots.txt`

**Content:**
```
User-agent: *
Allow: /

Sitemap: https://example.com/sitemap-index.xml
```

**⚠️ Important:** Update the Sitemap URL to match your production domain before deployment.

### Favicon

**Location:** `public/favicon.svg`

- Minimal placeholder icon
- White background
- Black circle with red "PM" monogram (#E10600)
- SVG format for scalability

**Future Enhancement:** Replace with Pete's actual logo/branding

---

## Development Workflow

### Initial Setup

1. **Install Dependencies:**
   ```bash
   npm install
   ```

2. **Start Development Server:**
   ```bash
   npm run dev
   ```
   - Server typically runs on `http://localhost:4321`
   - Hot module replacement enabled
   - Auto-reloads on file changes

3. **Build for Production:**
   ```bash
   npm run build
   ```
   - Outputs static files to `dist/`
   - Optimizes assets
   - Generates sitemap

4. **Preview Production Build:**
   ```bash
   npm run preview
   ```
   - Serves `dist/` folder locally
   - Useful for testing production build before deployment

### File Organization

- **Pages:** `src/pages/` - File-based routing (Astro convention)
- **Components:** `src/components/` - Reusable Astro components
- **Layouts:** `src/layouts/` - Page layout wrappers
- **Styles:** `src/styles/` - Global CSS and Tailwind imports
- **Static Assets:** `public/` - Files served as-is (favicon, robots.txt)

### Adding New Pages

1. Create new `.astro` file in `src/pages/`
2. Use `BaseLayout` wrapper
3. Add navigation link in `Header.astro` if needed
4. Update sitemap will be automatic

### Adding New Components

1. Create new `.astro` file in `src/components/`
2. Export component (default export)
3. Import and use in pages/layouts

### Styling Guidelines

- **Use Tailwind utilities:** Prefer Tailwind classes over custom CSS
- **Custom colors:** Use `violentRed` for accents (defined in Tailwind config)
- **Typography:** Use `font-heading` for headings, `font-body` for text
- **Spacing:** Use Tailwind spacing scale (generous padding/margins)
- **Responsive:** Use Tailwind breakpoints (`sm:`, `lg:`, etc.)

---

## Deployment

### Cloudflare Pages Setup

**Build Configuration:**
- **Build Command:** `npm run build`
- **Build Output Directory:** `dist`
- **Node Version:** 18.x or 20.x (recommended)

**Steps:**

1. **Connect Repository:**
   - Push code to GitHub/GitLab/Bitbucket
   - Connect repository to Cloudflare Pages

2. **Configure Build Settings:**
   - Framework preset: Astro (or "None")
   - Build command: `npm run build`
   - Output directory: `dist`
   - Node version: 18 or 20

3. **Update Site URL:**
   - Before deployment, update `site` in `astro.config.mjs`:
     ```javascript
     site: 'https://yourdomain.com'
     ```
   - Update `robots.txt` sitemap URL to match

4. **Deploy:**
   - Cloudflare Pages will automatically build and deploy
   - Future commits trigger automatic deployments

**Environment Variables:**
- Currently none required
- Future: Add if connecting newsletter form to email service

### Pre-Deployment Checklist

- [ ] Update `site` URL in `astro.config.mjs` to production domain
- [ ] Update `robots.txt` sitemap URL to production domain
- [ ] Replace placeholder content with actual content
- [ ] Replace placeholder favicon with actual branding
- [ ] Test all pages locally (`npm run build && npm run preview`)
- [ ] Verify newsletter form styling (backend integration can be added later)
- [ ] Check mobile responsiveness
- [ ] Verify SEO meta tags on all pages

---

## Content Management

### Placeholder Content Strategy

All pages currently use placeholder content clearly marked for replacement:

- **Home Page:** Hero heading, tagline, intro text
- **About Page:** Background story, current work descriptions
- **Projects Page:** Project titles, descriptions, roles

### Replacing Placeholders

**Recommended Approach:**
1. Replace text in page files (`src/pages/*.astro`)
2. Update project data in `projects.astro` array
3. Keep same structure and styling
4. Maintain newsletter CTAs in prominent positions

### Future Content Options

- **Markdown Files:** Convert pages to `.md` files with frontmatter
- **CMS Integration:** Connect to headless CMS (Contentful, Sanity, etc.)
- **JSON Data:** Move projects to `src/data/projects.json`
- **MDX:** Use MDX for richer content with components

---

## Performance Considerations

### Astro Benefits

- **Zero JS by Default:** Astro ships HTML/CSS only, no JavaScript unless needed
- **Static Generation:** All pages pre-rendered at build time
- **Optimized Assets:** Automatic image optimization (if using Astro Image component)
- **Code Splitting:** Automatic code splitting per page

### Current Optimizations

- Minimal JavaScript (none shipped currently)
- Tailwind CSS purges unused styles automatically
- Fonts loaded from Fontshare CDN (fast, cached)
- Static HTML output (fast initial load)

### Future Optimizations

- Add Astro Image component for optimized images
- Implement lazy loading for project images
- Add service worker for offline support (if needed)
- Consider font subsetting if custom fonts added

---

## Accessibility

### Current Features

- Semantic HTML (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`)
- ARIA labels on newsletter form (`aria-labelledby`)
- Proper heading hierarchy
- Form labels and required fields
- Keyboard navigation support (native HTML elements)

### Future Enhancements

- Add skip-to-content link
- Ensure all images have alt text (when images added)
- Test with screen readers
- Add focus visible styles for keyboard navigation
- Ensure color contrast meets WCAG AA standards

---

## Browser Support

- **Modern Browsers:** Chrome, Firefox, Safari, Edge (latest versions)
- **CSS Features:** Uses modern CSS (Tailwind utilities)
- **JavaScript:** None shipped (pure HTML/CSS)
- **Fallbacks:** System fonts used as fallback for web fonts

---

## Troubleshooting

### Common Issues

**Build Fails:**
- Check Node version (18.x or 20.x recommended)
- Run `npm install` to ensure dependencies installed
- Check for syntax errors in `.astro` files

**Styles Not Loading:**
- Verify `globals.css` is imported in `BaseLayout.astro`
- Check Tailwind config content paths include your files
- Ensure PostCSS is configured correctly

**Sitemap Not Generating:**
- Verify `site` URL is set in `astro.config.mjs`
- Check `@astrojs/sitemap` is in dependencies
- Ensure integration is added to `astro.config.mjs`

**Fonts Not Loading:**
- Check internet connection (Fontshare CDN)
- Verify font link in `globals.css` is correct
- Check browser console for CORS/loading errors

---

## Future Enhancements

### High Priority

- [ ] Connect newsletter form to email service (Mailchimp, ConvertKit, etc.)
- [ ] Replace all placeholder content with actual content
- [ ] Add project images and detail pages
- [ ] Replace placeholder favicon with actual branding

### Medium Priority

- [ ] Add blog section (if needed)
- [ ] Implement contact form
- [ ] Add social media links
- [ ] Create project detail pages with full descriptions
- [ ] Add analytics (Google Analytics, Plausible, etc.)

### Low Priority

- [ ] Add dark mode toggle
- [ ] Implement search functionality
- [ ] Add RSS feed
- [ ] Create admin panel for content management
- [ ] Add internationalization (i18n) support

---

## Resources & References

- **Astro Documentation:** https://docs.astro.build
- **Tailwind CSS Documentation:** https://tailwindcss.com/docs
- **Fontshare:** https://www.fontshare.com
- **Cloudflare Pages:** https://pages.cloudflare.com
- **Astro Sitemap Plugin:** https://docs.astro.build/en/guides/integrations-guide/sitemap/

---

## Notes for AI Agents

When working on this project:

1. **Maintain Design System:** Always use the defined color palette (white, black, violentRed) and typography (Khand for headings, Switzer for body)

2. **Keep It Minimal:** Preserve white space and avoid clutter. The aesthetic is clean and bold.

3. **Newsletter Priority:** Newsletter signup should be prominent on every page (primary CTA on home, secondary on other pages)

4. **Zero JS Philosophy:** Prefer Astro's static generation. Only add JavaScript if absolutely necessary.

5. **Mobile First:** Ensure all components and pages are responsive and work well on mobile devices.

6. **Placeholder Content:** When adding new sections, use clear placeholder text that's easy to identify and replace.

7. **Component Reusability:** Use existing components (NewsletterForm, ProjectCard) rather than duplicating code.

8. **SEO Awareness:** Always include proper title and description props when using BaseLayout.

---

**Last Updated:** Generated during initial project setup
**Project Version:** 1.0.0
**Astro Version:** 5.16.6

