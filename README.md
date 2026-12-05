# Umais Ali Portfolio

A portfolio and services site for Umais Ali, an SEO Executive. It is built with Astro, Svelte 5, TypeScript, Tailwind CSS 4, and Motion, with a focus on fast delivery and search visibility.

The home page, service pages, project case studies, 404 page, and Open Graph image are generated at build time. The only on-demand server behavior is `POST /api/contact`.

## Features

- Responsive portfolio with work, services, about, testimonials, FAQ, and contact sections
- Pre-rendered service pages and project case studies with canonical metadata and structured data
- Progressive enhancement Svelte island for project dialogs and URL/history synchronization
- Contact validation, honeypot protection, origin checks, and per-IP rate limiting
- Contact email delivery through Resend, with optional published dashboard templates
- Generated Open Graph image using Satori and Resvg
- Security headers and Content Security Policy configured in `vercel.json`
- Theme persistence and page interactions handled by lightweight browser scripts
- Unit and endpoint tests with Node's test runner, plus Playwright end-to-end tests

## Tech Stack

- **Build & SSG:** Astro
- **Client Island:** Svelte 5
- **Interactions & Animation:** Motion
- **CSS & Style Compilation:** Tailwind CSS 4, `@tailwindcss/vite`
- **Language:** TypeScript
- **Email:** Resend
- **Hosting Adapter:** `@astrojs/vercel`

## Project Structure

```text
astro.config.ts                  Astro, Svelte, sitemap, and Vercel configuration
svelte.config.js                 Svelte compiler options
vercel.json                      Build settings, security headers, and cache policy
src/layouts/BaseLayout.astro     Shared document layout and metadata
src/components/layout/           Header, footer, logo, icon, and scroll controls
src/components/sections/         Home page sections
src/components/islands/          Svelte project dialog island
src/pages/index.astro            Portfolio landing page
src/pages/services/              Service index and generated service detail pages
src/pages/projects/[slug].astro  Generated project case studies
src/pages/api/contact.ts         On-demand contact form endpoint
src/pages/og-image.png.ts        Generated Open Graph image route
src/data/site.ts                 Site, navigation, and service content
src/data/projects.ts             Project case study content
src/lib/seo/                     Structured data helpers
src/scripts/                     Browser-side interactions and animations
tests/                           Unit, endpoint, and Playwright end-to-end tests
```

## Requirements

- Node.js 24.x (see `.nvmrc`)
- pnpm 12.26.0 (pinned in `package.json`)

## Local Setup

Install dependencies:

```bash
pnpm install
```

Create a local environment file:

```bash
cp .env.example .env
```

On Windows PowerShell, use `Copy-Item`:

```powershell
Copy-Item .env.example .env
```

Edit `.env` with the values you need for contact email to send.

## Environment Variables

Set these in the deployment environment to enable contact email delivery:

```env
RESEND_API_KEY=
CONTACT_TO=
```

Optional contact and rate-limit settings:

```env
CONTACT_FROM=
CONTACT_REPLY_TO=
CONTACT_TEMPLATE_ID=
CONTACT_RATE_WINDOW_MS=600000
CONTACT_RATE_MAX=5
```

The app defaults to development mode locally:

```env
NODE_ENV=development
```

Vercel sets `NODE_ENV` for deployed environments. Without `RESEND_API_KEY` or `CONTACT_TO`, contact submissions do not send email.

### Resend Template

When `CONTACT_TEMPLATE_ID` is set, the app sends through a published Resend dashboard template instead of the inline HTML/text fallback.

The template should expose these variables:

```text
name
email
message
subject
ip
userAgent
```

Notes:

- The template must be published, not left as a draft only.
- `subject` is supplied as a variable so the template can use it (`{{ subject }}`).
- `from` is also deferred to the template when one is configured. Set the From address in the Resend dashboard.
- Leave Reply-To empty in the dashboard template. After validation, the app sets `replyTo` from the submitter's address. Both are sanitized to strip stray newlines before sending.
- Resend caps template variable length at 2,000 characters.

## Local Development

Start the Astro dev server:

```bash
pnpm dev
```

Default URL: `http://localhost:4321`.

### Before You Push

Run the fast verification pipeline before pushing:

```bash
pnpm run verify:quick
```

Run the full pipeline (fast checks plus Playwright e2e) before a release:

```bash
pnpm run verify
```

If you want to inspect the production build locally first:

```bash
pnpm run build
pnpm run preview
```

`verify:quick` runs Biome linting, typecheck (`astro check`, which also runs `astro sync`, plus the test typecheck), unit and endpoint tests, and the Astro production build. `verify` runs `verify:quick`, installs the Playwright Chromium browser if needed, then runs the end-to-end suite.

### End-to-End Tests

Install the Playwright Chromium browser:

```bash
pnpm run test:e2e:install
```

Then run the browser tests:

```bash
pnpm run test:e2e
```

## Push and CI

1. **Pre-push hook:** `simple-git-hooks` checks lockfile consistency, then runs typecheck and unit/endpoint tests.
2. **GitHub Actions:** The `verify` workflow runs on pushes and pull requests to `main` with Node 24. The `verify` job installs dependencies and runs `pnpm run verify:quick`. A dependent `e2e` job installs Chromium and runs Playwright tests.

## Deployment

The site is deployed on Vercel using Astro's Vercel adapter. Vercel installs dependencies with the frozen pnpm lockfile and runs `pnpm run build`. The adapter serves the prerendered pages and runs the contact endpoint on demand. Security headers and cache policies are defined in `vercel.json`.

## Content Updates

Most copy and structured content lives in:

- `src/data/site.ts`: home page, navigation, and service content
- `src/data/projects.ts`: project case study content

After content or code changes, run `pnpm run verify:quick`. Run `pnpm run verify` when you also need to validate browser flows.

## Security Notes

- Security headers and Content Security Policy are configured in `vercel.json`.
- The contact endpoint is protected by a honeypot field (`website`), per-IP rate limiting, a stateless CSRF check on `Origin` and `Referer`, and server-side validation.
- User-supplied email content is escaped before going into the inline HTML fallback. Header values are stripped of CR/LF and length-capped.
- `sendContactEmail` skips delivery when `RESEND_API_KEY` or `CONTACT_TO` is unset.
- Contact and email tests stub the Resend fetch path, so the test suite does not send live email even when `.env` contains real Resend credentials.
