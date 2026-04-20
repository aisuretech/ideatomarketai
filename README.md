# AI Market Research Platform with Next.js, OpenAI, Auth0, and Neon

Idea To Market AI is a web app for founders, product teams, and consultants who need fast market research, competitor analysis, and customer segmentation before building.

Built with Next.js 16, React 19, TypeScript, OpenAI Structured Outputs, Auth0 authentication, and Neon Postgres, it generates preview and full market intelligence reports with PDF export.

## Live Demo
- Production: https://ideatomarketai.com

<!-- Use absolute production URLs for README images (https://...), not relative paths. -->
![Idea To Market AI homepage and report preview](https://ideatomarketai.com/og-image.png)

## Why This Project Is Discoverable on GitHub
- Uses clear, high-intent keywords: market research, competitor analysis, customer segmentation, and idea validation.
- Includes runnable local setup and deployment guidance for Next.js + Auth0 + Neon + OpenAI.
- Documents both learner-facing flows (free preview) and developer-facing architecture (API routes, schema validation, persistence).
- Maps educational resource modules to practical startup research questions users search for.

## Table of Contents
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Quick Start](#quick-start)
- [Project Structure](#project-structure)
- [Environment Variables](#environment-variables)
- [Architecture](#architecture)
- [Learning Modules](#learning-modules)
- [Deployment](#deployment)
- [SEO and Performance](#seo-and-performance)
- [Screenshots](#screenshots)
- [Use Cases](#use-cases)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [FAQ](#faq)
- [Suggested GitHub Topics](#suggested-github-topics)
- [Links](#links)
- [License](#license)

## Features

### For Learners
- Generate a free anonymous preview with market overview and competitor insights.
- Learn core research methods through SEO-focused resource modules.
- Compare practical business idea examples across multiple industries.
- Upgrade from preview to full report with customer segments and strategic opportunities.

### For Developers
- Next.js App Router codebase with public pages, authenticated dashboard flows, and API routes.
- Typed request/response validation using Zod schemas and OpenAI structured parsing.
- Auth0 session-based authentication and middleware-protected private routes.
- Neon Postgres persistence for analyses, rate limiting, and report retrieval.

## Tech Stack
- Frontend: Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4
- Runtime/Platform: Node.js runtime on Vercel serverless functions
- Analytics and Monitoring: Vercel deployment/runtime logs, OpenAI usage dashboard, Neon query monitoring
- Testing: ESLint checks and manual flow validation (no dedicated automated test suite yet)
- PWA: Web app manifest, maskable icons, and metadata-based installable configuration

## Quick Start

### Prerequisites
- Node.js 20+ and npm
- OpenAI, Auth0, and Neon credentials for required environment variables

### Install and Run
```bash
npm install
npm run dev
```

Open http://localhost:3000

### Build and Validate
```bash
npm run lint
npm run build
npm run start
```

## Project Structure
```text
.
├── docs/
├── migrations/
│   ├── 001_init.sql
│   └── 002_add_examples.sql
├── public/
├── src/
│   ├── app/
│   │   ├── (public)/
│   │   ├── (auth)/
│   │   └── api/
│   ├── components/
│   └── lib/
│       ├── ai/
│       └── sql/
├── DEPLOYMENT.md
├── VERCEL_DEPLOYMENT.md
└── package.json
```

## Environment Variables
Create a .env file in the project root:

```env
OPENAI_API_KEY=sk-...
AUTH0_SECRET=replace-with-32-plus-char-secret
AUTH0_BASE_URL=http://localhost:3000
AUTH0_ISSUER_BASE_URL=https://your-tenant.auth0.com
AUTH0_CLIENT_ID=your-auth0-client-id
AUTH0_CLIENT_SECRET=your-auth0-client-secret
DATABASE_URL=postgresql://user:password@host/dbname?sslmode=require
NODE_ENV=development
RATE_LIMIT_ANONYMOUS=3
RATE_LIMIT_AUTHENTICATED=20
RATE_LIMIT_WINDOW_HOURS=1
MAX_PREVIEW_TOKENS=2000
MAX_FULL_TOKENS=4000
PREVIEW_MODEL=gpt-4o-mini
FULL_MODEL=gpt-4o
```

## Architecture
The application uses a two-phase report pipeline: anonymous preview generation first, then authenticated full report expansion, with both stages persisted in Postgres and exposed through typed API routes.

1. User submits business idea input from the homepage form.
2. Preview API validates input, applies guardrails/rate limits, and generates market overview plus competitors.
3. Preview output is stored in Neon and returned with an analysis ID.
4. Authenticated user triggers full report generation for that analysis ID.
5. Full report sections are generated, saved, and served via report/detail and PDF endpoints.

```text
Client (Next.js pages/components)
        |
        v
API Routes (preview/full/report/pdf/auth/examples)
        |
        v
AI Layer (OpenAI + Zod structured outputs)
        |
        v
Data Layer (Neon Postgres: market_analysis, rate_limits)
        |
        v
Output (Dashboard view + downloadable PDF)
```

## Learning Modules
- Why market research matters before product development.
- How to run market research step by step.
- How to define target customers and segment demand.
- How to size TAM/SAM/SOM and evaluate competition objectively.

## Deployment
Recommended deployment target: Vercel

```bash
npm run build
vercel --prod
```

Production URL:
- https://ideatomarketai.com

## SEO and Performance
- Metadata includes canonical base URL, Open Graph fields, Twitter Card fields, and keyword-rich descriptions.
- Dynamic XML sitemap generation covers public marketing and resource routes.
- robots.txt allows search indexing for public pages and blocks API/private paths.
- Structured data is embedded for organization details and FAQ/resource discoverability.
- Public content architecture includes long-tail educational routes for startup research queries.
- Serverless runtime and incremental page structure keep first-load and navigation responsive.

## Screenshots
<!-- Use absolute production URLs for all screenshot images (https://...), not ./assets paths. -->

| Feature | Preview |
|--------|--------|
| Homepage and idea intake flow | ![](https://ideatomarketai.com/doing-analysis.jpg) |
| Research education and content experience | ![](https://ideatomarketai.com/doing-research.jpg) |

## Use Cases
- Validate a startup concept before investing in development.
- Build competitive landscape summaries for investor or leadership updates.
- Prepare customer segment hypotheses for product discovery interviews.
- Export strategic market opportunity reports to PDF for stakeholder sharing.

## Roadmap
- [ ] Add usage analytics dashboard for report generation trends and conversion.
- [ ] Add automated test coverage for API route and schema contract validation.
- [ ] Add richer report customization controls (industry depth, region presets, output style).
- [ ] Add team collaboration features for shared projects and report history.

## Contributing
Contributions are welcome.

1. Fork the repository
2. Create a feature branch: git checkout -b feature/your-feature
3. Commit your changes
4. Push to your branch
5. Open a pull request

## FAQ

### Is this a market research tool for startup idea validation?
Yes. The project is designed to help founders and product teams test market demand, understand competitors, and identify customer segments before committing major build time.

### Can I use the app without creating an account?
Yes. Anonymous users can generate a preview report. Full report generation, dashboard access, and complete outputs require authentication.

### Does this repository include a complete backend API?
Yes, but it is scoped to this product workflow. It includes Next.js API routes for analysis generation, report retrieval, examples, and PDF generation rather than a generic standalone REST platform.

### What is required to run this project locally?
You need Node.js, npm install, and valid OpenAI/Auth0/Neon environment variables. After that, run npm run dev and open http://localhost:3000.

## Suggested GitHub Topics
Add these in repository settings for discoverability:
- market-research
- startup-validation
- competitor-analysis
- customer-segmentation
- nextjs
- openai
- auth0
- neon-postgres

## Links
- GitHub Organization: https://github.com/aisuretech/
- Website: https://ideatomarketai.com
- Contact: info@AISureTech.com

## License
MIT
