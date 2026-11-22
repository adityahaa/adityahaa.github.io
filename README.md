# Aditya Hambire portfolio

An Astro and TypeScript personal website featuring projects, experience, certificates and a downloadable resume.

The website brings project explanations, background information and reviewed documents into one public reference. JSON content feeds Astro pages for the homepage, project case studies and resume, while ordinary CSS and progressive interactions provide the presentation.

Static generation and explicit asset allowlists support a reviewable publishing workflow. Shared layouts keep the pages consistent, and deployment-aware metadata connects canonical URLs and the sitemap to the public site. Source, assets and deployment configuration are distributed in the existing reviewed archive.

[Visit the website](https://adityahaa.github.io/) · [Run locally](#reproduce-locally) · [Source and architecture](#source-and-architecture) · [Deployment guide](docs/ARCHITECTURE.md) · [Recorded build checks](docs/VERIFICATION.md)



## Contents

[Source and architecture](#source-and-architecture) · [Reproduce locally](#reproduce-locally) · [Deployment and verification](#deployment-and-verification) · [Maintenance and limitations](#maintenance-and-limitations) · [Attribution](#attribution) · [How content becomes a static portfolio](#how-content-becomes-a-static-portfolio) · [Licensing](#licensing)

## Source and architecture

Reviewed source is stored in [aditya-hambire-portfolio-source.zip](aditya-hambire-portfolio-source.zip), under `portfolio/`. Content lives in `src/content/*.json`; Astro renders the homepage, project case studies, resume page, sitemap, and 404 page. `src/styles/global.css` supplies responsive styling. Project graphics are workflow illustrations, not screenshots or measured results.

The supplied code configures no visitor login, database, AI service, analytics, third-party fonts, or cookies. Public asset and build audits enforce explicit allowlists. Existing public resume/certificate derivatives remain unchanged.

## Reproduce locally

Use Node.js 24 and the declared pnpm 11.25.0 package manager. From PowerShell:

```powershell
git clone https://github.com/adityahaa/adityahaa.github.io.git
cd adityahaa.github.io
Expand-Archive aditya-hambire-portfolio-source.zip -DestinationPath source
cd source/portfolio
pnpm install --frozen-lockfile
pnpm run check
pnpm run build
pnpm run preview
```

Open the preview URL printed by Astro, normally http://127.0.0.1:4321/. `pnpm run dev` starts editable development. The source package declares Node >=22.22.0. Keep dependency and generated folders out of Git.

Public portfolio: [adityahaa.github.io](https://adityahaa.github.io/). The homepage returned HTTP 200 on 1 November 2026; this does not constitute a complete browser interaction test.

## Deployment and verification

The repository's manual GitHub Actions workflow checks the archive SHA-256, extracts it, builds/audits it, and deploys the static output through GitHub Pages. Pushing documentation does not trigger deployment. See [architecture and deployment notes](docs/ARCHITECTURE.md) for the current procedure and verification evidence; use these notes instead of the archived deployment document's obsolete repository-creation instructions.

## Maintenance and limitations

Edit the JSON content and source components in an extracted working copy. Preserve both file allowlists when adding assets. Repack the reviewed archive and update the workflow's expected SHA-256 together. Build success does not establish browser accessibility or verify every linked credential. This review does not alter the resume, certify personal claims, or introduce publication claims. Do not regenerate the supplied resume with the archive's older asset-generation script.

## Attribution

Portfolio content identifies Aditya Hambire. Git history records repository contributions. Third-party certificate issuers, project collaborators, and dependencies retain their respective attribution and rights; a displayed certificate does not imply employment or publication.

Current checks and unresolved prerequisites: [verification record](docs/VERIFICATION.md).

## How content becomes a static portfolio

The site brings project explanations, background information and reviewed documents into a navigable public reference. Its implementation keeps content editing in JSON and presentation in Astro components. That separation allows a project summary or certificate entry to change without introducing an application server.

```mermaid
flowchart LR
  A[JSON content] --> B[Astro layouts and pages]
  C[Approved public assets] --> B
  B --> D[Static HTML, CSS and JavaScript]
  D --> E[Build and asset audits]
  E --> F[GitHub Pages]
```

### Rendering and navigation

`src/pages/index.astro` builds the main page. `src/pages/projects/[slug].astro` renders project-specific routes from content slugs, and the resume page exposes the reviewed download. `Base.astro` supplies shared layout, while sitemap and robots endpoints generate deployment-aware metadata. `SITE_URL` supplies the production base used for canonical URLs and sitemap paths.

The certificate viewer has progressively enhanced interaction, and the hero treatment includes reduced-motion/static behavior. The public-file allowlist defines the exact assets allowed into a build. A separate source allowlist supports packaging the reviewable project archive. This creates an explicit boundary between editable source, approved public documents and generated output.

### Build outcome and maintenance

The recorded 1 November checks completed with zero Astro diagnostics across 16 files and generated 12 pages. The static audit inspected 46 output files. The public homepage also returned the expected portfolio title during that review. These dated results describe the archived source and the checks actually performed.

For maintenance, edit `src/content/` for text, `src/styles/global.css` for styling and the Astro components for interaction. Changes to public assets require corresponding allowlist entries. The deployment workflow validates the source ZIP checksum before extraction, so a reviewed source update and its checksum belong together.

```text
aditya-hambire-portfolio-source.zip
  portfolio/src/content/     profile, projects, homepage and certificates
  portfolio/src/components/  reusable presentation and viewers
  portfolio/src/layouts/     shared page layout
  portfolio/src/pages/       static routes and metadata endpoints
  portfolio/public/          approved downloadable/image assets
  portfolio/scripts/         build, asset audit and packaging helpers
.github/workflows/deploy.yml manual Pages deployment
docs/ARCHITECTURE.md          repository deployment details
```

## Licensing

A repository-wide software licence is not declared in this checkout. Existing contributor and third-party attribution remains applicable. Obtain the relevant rights-holder permission before reuse or redistribution beyond permissions already granted.
