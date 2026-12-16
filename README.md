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

**[@nika427](https://github.com/nika427)** — I designed and built the product end to end: interface design, frontend, backend API, database, SEO and deployment.

---

## The problem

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

### Admin & content management

- Protected admin panel for managing recipes, products, media and SEO fields.
- **Rich-text recipe editor** with headings, lists, links and inline images.
- **Image uploads** with automatic optimization and delivery.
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
| **Media** | Cloudinary upload, transformation and delivery |
| **SEO** | Custom prerender pipeline, dynamic metadata, sitemap generation |
| **Hosting** | Render (API + static frontend served together) |

### Architecture

```mermaid
flowchart LR
    U[Visitor<br/>desktop or mobile] --> F[React SPA<br/>+ prerendered public pages]
    F -->|JSON over HTTPS| A[ASP.NET Core 8 Web API]
    A --> D[(PostgreSQL<br/>Neon)]
    A --> C[Cloudinary<br/>image storage & delivery]
    ADM[Admin panel] --> F
```

- The ASP.NET Core backend serves both the API and the built frontend from the same origin, which keeps routing simple and avoids CORS in production.
- Public pages are pre-rendered at build time; the same React app boots over them and takes over for client-side navigation.
- Images are uploaded through the API and delivered as optimized, responsive URLs.
- Authentication uses JWT sessions; admin-only endpoints and fields are enforced server-side.

---

## Engineering notes

A few problems I enjoyed solving on this project.

### 1. A description preview that never cuts a line in half

**Problem:** the recipe description sits beside the image column and collapses to the image's height. Clipping at that pixel height sliced the last visible line through the middle of its glyphs.

**Approach:** instead of clamping to a fixed pixel value, the preview measures the actually rendered line boxes using `Range.getClientRects()` across every text node (plus embedded media). It keeps only lines whose bottom edge fits inside the carousel height, then sets the wrapper's `max-height` to the bottom of the last fully visible line — with 4px of headroom for Georgian descenders and a hard cap above the next hidden line. A `ResizeObserver` on the wrapper, content and carousel, plus `document.fonts.ready`, re-measures when images load, fonts swap or the layout changes. Short descriptions that already fit are not clamped and get no toggle at all.

**Result:** the preview always ends cleanly between lines, on every recipe and viewport, and the "მეტის ნახვა" button only appears when there is actually hidden content.

### 2. Predictable scroll position in a single-page app

**Problem:** because navigation is client-side, the window kept its previous scroll offset when moving between pages. Going from a long recipe to another page could drop you at the bottom. The same happened inside the recipe catalogue when changing page number or filters, since those update the URL in place without a route change.

**Approach:** a layout effect keyed on the current route resets the window to the top before paint and disables browser scroll restoration. The recipes page has its own layout effect keyed on page, page size, category, difficulty, prep time, sort and search query, so every new slice of results starts at the top.

**Result:** every page visit and every pagination/filter change lands at the top of the new view, regardless of where you came from.

### 3. Deep links that behave like real pages

**Problem:** users share links like `/recepti/namtskhvari-shu` or `/produqti/aerogrili-hausberg-hb-2343`. On a client-rendered SPA a cold load could land on an empty shell or fail to find the item before the catalogue was fetched.

**Approach:** the app parses the path, fetches the requested recipe or product directly from the API, renders it immediately, and then hydrates the full catalogue in the background. Public pages are also pre-rendered so crawlers get real HTML and metadata.

**Result:** refreshed, shared or searched links open the right item right away — and navigation afterwards is instant because the catalogue is already loaded.

### 4. Honest view counts

**Problem:** a simple counter increments on every page load, so a single person refreshing the page can inflate a recipe's popularity.

**Approach:** each browser gets a stable anonymous viewer key (or is tied to the signed-in account) and the backend records a view only once per viewer per recipe, storing the relationship in a `RecipeViews` table and keeping the displayed counter in sync.

**Result:** the "ნახვები" number reflects real reach, not reloads.

### 5. SEO metadata controlled by editors, not templates

**Problem:** the site owner needs to tune titles and descriptions for search without touching code — and without accidentally exposing internal targeting notes.

**Approach:** every recipe has admin-only Meta Title, Meta Description and Focus Keyword fields. The public page renders meta title and description with fallbacks to the recipe title and short description; the focus keyword is never emitted in public HTML or JSON-LD. The prerender pipeline bakes the metadata into each generated page and regenerates the sitemap.

**Result:** editors can optimize search snippets per recipe while public output stays clean and consistent.

---

## What I learned

- **Measure the browser, don't guess it.** Line clamping looked like a one-line CSS problem until real Georgian glyphs and changing image heights showed that only measured layout geometry is reliable. `Range.getClientRects()` plus observers made the preview robust.
- **SPA navigation is more than routes.** Scroll position, history state, query-string driven filters and deep links all need explicit handling to feel like a normal website.
- **SEO and SPA can cooperate.** Prerendering public routes with real metadata gives crawlers static HTML while keeping the interactive app for users.
- **Owning the whole stack pays off.** Being able to change the API, the database query, the React component and the build pipeline together made small UX details (like a clean description cut) solvable end to end.

## Possible next steps

- Automated end-to-end tests for the critical flows (catalogue → recipe → favorite → cart → checkout).
- A richer editorial experience: meal planning, shopping lists and seasonal collections.
- Additional language support while keeping Georgian as the primary experience.
- More detailed analytics for the site owner (popular searches, saved recipes, conversion).

---

## Repository note

This repository is a **portfolio showcase**: it contains only documentation and screenshots of the live product. The source code is kept private. All screenshots and content are © Likás Receptebi / Nika (@nika427). All rights reserved.
