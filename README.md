# Technical Design Authority submission prototype

A static prototype of a GOV.UK-style service for submitting proposals to a Technical Design Authority (TDA). It follows [GOV.UK Design System](https://design-system.service.gov.uk/) standards and uses [GOV.UK Frontend](https://frontend.design-system.service.gov.uk/) (GDS) for look and feel.

**This is a prototype only.** It does not use a backend or store any data. It is intended to show what an automated TDA submission service could look like.

## What’s in the prototype

- **Start page** (`/`) – Explains the service and has a “Start now” button.
- **First step** (`/submission/what-is-it-for.html`) – Form asking what the submission is for, project/service name, brief description, and your name or team.
- **Architectural alignment** (`/submission/architecture.html`) – RAG checklist (Green | Amber | Red) for each TDA architectural criterion, with links to [MoJ TDA Architectural Alignment](https://technical-guidance.service.justice.gov.uk/documentation/governance/tda-architectural-alignment.html).
- **Security alignment** (`/submission/security.html`) – RAG checklist (Green | Amber | Red) for each TDA security criterion, with links to [MoJ TDA Security Alignment](https://technical-guidance.service.justice.gov.uk/documentation/governance/tda-security-alignment.html).
- **Data alignment** (`/submission/data.html`) – RAG checklist (Green | Amber | Red) for each TDA data criterion, with links to [MoJ TDA Data Alignment](https://technical-guidance.service.justice.gov.uk/documentation/governance/tda-data-alignment.html).
- **Choose a slot** (`/submission/choose-date.html`) – Calendar picker for TDA slots (Wednesdays only). Green = available, red = full. User selects a preferred Wednesday date.
- **Confirmation** (`/submission/received.html`) – Message that the submission was received (no data is actually saved).

## Running the prototype locally

The site must be served over HTTP so that GOV.UK Frontend assets (fonts, etc.) load correctly. Do not rely on opening the HTML files directly from the file system.

1. From the project root:
   ```bash
   npm start
   ```
2. Open the URL shown (e.g. `http://localhost:3000`) in your browser.

Alternatively, use any static file server that serves the `public` directory as the document root.

## Deploying to Cloudflare Workers

The prototype can be hosted on [Cloudflare Workers](https://workers.cloudflare.com/) as a static site (assets only, no Worker script). You get a free `*.workers.dev` subdomain.

1. Install dependencies (includes Wrangler):
   ```bash
   npm install
   ```

2. Log in to Cloudflare (one-off):
   ```bash
   npx wrangler login
   ```

3. Deploy:
   ```bash
   npm run deploy
   ```

4. Wrangler will print your live URL (e.g. `https://tda-prototype.<your-subdomain>.workers.dev`).

**Optional:** To use a custom domain, add it in the [Cloudflare dashboard](https://dash.cloudflare.com/) under Workers & Pages → your worker → Settings → Domains & Routes, or configure it in `wrangler.toml` (see [Custom domains](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/)).

Configuration is in `wrangler.toml`: the `public` directory is published as static assets, with a GDS-style 404 page for missing routes.

## Project structure

```
public/
  index.html              # Start page
  submission/
    what-is-it-for.html   # First form step
    architecture.html     # Architectural alignment checklist
    security.html        # Security alignment checklist
    data.html            # Data alignment checklist
    choose-date.html     # Slot picker (Wednesdays, green/red)
    received.html        # Confirmation (no data stored)
  stylesheets/            # GOV.UK Frontend CSS, tda-rag.css (Green/Amber/Red), tda-calendar.css
  javascripts/           # GOV.UK Frontend JS
  assets/                # Fonts and images (favicon, etc.)
```

## GDS compliance

- Uses GOV.UK Frontend v4.6.0 (precompiled from the [official release](https://github.com/alphagov/govuk-frontend/releases)).
- Page template, header, footer, phase banner, and form components follow the [GOV.UK Design System](https://design-system.service.gov.uk/).
- Prototype banner makes it clear the service is not live and does not store data.

## Licence

Code in this repo is project-specific. GOV.UK Frontend is [licensed by the Crown](https://github.com/alphagov/govuk-frontend/blob/master/LICENCE).
