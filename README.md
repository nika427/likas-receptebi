# Likás Receptebi

**A Georgian recipe & kitchen shop platform — traditional recipes, step-by-step instructions, and the tools to cook them.**

[![Live site](https://img.shields.io/badge/live-www.likasreceptebi.ge-556B2F?style=flat-square)](https://www.likasreceptebi.ge)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev)
[![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-8-512BD4?style=flat-square&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://neon.tech)

![Likás Receptebi home page](screenshots/home-desktop.webp)

> **Showcase repository.** This repo is a case study of the project — the production source code is private. Everything here is documentation and screenshots.

**Live site:** [www.likasreceptebi.ge](https://www.likasreceptebi.ge)

---

## Built by

**[@nika427](https://github.com/nika427)** — I designed and built the product end to end: product design, frontend architecture, backend API, database, payment integrations, SEO infrastructure and deployment.

---

## At a glance

- A **production full-stack platform** combining a Georgian recipe library with a kitchen equipment shop — not a demo or a template.
- **React 19 + Vite 6** single-page app with route-level code splitting, served alongside an **ASP.NET Core 8** API and **PostgreSQL** database.
- **Real commerce**: cart, server-priced checkout, orders and payment gateway integrations with server-side callback verification.
- **SEO built for a content business**: server-rendered HTML shells with structured data, a build-time prerender pipeline, dynamic sitemaps, internal-link graph and automatic Google indexing notifications.
- **Admin CMS**: rich-text recipe editor, image upload pipeline, role-based access and per-page SEO controls.
- **Security-minded backend**: JWT auth with live role checks, Google Sign-In verification, login rate limiting, HTML sanitization and race-free view tracking.

---

## The product

Home cooks in Georgia look for traditional recipes in Georgian — but most recipe content online is scattered across social posts, badly formatted, or missing real measurements and techniques. Likás Receptebi brings that into one calm, fast place:

- **A trusted recipe library** in Georgian, with structured ingredients, step-by-step instructions, difficulty, prep time and servings.
- **A small kitchen shop** for the equipment used in those recipes — so a reader looking for a mixer or a blender can buy one without leaving the site.
- **A platform the owner can actually run** — recipes, photos, SEO metadata and products are managed from an admin panel, not hard-coded in the frontend.

The whole experience is intentionally quiet and editorial: warm paper tones, serif headings, generous photography and zero clutter.

---

## Features

### Recipes for readers

- **Catalogue with real filtering** — category sidebar with live counts, difficulty, prep time, sorting (newest, name A–Z, name Z–A), grid/list view, adjustable page size (6/12/24/48) and full pagination.
- **Recipe detail pages** with an image carousel, ingredients, rich step-by-step instructions, metadata chips (category, time, servings, difficulty), view count, likes and bookmarks.
- **Smart description preview** — long descriptions collapse to fit next to the recipe photo with a "მეტის ნახვა" (show more) toggle, and the preview always ends on a complete text line.
- **Related recipes, comments and embedded video recipes** to keep people exploring and cooking.
- **Search** across recipes and products from the header.
- **Favorites and profile** — signed-in users can save recipes and products to their collection and manage their account.
- **Fully responsive** — desktop, tablet and mobile layouts with a dedicated mobile navigation.

### Shop & orders

- Product catalogue with category and brand filters.
- Product detail pages with product imagery and information.
- Cart, checkout form and payment result handling.
- Quick add-to-cart and persistent cart for signed-in users.
- Order history for customers and order management for admins.

### Admin & content management

- Protected admin panel for managing recipes, products, orders, users, media and SEO fields.
- **Rich-text recipe editor** (Tiptap) with headings, lists, links and inline images.
- **Image uploads** stored on Cloudinary with automatic format/quality optimization and responsive URL transformations.
- **SEO fields per recipe**: Meta Title, Meta Description and Focus Keyword, editable only by admins. Public pages fall back to the recipe title and short description when fields are empty; the focus keyword stays an internal admin tool and is never output in public HTML or structured data.
- Account system with JWT sessions, BCrypt password hashing and Google Sign-In.

### Discovery & performance

- **Prerendered public pages** — home, recipes, recipe details, shop, product pages and static pages are pre-rendered to static HTML for fast first paint and crawlable metadata.
- **Dynamic SEO tags** — page title and description come from admin-managed fields with sensible fallbacks.
- **Sitemap generation** for recipes and products as content changes.
- **Deep links** to `/recepti/:slug` and `/produqti/:slug` load the requested item immediately (including on refresh or direct share) and hydrate the full catalogue in the background.
- **Unique view counts** — views are recorded per viewer, so refreshing a page doesn't inflate a recipe's counter.

---

## Screenshots

### Recipe catalogue

Filters, category counts and sorting in a responsive grid.

![Recipes catalogue](screenshots/recipes-desktop.webp)

### Recipe detail

![Recipe detail](screenshots/recipe-detail-desktop.webp)

The collapsed description preview ends on a full text line — never slicing characters — with a "მეტის ნახვა" toggle to read the rest.

![Recipe description preview](screenshots/recipe-detail-description-desktop.webp)

### Kitchen shop

![Kitchen shop](screenshots/shop-desktop.webp)

### Mobile

<table>
  <tr>
    <td align="center"><img src="screenshots/home-mobile.webp" width="280" alt="Home on mobile"></td>
    <td align="center"><img src="screenshots/recipe-detail-mobile.webp" width="280" alt="Recipe detail on mobile"></td>
    <td align="center"><img src="screenshots/recipes-mobile.webp" width="280" alt="Recipes on mobile"></td>
  </tr>
  <tr>
    <td align="center">Home</td>
    <td align="center">Recipe detail</td>
    <td align="center">Recipes catalogue</td>
  </tr>
</table>

---

## Tech stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19, Vite 6, React Context, GSAP animations, Tiptap rich-text editor, custom CSS design system |
| **Backend** | ASP.NET Core 8 Web API, Entity Framework Core 8, JWT authentication, Google Sign-In, BCrypt, HtmlSanitizer |
| **Database** | PostgreSQL (Neon) |
| **Payments** | Bank of Georgia (BOG) and TBC Bank payment gateway APIs |
| **Media** | Cloudinary upload, transformation and delivery |
| **SEO** | Server-rendered route HTML, build-time prerender pipeline, structured data, dynamic sitemap, Google Indexing API |
| **Hosting** | Render (API + static frontend served together) |

### Architecture

```mermaid
flowchart LR
    U[Visitor<br/>desktop or mobile] --> F[React SPA<br/>+ server-rendered / prerendered HTML]
    F -->|JSON over HTTPS| A[ASP.NET Core 8 Web API]
    A --> D[(PostgreSQL<br/>Neon)]
    A --> C[Cloudinary<br/>image storage & delivery]
    A --> P[Payment gateways<br/>BOG / TBC]
    A --> G[Google Indexing API]
    ADM[Admin panel] --> F
```

- The ASP.NET Core backend serves both the API and the built frontend from the same origin, which keeps routing simple and avoids CORS in production.
- Public pages are pre-rendered at build time; the same React app boots over them and takes over for client-side navigation.
- Images are uploaded through the API and delivered as optimized, responsive URLs.
- Authentication uses JWT sessions; admin-only endpoints and fields are enforced server-side.

---

## Engineering highlights

The interesting work was not making a page look nice — it was making a content-heavy, transactional site behave reliably in production.

### 1. SEO infrastructure that makes a React SPA behave like a server-rendered content site

**The challenge:** recipe and product pages need to be discoverable and richly represented in search results, but the UI is a client-rendered React app. A bare `<div id="root"></div>` gives search engines almost nothing.

**What I built:**

- **Route-aware HTML rendering.** The backend serves fully-formed HTML for recipe, product and catalogue routes — with page-specific `<title>`, meta description, canonical URL, Open Graph/Twitter tags and `Recipe` / `Product` JSON-LD structured data (ingredients, instructions, prep time, yield, price).
- **Build-time prerender pipeline.** A custom Node script runs after `vite build`: it fetches all recipes and products from the API (with retries and backoff), injects per-page metadata and JSON-LD into the Vite template, and writes static HTML files for every route.
- **A real crawl graph, not just a sitemap.** Each prerendered page includes a no-JavaScript content fallback with the recipe/product content and internal links to related items and the full recipe index — so crawlers can follow links between pages instead of hitting dead-end leaves.
- **Dynamic sitemap.** Generated at build time from the live API; utility routes (cart, checkout, login, profile) are marked `noindex` and excluded from the sitemap.
- **Legacy URL consolidation.** Old English routes (`/recipes`, `/recipe/:slug`, `/shop`, etc.) permanently redirect (301) to the canonical Georgian paths so search rankings aren't split between duplicate URLs.
- **Instant indexing notifications.** Creating or updating a recipe or product triggers the Google Indexing API in the background — fresh content is pushed to Google without waiting for a crawl.

**Why it matters:** the site gets both worlds — an interactive SPA for visitors and complete, structured, crawlable HTML for search engines.

### 2. End-to-end checkout with Georgian payment gateways

**The challenge:** taking real payments means trusting nothing from the client and handling redirects, asynchronous callbacks and failed payments cleanly.

**What I built:**

- **Server-side pricing.** Checkout reads the user's cart on the server and computes the total from current database prices — the client never sends the amount. Product names and unit prices are snapshotted into `OrderItem` rows so historical orders stay accurate even if prices change later.
- **Two payment providers.** Integrations for **Bank of Georgia (BOG)** and **TBC Bank** payment APIs: OAuth client-credential token exchange (with token caching), payment session creation with success/fail/callback URLs, and status polling.
- **Untrusted callbacks verified server-side.** Payment callbacks only act as a notification — the backend re-queries the gateway for the authoritative payment status before marking an order as paid.
- **Tamper-resistant order status links.** Anonymous order-status access uses a random 32-byte token whose SHA-256 hash is stored on the order and verified with a fixed-time comparison. Signed-in users are checked against the order owner.
- **Order lifecycle.** Pending → paid → completed transitions, customer order history, and an admin order-management view.

**Why it matters:** the full purchase flow — cart, order creation, gateway redirect, callback, confirmation — is handled safely on the server, which is where commerce logic belongs.

### 3. Race-free, per-viewer view counting in a single SQL statement

**The challenge:** a naive `ViewCount++` inflates numbers on refresh; a naive "check then insert" race lets two concurrent first visits both pass the check or lose an increment.

**What I built:** anonymous visitors get a stable random viewer ID; signed-in users are keyed by account. Recording a view is one PostgreSQL statement using a data-modifying CTE:

```sql
WITH inserted AS (
    INSERT INTO "RecipeViews" ("RecipeId", "ViewerKey")
    VALUES (@recipeId, @viewerKey)
    ON CONFLICT ("RecipeId", "ViewerKey") DO NOTHING
    RETURNING 1
)
UPDATE "Recipes"
SET "ViewCount" = "ViewCount" + 1
WHERE "Id" = @recipeId AND EXISTS (SELECT 1 FROM inserted)
```

`ON CONFLICT DO NOTHING` makes repeat views a no-op, and because the insert and conditional increment happen in the same statement, concurrent first visits can't lose a count.

**Why it matters:** accurate popularity data with no locks, no extra round-trips and no race conditions.

### 4. Admin CMS with rich content and a media pipeline

**The challenge:** a non-technical site owner needs to publish long-form recipes with photos and control search metadata, without being able to break the site or inject unsafe markup.

**What I built:**

- **Role-based admin panel** covering recipes, products, orders, users and SEO fields.
- **Tiptap rich-text editor** with a constrained toolbar (headings, lists, links, images) and structured metadata fields: category, difficulty, prep time, servings, equipment, short description, video.
- **Server-side sanitization** of rich HTML on every create/update with `HtmlSanitizer` — stored content is safe regardless of what the editor sends.
- **Image pipeline**: uploads go through the API to Cloudinary; a frontend helper rewrites delivery URLs with `f_auto,q_auto` and width/height transforms so cards and hero images load responsive, compressed formats automatically.
- **SEO fields per recipe** with admin-only focus keywords that are never rendered publicly; public metadata falls back to recipe title and short description.

**Why it matters:** content operations are fast for the editor and safe for the platform.

### 5. Authentication and authorization that stays correct as roles change

**The challenge:** JWT sessions are stateless by default, which makes role changes and account updates stale until the token expires.

**What I built:**

- **JWT authentication with live user checks.** On every authenticated request the API re-reads the user's current username and role from the database and builds the claims from that — so promoting, demoting or updating an account takes effect immediately without waiting for token expiry.
- **BCrypt password hashing** and Google Sign-In with server-side Google ID-token verification.
- **Rate-limited login, registration and Google sign-in** endpoints (fixed-window limiter keyed by IP) to slow credential stuffing.
- **Environment-only secrets.** JWT keys, database URLs and gateway credentials come from environment configuration; startup fails fast if the JWT key is missing or too short.

### 6. Build and deployment pipeline

**The challenge:** a multi-page SEO site and an API need to ship together without manual steps or stale content.

**What I built:**

- A chained build pipeline: `prebuild` generates the sitemap from the live API → `vite build` compiles the SPA → `postbuild` prerenders every content page and syncs `dist/` into the backend's `wwwroot/`.
- A single-origin deployment: ASP.NET Core serves the API and the built frontend together on Render, with a Dockerfile for reproducible builds.
- Deep-link hydration: direct requests to `/recepti/:slug` or `/produqti/:slug` load the requested item immediately and hydrate the rest of the catalogue in the background, so shared links feel instant.

### The last 5%: details that make it feel finished

- **Line-accurate description previews.** The collapsed recipe description measures real rendered line boxes with `Range.getClientRects()` and clips at the bottom of the last complete line (with headroom for Georgian descenders), re-measuring when images load, fonts swap or the layout resizes. Short descriptions aren't clamped and show no toggle.
- **Scroll behavior in a client-side app.** Route changes and recipe-catalogue pagination/filter changes reset scroll to the top before paint, so moving from a long page never drops you into the middle or bottom of the next one.
- **Georgian-first UX.** All public UI copy is Georgian, including transliterated slugs for URLs (`/recepti/mandarinis-keksi`), and the layout is tested down to small mobile widths.

---

## What I learned

- **Architecture is product.** SEO, payments, auth and content operations shaped the system far more than any UI component. Getting the boundaries right — API-owned pricing, server-owned metadata, database-enforced uniqueness — made everything else simpler.
- **SEO and SPA can cooperate.** A prerender pipeline plus route-aware HTML lets a React app deliver complete, structured pages to crawlers while keeping client-side navigation fast for people.
- **Data integrity belongs close to the data.** Moving unique view counting into one PostgreSQL statement removed an entire class of race conditions.
- **Owning the whole stack pays off.** Being able to move between SQL, ASP.NET Core, React and the build pipeline made it possible to solve problems properly end to end instead of patching symptoms on one layer.

## Possible next steps

- Automated end-to-end tests for the critical flows (catalogue → recipe → favorite → cart → checkout).
- A richer editorial experience: meal planning, shopping lists and seasonal collections.
- Additional language support while keeping Georgian as the primary experience.
- More detailed analytics for the site owner (popular searches, saved recipes, conversion).

---

## Repository note

This repository is a **portfolio showcase**: it contains only documentation and screenshots of the live product. The source code is kept private. All screenshots and content are © Likás Receptebi / Nika (@nika427). All rights reserved.
