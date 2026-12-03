# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

The Flylogs customer manual (FCOM), published at `docs.flylogs.com`.

## Flylogs workspace

This repo is one of four sibling repos, checked out side by side (`../flylogs`, `../neo`, `../front`, `../docs`; remotes `github.com/flylogs/<name>`). Each has its own CLAUDE.md.

| Repo | What | Stack |
|---|---|---|
| `flylogs` | The API, `https://fmc.flylogs.com/v1/`. Backend for NEO, the native apps, `flk_` API keys and the website's forms | CakePHP 5.4, PHP 8.4 in production (8.5 locally), MariaDB + Galera |
| `neo` | The product UI: web SPA, PWA and Capacitor iOS/Android apps. No backend of its own | React 19, Vite, Bun, Capacitor |
| `front` | Marketing website, `www.flylogs.com` | React, Vite, Hono, Tailwind, Bun |
| `docs` | Customer manual (FCOM), `docs.flylogs.com` | GitBook markdown, Astro Starlight |

How they depend on each other:

- The API's URLs and JSON shapes are a contract with NEO, native apps already installed on phones, third-party `flk_` integrations and `front` (news, contact form, signup airport search). Change a response only in a backward-compatible way.
- `flylogs/tests/fixtures/neo_endpoints.json` lists every endpoint NEO calls. Regenerate it with `bun tools/export-api-endpoints.ts` in `neo`. `NeoEndpointsExistGuardTest` in `flylogs` fails when one of them no longer resolves to an action.
- NEO's in-app help reads the `docs` markdown raw from GitHub `master` (`DOCS_RAW_URL` in `neo/src/web/config/app.config.ts`). `front` shows the docs "What's new" RSS feed. Renaming or moving a docs page breaks both.
- A feature ships in this order: `flylogs` deploy (its `update.sh` applies the SQL migration, the ACOs and the grants before serving the new code), `neo` deploy, then the `docs` What's new entry and reference page.
- Development databases are copies of real customer data. Never use them for screenshots, docs, marketing or demos. Use the Flylogs company (`5eb83b98-16a8-4e19-aa62-603bb22030ad`) or a demo company (`DEMO Company`, `FLYDEMO`, `flylogs_test`), and create the records you need there. Before saving a screenshot, check the company name, logo and people's names in it.

Working rules, all four repos:

- Several Claude sessions and people work in the same checkouts at once, so a tree can hold someone else's uncommitted work. Never revert with `git checkout`, `git stash` or `git reset`. Commit only when asked, on the current branch (no side branches), and name your own paths in the commit command. Push only when asked.
- There is no V1 branch any more; `flylogs` works on `master`.
- Times are stored in UTC and shown in the company's timezone and date format. Durations are whole seconds, never decimal hours.
- Terms: FTL means Flight Time Limitations. A changed training course is a "revision", not a "version".
- AEAT/VeriFactu (Spanish tax e-invoicing) was removed on purpose. Never add it back.

## Commands

```bash
cd website
npm ci
npm run dev       # prepare.mjs, then astro dev
npm run build     # prepare.mjs, then astro build into website/dist
```

Pushes to `master` publish the site to GitHub Pages (`.github/workflows/pages.yml`).

## Structure

- The manual is markdown in **GitBook syntax** at the repo root, one folder per section (`flights/`, `schedules/`, `training-courses/`...). Keep the GitBook syntax (`{% hint %}`, `{% embed %}`): NEO's in-app help reads these files raw from GitHub.
- `SUMMARY.md` is the table of contents and the site sidebar. A page not listed there is not published.
- `API/` is the API documentation space (`gitbook-docs.yaml`).
- Screenshots and files go in `.gitbook/assets/`. The build makes WebP copies of them.
- `website/` builds `docs.flylogs.com` with Astro Starlight. `website/scripts/prepare.mjs` converts the root markdown into `website/src/content/docs/`, builds `src/sidebar.json` from `SUMMARY.md`, copies assets, and writes redirects from the old GitBook URLs (`/fcom/`, `/api-docs/`). Those outputs are generated and gitignored: edit the root markdown, not them.
- `prepare.mjs` publishes every `.md` file outside its `SKIP` set. Add any new non-manual file at the root (like this one) to `SKIP`.
- Each page's "Last updated" date comes from its last git commit, so the build needs full git history.

## Writing

- The readers are customers: school managers, pilots, instructors, dispatchers, mechanics. Write task by task, in plain words, with no internal code or table names, and never admit fault in the wording.
- Every docs change comes with screenshots. Take them in the Flylogs or a demo company only (see above).
- Each page says which roles and which plans can use the feature it describes.
- A docs task changes this repo only, not `neo`.
- Every customer-visible change gets an article in `whats-new/` and a link to the matching reference page. Add the entry at the top of the current month in `whats-new/README.md`, in the shape given in the comment at the top of that file. Also list the article in `SUMMARY.md` under "Latest updates". The site turns `whats-new/` into an RSS feed, which the marketing site reads.
- `superpowers/` holds internal plans and specs. It is not published.
