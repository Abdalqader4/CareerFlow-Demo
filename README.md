# CareerFlow — interactive portfolio demo

A recruitment workflow demonstration built with React and TypeScript, reusing the interface of my full-stack ASP.NET Core / SQL Server CareerFlow project.

**This public site is a simulation.** It has no backend, accounts, real vacancies, real CV uploads or server-side security guarantees. All companies, Candidates, documents and metrics are fictional. Changes stay in your browser; Reset Demo restores the sample data. No personal information is requested. The default GitHub Pages host may log visitor IPs under GitHub's privacy policy.

## Explore

- Browse and filter fictional published jobs; share a hash-route URL.
- Switch to Candidate and apply with a built-in fictional PDF.
- Switch to Employer and confirm a Kanban move by drag-and-drop or accessible Move to controls.
- Inspect the updated timeline and analytics; review rates with explicit denominators.
- Download a generated sample CV or Reset Demo. No file is uploaded.

**Interactive demo:** [Explore CareerFlow](https://abdalqader4.github.io/CareerFlow-Demo/). Deployment and public HTTPS checks are recorded by the owner before publication is reported as verified.

![Static portfolio landing page](docs/screenshots/static-landing.png)
![Simulated hiring analytics](docs/screenshots/static-analytics.png)

## Full-stack engineering behind the interface

The separate private project implements ASP.NET Core Identity, confirmed email, secure HttpOnly cookies, CSRF protection, SQL Server/EF Core migrations, employer ownership checks, private PDF storage, duplicate application constraints, optimistic concurrency, atomic status history and database-backed analytics. Its scanner adapter fails closed; real production engine/backup/Word verification remains documented separately. Those controls do not run on this static site. Source walkthroughs can be provided by the owner without exposing local data or credentials.

[Architecture and implemented ERD](docs/PORTFOLIO-ARCHITECTURE.md)

## Zero-cost hosting

Use a **public repository with GitHub Free**, the included github.io address and standard GitHub-hosted Linux runner. No paid plan, custom domain, server, database, subscription upgrade or trial is needed. The included workflow is manual-only and skips private repositories. Owner approval and Pages configuration are required before running it. Site size and bandwidth are subject to GitHub Pages limits; no paid fallback is configured.

The `site/` directory contains reviewed build artifacts only, without source maps, private backend source, certificates, databases or credentials. GitHub Pages publishes only `site/`. The private full-stack source remains in its original repository.

Eligibility and limits: [GitHub Pages on GitHub Free](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages), [usage limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits). Leave paid Actions usage disabled, use standard public-repository runners only and retain only the small one-day deployment artifact. No hosting trial or paid fallback is part of this project.
