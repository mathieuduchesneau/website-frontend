# Website frontend: design

- **Status:** proposal, for review
- **Scope:** the browser side of the website, and its contract with the backend ([website](https://github.com/mathieuduchesneau/website))

## 1. Summary

The website becomes two cooperating parts:

- **The backend** (FastAPI, Python) owns content and data. It resolves URLs, enforces access, reads each page's markdown and metadata, and fills an HTML template with them. It never converts markdown to HTML.
- **The frontend** (this repository: TypeScript, Preact, Vite) owns presentation. It provides that HTML template, the stylesheets and a small script that renders the markdown in the browser and adds the interactive features.

Every page is a real document with a clean URL. Each page response already contains the site's frame (header, navigation, language switch, footer), the page's metadata (for link previews and search engines) and its markdown (for the script, for clients that do not run JavaScript, and for agents). The article and the interactive features (comments, live updates, the writer mode, search) live in a client-side component mounted on the page: an "island".

## 2. Goals, non-goals and costs

### Goals

1. **No rendering on the server.** The backend passes markdown through; the browser renders it.
2. **Clean URLs.** A path to a page plus an optional `#fragment`. No query strings and no actions (such as `/edit`) in URLs.
3. **Real pages.** Every link is an ordinary page load. Back, forward, new tabs and bookmarks work natively.
4. **Previews and search.** Link previews (LinkedIn, Teams, Slack, Discord, Messages, ...) show a title, description and image. Search engines and AI assistants can read the article text.
5. **Small and fast.** Initial JavaScript stays within a size budget enforced in CI. Heavy features (the editor, math rendering) load only where they are used.
6. **Clear ownership.** The backend can change without touching presentation, and the frontend can change without touching the backend, within a versioned contract.

### Non-goals

- A single-page application with a client-side router.
- Server-side rendering of markdown, or a second markdown renderer in Python.
- Serving article text to model-training crawlers specifically. The target is people who look the author up through search engines and AI assistants.

### Accepted costs

- **Two release pipelines and a version pair** to manage, for a site with one author. This buys independent ownership of the two parts.
- **The article appears after the script runs.** The frame is in the HTML, but the article text is rendered by the island, which delays it slightly compared with server-rendered HTML (section 8.2).
- **Clients without JavaScript see the raw markdown** of the article, inside the normal frame. It is readable, and it is what such clients most likely want.

## 3. Architecture

### 3.1 Parts

| Part | Owner | Produces |
|---|---|---|
| Backend | website | Page responses (template + data), the JSON API, `sitemap.xml`, `robots.txt` |
| Frontend | website-frontend | The page template (`index.html`, Jinja), static files (JS, CSS, fonts, icons), the interface strings |
| Contents | website-contents | Markdown pages with front matter, media |

### 3.2 Deployment unit

The backend and the frontend ship as two images that run side by side in one deployment unit (a Kubernetes pod), as peers:

```
deployment unit "website"
├── init step: "template"   frontend image; copies index.html into a shared scratch volume, then exits
├── container: "backend"    backend image; reads the template from the shared volume
└── container: "frontend"   frontend image; a static file server (nginx, unprivileged) for /static/
```

- The init step runs to completion before both containers start, so the template is always present when the backend starts. The backend needs no retry logic.
- The scratch volume lives and dies with the unit. Every new unit starts with the template of the frontend image it runs.
- The backend serves no JavaScript or CSS. The reverse proxy sends `/static/` to the frontend container and everything else to the backend.
- The static file server does not serve `index.html` (the raw template). It sends the security headers of section 9.2 on every response, errors included, and never marks a `404` as immutable.

### 3.3 Releases and rollouts

Static file names are hashed, so a page always asks for the exact files of the build that produced it. Two situations could otherwise make a page ask for files that no longer exist:

- **During a rollout**, a page served by an old unit may fetch its files from a new unit.
- **After a release**, a browser revalidating a cached page could keep it if the server answered `304 Not Modified` for unchanged markdown.

Rules that close both:

1. **Each frontend image also contains the static files of the previous release.** The build copies them from the previous image. A page from release N−1 therefore finds its files on a unit running release N.
2. **The `ETag` of a page covers everything that shapes it**: the representation (HTML or markdown), the markdown, the template's hash and the backend version. A release changes every `ETag`, so browsers fetch the new page.
3. **Rollouts add the new unit before removing the old one**, and the new unit receives traffic only once ready (section 6.1).

### 3.4 Page request

```
browser ──GET /en/blog/post──▶ reverse proxy ──▶ backend
                                                 1. resolve path, check access
                                                 2. read markdown + front matter
                                                 3. render template with data
browser ◀──── HTML: frame, <head> metadata, <noscript> markdown ────┘
browser ──GET /static/index-3f9a2c.js (cached)──▶ frontend container
browser: island reads the markdown from <noscript>, renders the article into #app
```

## 4. URLs

| Pattern | Served by | Meaning |
|---|---|---|
| `/{lang}/{path}` | backend | A page. `{path}` maps to `{path}.md`, or to `{path}/index.md` for a section |
| `/{path}` (no language) | backend | `307` redirect to `/{lang}/{path}`, language chosen from `Accept-Language`, with `Vary: Accept-Language` |
| `/` | backend | Redirect to the home page in the negotiated language |
| `/static/…` | frontend | Build output: hashed, immutable files |
| `/assets/…` | backend (later: object storage) | Content media: images, PDFs |
| `/api/…` | backend | JSON API used by the island |
| `/sitemap.xml`, `/robots.txt` | backend | Generated |

- Languages: `en`, `fr`. A page and its translation share the same `{path}` under different languages (`/en/blog/post`, `/fr/blog/post`).
- Fragments (`#section`, later `#comment-42`) address parts of a page. Heading identifiers are generated by the renderer in the browser, so the island scrolls to the fragment after rendering.
- `/static/` is the frontend's prefix (Vite `base`), distinct from `/assets/`, which already serves content media.
- The site's absolute URLs (canonical, Open Graph, sitemap) are built from a configured origin, never from the request's `Host` or `X-Forwarded-*` headers. The backend trusts forwarded headers only from the reverse proxy.

## 5. The page response

### 5.1 Status codes

| Case | Status | Template data |
|---|---|---|
| Page found, access allowed | `200` | Full page |
| Path without language | `307` | n/a |
| Page missing, translation visible to this reader | `404` | `page.kind = "not_found"`, with a link to the translation |
| Page missing | `404` | `page.kind = "not_found"` |
| Private page, reader not authorised | `404` | Identical to a missing page |

- A private page is indistinguishable from a missing one: same status, same body, same headers, and the backend performs the same lookups on both paths. Its existence, title and description are not disclosed. The current backend answers `403` for non-public pages; that becomes `404`.
- The `404` responses render the same template, so they show the site's frame in the right language. They carry no page-specific `og:` metadata and carry `<meta name="robots" content="noindex">`.

### 5.2 Content negotiation

A request receives the raw markdown of the page instead of HTML, on the same URL, when its `Accept` header ranks `text/markdown` strictly higher than `text/html` (q-values honoured; `*/*` alone gives HTML):

```http
HTTP/1.1 200 OK
Content-Type: text/markdown; charset=utf-8
Vary: Accept
X-Robots-Tag: noindex
Link: <https://example.com/en/blog/post>; rel="canonical"
```

- A missing or unauthorised page returns `404` with a short plain-text body, whatever the representation.
- The HTML response also carries `Vary: Accept`. Each representation has its own `ETag`.
- Coding agents request markdown first. Browsers, and the chat assistants tested, request HTML.

### 5.3 Headers

| Response | `Cache-Control` | Other |
|---|---|---|
| Public page, `200` or `404` (HTML or markdown) | `no-cache`, revalidated with the `ETag` of section 3.3 | `Vary: Accept`, `Content-Language` |
| Page served to a signed-in user (later) | `private, no-store` | |
| `/static/…` | `public, max-age=31536000, immutable` | Served by the frontend container |
| Redirect without language | `no-cache` | `Vary: Accept-Language` |

All responses: `X-Content-Type-Options: nosniff` and the Content Security Policy of section 9.2.

## 6. The template contract

### 6.1 Mechanism

The frontend's `index.html` is a Jinja template. Vite builds it: it replaces the entry `<script type="module" src="/src/main.ts">` with the hashed script and appends the stylesheet and preload links before `</head>`, leaving the rest of the file untouched. The backend loads the built file from `WEBSITE_FRONTEND_DIR` with:

- `autoescape=True`: every `{{ value }}` is HTML-escaped (`&`, `<`, `>`, `"`, `'`);
- `undefined=StrictUndefined`: a missing variable is an error, not an empty string.

Rules for writing the template so that Vite leaves Jinja intact:

- `vite-ignore` on every `<link>` or `<meta>` whose URL is templated (Vite would otherwise try to resolve `{{ … }}` as an asset). Vite removes the attribute from the output.
- Always a space inside delimiters: `{% endif %}`, never `{%endif%}`, because Vite substitutes `%NAME%` patterns.
- No Jinja inside inline module scripts or `<style>` elements, which Vite bundles. Non-module scripts, such as JSON-LD, are left untouched.

**Contract version.** The template's first line declares the contract version it needs, `{# contract: 1.0 #}`. The contract has its own version number, separate from the two packages' versions (section 11). At startup the backend:

1. reads the declared version and refuses to start if the major differs from its own, or if the minor is greater than the one it supports;
2. compiles the template and renders it against a built-in context, so that a syntax error or a missing variable fails at startup, not on the first request.

A unit that fails either check never becomes ready, so a rollout stops and the previous version keeps serving.

The backend passes data only. All markup, including every `<meta>` tag and the site's frame, belongs to the template.

### 6.2 Context, contract version 1.0

- Every key is always present. Optional values are `None`, never absent, so that tests such as `{% if page.image %}` work under `StrictUndefined`.
- All URLs are absolute unless stated.
- All text is plain text; the template escapes it.

**`site`** (the same on every page)

| Variable | Type | Example |
|---|---|---|
| `site.origin` | string | `https://example.com` |
| `site.name` | string | `Mathieu Duchesneau` |
| `site.links` | list of `{name, url}` | External services shown in navigation |
| `site.backend_version` | string | `0.4.0` |

**`page`**

| Variable | Type | Notes |
|---|---|---|
| `page.kind` | `"page"` or `"not_found"` | |
| `page.lang` | `"en"` or `"fr"` | Also used for `<html lang>` and to pick interface strings |
| `page.path` | string | Path without language, e.g. `blog/post` |
| `page.url` | string | Canonical URL, e.g. `https://example.com/en/blog/post` |
| `page.default_url` | string | The URL without language (`https://example.com/blog/post`), used for `hreflang="x-default"`: it redirects by language |
| `page.alternates` | list of `{lang, url}` | Every language in which the page exists **and is visible to this reader**, itself included |
| `page.type` | string | From front matter (`blog`, ...); `website` when absent. The template maps it to `og:type` (`article` or `website`) |
| `page.title` | string | From front matter. For `not_found`, empty: the template uses its own text |
| `page.description` | string or `None` | From front matter; the template falls back to a site description |
| `page.image` | `{url, alt, width, height, type}` or `None` | From front matter; absolute URL |
| `page.published` | ISO 8601 string or `None` | From front matter |
| `page.updated` | ISO 8601 string or `None` | From front matter |
| `page.markdown` | string | The page body, without front matter. Empty for `not_found` |
| `page.translation_url` | string or `None` | For `not_found`: the page in the other language, if it exists **and is visible to this reader** |

Rules:

- The interface strings (navigation labels, the language switch, error page text) are not part of the context. They live in the frontend (section 8.5).
- Adding an optional variable is a minor change. Removing, renaming or changing the meaning of a variable is a major change.
- The frontend repository holds fixture contexts: one per `page.kind`, both languages, with and without optional values. CI renders the template against each fixture under `StrictUndefined`.

### 6.3 Front matter

Current fields are `type`, `scope` and `title`. Version 1.0 adds optional fields:

```yaml
---
scope: public
type: blog
title: Giving MLflow a guest user
description: How a read-only guest account lets visitors explore an MLflow server.
image: /assets/png/mlflow-guest-cover.png
image_alt: The experiments page, seen as the guest user
published: 2026-12-20
updated: 2026-12-22
---
```

The backend resolves `image` to an absolute URL and supplies its dimensions and type (read once from the file and cached).

### 6.4 Template sketch

```html
{# contract: 1.0 #}
{% set t = strings[page.lang] %}
<!DOCTYPE html>
<html lang="{{ page.lang }}">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  {% if page.kind == "page" %}
  <title>{{ page.title }} · {{ site.name }}</title>
  <meta name="description" content="{{ page.description or t.site_description }}">
  <link rel="canonical" href="{{ page.url }}" vite-ignore>
  {% for alt in page.alternates %}
  <link rel="alternate" hreflang="{{ alt.lang }}" href="{{ alt.url }}" vite-ignore>
  {% endfor %}
  <link rel="alternate" hreflang="x-default" href="{{ page.default_url }}" vite-ignore>
  <meta property="og:type" content="{{ 'article' if page.type == 'blog' else 'website' }}">
  <meta property="og:title" content="{{ page.title }}">
  <meta property="og:locale" content="{{ t.og_locale }}">
  {% if page.image %}
  <meta property="og:image" content="{{ page.image.url }}" vite-ignore>
  {% endif %}
  {# ... remaining Open Graph and Twitter tags ... #}
  {% if page.type == "blog" %}
  <script type="application/ld+json">{{ {
    "@context": "https://schema.org", "@type": "BlogPosting",
    "headline": page.title, "datePublished": page.published, "dateModified": page.updated,
    "image": page.image.url if page.image else none,
    "author": {"@type": "Person", "name": site.name, "url": site.origin},
    "mainEntityOfPage": page.url, "inLanguage": page.lang
  } | tojson }}</script>
  {% endif %}
  {% else %}
  <title>{{ t.not_found_title }} · {{ site.name }}</title>
  <meta name="robots" content="noindex">
  {% endif %}
  <script type="module" src="/src/main.ts"></script>
</head>
<body>
  <header>{# site name, navigation (site.links), language switch: real links #}</header>
  <main>
    {% if page.kind == "page" %}
    <div id="app"></div>
    <noscript id="page-markdown">{{ page.markdown }}</noscript>
    {% else %}
    <h1>{{ t.not_found_title }}</h1>
    {% if page.translation_url %}<p><a href="{{ page.translation_url }}">{{ t.read_in_other_language }}</a></p>{% endif %}
    {% endif %}
  </main>
  <footer>{# ... #}</footer>
</body>
</html>
```

`strings` is the interface string catalogue (section 8.5), compiled into the template at build time.

## 7. Markdown delivery

The page's markdown is embedded in a `<noscript>` element, HTML-escaped by autoescaping.

- **Browsers with JavaScript** never display `<noscript>` content. With scripting on, the HTML parser keeps its content as raw text, so entities such as `&lt;` stay literal. The island reads the text and decodes it with an inert parser (`new DOMParser().parseFromString(text, "text/html").documentElement.textContent`), never through `innerHTML` on a live element. It then renders the markdown and mounts the result in `#app`. No API call is needed to display a page.
- **Clients without JavaScript** display the markdown inside the normal frame. A stylesheet rule keeps its line breaks: `noscript#page-markdown { display: block; white-space: pre-wrap; }`.
- **Agents and crawlers that do not run JavaScript** read it as page content, along with the frame's real links. In a live test (December 2026), ChatGPT's fetcher read `<noscript>` content and did not run JavaScript, claude.ai's browser rendered the page like a human, and a coding agent requested `text/markdown` (section 5.2). The HTML specification defines `<noscript>` for exactly this case.
- `<noscript>` is ignored by assistive technology when scripting is on, so screen readers read the article once.

**When scripting is on but the island fails** (a blocked asset, a policy violation, a renderer error, a very old browser), `<noscript>` is not shown either. To avoid an empty page:

- the island wraps rendering in an error handler that shows the decoded markdown in a `<pre>` inside `#app` on failure;
- `#app` keeps a minimum height, and the frame is plain HTML, so the page is never blank;
- section 14 tests this case.

Alternatives considered and rejected: visually hidden (`sr-only`) containers, which make screen readers read the article twice and misuse that pattern; `<template>` and `<script type="application/json">`, which most text extractors ignore; an API call on load, which delays the content.

## 8. The frontend

### 8.1 Stack

- **Preact** with **@preact/signals**: about 10 KB gzipped together.
- **Vite** for building, TypeScript checked by `tsc`.
- **marked** for markdown, with extensions for the syntax the contents use today (section 8.3).
- **DOMPurify** for sanitising (section 9.3).
- No client-side router: pages are real documents.

### 8.2 Island lifecycle

1. Read and decode `#page-markdown` (section 7).
2. Render the article in a fixed order:
   1. **String transforms:** markdown to HTML with every marked extension, including heading identifiers.
   2. **Sanitise** the HTML (section 9.3).
   3. **Insert** it into `#app`.
   4. **DOM-only enhancements:** math rendered into placeholder elements, syntax highlighting if adopted.

   No string transform ever happens after sanitising.
3. On any failure, fall back to the decoded markdown (section 7).
4. Scroll to `location.hash`, if any, and move focus to the target.
5. Mount the interactive features that the page needs.

To limit the delay and layout shift before the article appears:

- the entry chunk stays small;
- `#app` has a minimum height;
- the frame and footer do not move when the article arrives.

Progressive enhancements, optional and harmless where unsupported:

- **Cross-document view transitions** (`@view-transition { navigation: auto; }`), checked so that they do not animate to an empty `#app`.
- **Speculation rules** to prefetch a page when a link is hovered, delivered by the `Speculation-Rules` response header rather than an inline script (section 9.2).

### 8.3 Markdown features

The contents currently rely on these renderer features, which the frontend must support before the switch:

| Feature | Plan |
|---|---|
| Tables, fenced code blocks, strikethrough | marked (GFM) |
| Heading identifiers for fragments | `marked-gfm-heading-id`, with a prefix so that no identifier collides with a `document` property (section 9.3) |
| Admonitions (`.. Note::`, `.. Tip:: Title`, `.. Attention::`, `.. Danger::`) | A marked extension, same syntax |
| Math (`latex`) | KaTeX, loaded only on pages that contain math, rendered into DOM nodes after sanitising |
| Raw HTML, and markdown inside HTML blocks | Allowed, then sanitised (section 9.3) |
| "Cuddled" lists (a list right after a paragraph) | Verify behaviour against current pages |
| Syntax highlighting | Optional; lazy-loaded if adopted |

A test corpus of the current pages, rendered by the old and the new renderer, is reviewed before the switch.

### 8.4 Interactive features (later)

Each lives inside the page's island and calls the API. None changes the URL.

- **Search:** an overlay; results come from `GET /api/search` (section 10).
- **Writer mode:** a toggle on the page. Collaborative editing on the markdown text (CodeMirror, Yjs), loaded only when the mode is entered.
- **Comments and live updates:** loaded after the article is displayed. A live connection (WebSocket) opens after the page has loaded and closes on `pagehide`, so that the browser's back/forward cache keeps working.

### 8.5 Interface strings

Interface strings (navigation labels, the language switch, error page text, the site description, the `og:locale` value) live in one catalogue in this repository, in English and French. The build compiles it into the template (the `strings` dictionary of section 6.4) and into the island. The backend's locale files retire.

### 8.6 Budget

CI fails when the initial JavaScript of a page exceeds **30 KB gzipped** (excluding lazily loaded features). The budget is revisited deliberately, never raised silently.

## 9. Security

### 9.1 Injection

- Template values are escaped by Jinja's autoescaping. JSON-LD is serialised with `|tojson`, which escapes `<`, `>`, `&` and `'`.
- The markdown inside `<noscript>` is escaped like any other value, so a `</noscript>` or `<script>` in an article stays text.
- The template never uses `|safe` on page data.

### 9.2 Content Security Policy

```
default-src 'self';
script-src 'self';
style-src-elem 'self';
style-src-attr 'unsafe-inline';
img-src 'self' data:;
font-src 'self';
connect-src 'self';
form-action 'self';
object-src 'none';
base-uri 'none';
frame-ancestors 'none'
```

- **Style attributes** (`style-src-attr 'unsafe-inline'`): KaTeX output and existing raw HTML in the contents use `style` attributes. Allowing them is low-risk (they cannot run script) and keeps stylesheets and `<style>` elements restricted to the site's own files.
- **Images:** the site and, once media move, the object storage origin. No arbitrary `https:` origins, so raw HTML cannot load third-party tracking images.
- **Fonts:** Vite's `assetsInlineLimit` is set to `0`, so no asset becomes a `data:` URL.
- **Speculation rules** come from a response header, so no inline-script exception is needed. JSON-LD and `<noscript>` are never executed.
- **Development:** the Vite development server needs a relaxed policy; it applies only there.
- **The frontend container** sends the same policy and headers on its responses.

### 9.3 Rendered HTML

The rendered markdown may contain raw HTML from the author, so it is sanitised in the browser with DOMPurify before insertion, with an explicit configuration:

- forbidden elements: `form`, `input`, `button`, `textarea`, `select`, `style`, `iframe`;
- heading identifiers prefixed by the renderer, because DOMPurify's default `SANITIZE_DOM` removes identifiers that collide with `document` properties (a heading called "Cookie" would lose its anchor);
- DOMPurify pinned and kept up to date, since its releases fix mutation-based bypasses.

Today the only authors are trusted, but collaborative editing will add others, and sanitising from the start avoids a later gap.

### 9.4 Private pages (later)

- Access control is enforced by the backend on every page and API request, with an OpenID Connect session.
- Private pages are never protected by a redirect to a sign-in page at the proxy, because link-preview fetchers and search engines would then index the sign-in page.
- Unauthorised requests receive the `404` page (section 5.1). The sign-in flow starts from an action in the island.
- Everything that lists pages applies the same visibility rule: `page.alternates`, `page.translation_url`, `sitemap.xml` and `/api/search`.
- **Known gap:** media under `/assets/` are public today, including those referenced by private pages. This lasts until media move to object storage (section 13).

## 10. API

Version 1 is small; it grows with the features.

| Endpoint | Purpose | Notes |
|---|---|---|
| `GET /api/search?q=…` | Site search | JSON. `X-Robots-Tag: noindex`. Scans the markdown files at first; later the database's full-text search (per-language configuration, filtered by the reader's access) |

Later: comments, sessions, live updates and collaborative editing (WebSocket). The API is covered by the contract version (section 6.1): a breaking change to it is a major contract change.

`robots.txt` must not disallow `/api/` or `/static/`: search engines need them to render pages.

## 11. Versioning

- **The contract** (template context and API) has its own version, `major.minor`, declared by the template (section 6.1).
- **Both packages** follow semantic versioning. A change of contract major is a major release of both. A compatible contract addition is a minor release of the side that adds it. A release with no interface change is a patch.
- **The deployment** pins exact versions of both images. A pair is compatible when the backend supports the contract version declared by the template, which the backend checks at startup.

## 12. Link previews and search engines

Requirements the template and the backend meet together:

- **Tags:**
  - `<title>`, meta description, canonical;
  - `hreflang` for every visible language plus `x-default`;
  - Open Graph: `og:type`, `og:title`, `og:description`, `og:url`, `og:site_name`, `og:locale` (`en_CA`, `fr_CA`), `og:locale:alternate`, and `og:image` with `:width`, `:height`, `:alt`, `:type`;
  - `twitter:card` (`summary_large_image`);
  - JSON-LD `BlogPosting` for articles only, with headline, dates, author and image.
- **Attribute syntax:** double quotes, `property="og:…"`. Metadata sits early in `<head>`.
- **Preview images:** 1200×630, PNG or JPEG, under 300 KB, absolute HTTPS URL, a new URL when the image changes (fetchers cache by URL). No SVG.
- **`sitemap.xml`:** lists public pages in both languages with their alternates.

## 13. Media

Content media move to object storage later.

- **Public media** keep stable URLs, because preview fetchers cache images by URL.
- **Private media** are served through a short-lived presigned URL: the backend checks access, then redirects to it. The backend never streams large files.

## 14. Testing

| Test | Checks |
|---|---|
| Contract | The template renders against every fixture context under `StrictUndefined` (frontend CI), and against the backend's built-in context at startup |
| Markup | Rendered fixtures pass an HTML validator |
| Size budget | Section 8.6 |
| Renderer parity | The corpus of current pages (section 8.3) |
| Browser smoke test | A fixture page, served with the production headers and policy, loads in a headless browser, renders the markdown, scrolls to a fragment, and logs no console errors or policy violations |
| No JavaScript | The same page with scripting disabled shows the frame and the markdown with its line breaks |
| Island failure | With the script blocked and with a renderer error, the markdown is still visible |
| Rollout | A page from release N−1 loads its static files from a release N unit |

## 15. Development

- **Frontend alone:** the Vite development server with a fixture context, rendered by a small Jinja preview script, so the template can be worked on without the backend.
- **Together:** a backend development mode that loads the source `index.html`, renders it with real data, and proxies `/static/` and the hot-reload WebSocket to the Vite development server.

## 16. Migration

1. **This document** is reviewed and merged.
2. **Frontend:** scaffold (Vite, Preact, the template, the string catalogue, fixtures, CI with the contract test and the budget), then the renderer and its parity corpus, then the visual design. Built as an image on every release, including the previous release's static files.
3. **Backend:**
   - a page handler that fills the template with the version 1.0 context;
   - content negotiation, `sitemap.xml` and `robots.txt`;
   - the startup checks;
   - `404` for private pages, and visibility-filtered alternates;
   - forwarded headers trusted only from the proxy;
   - removal of the markdown-to-HTML code, the old templates and the locale files.
4. **Deployment:** the unit described in section 3.2, on a pre-production environment first.
5. **Switch:** after the parity review and the preview checks (link preview debuggers, a no-JavaScript fetch, an agent fetch).

## 17. Open questions

1. **Front matter:** are the proposed fields right? Should `published` be required for articles?
2. **A site-wide default preview image:** which design?
3. **Writer mode:** should the device remember the toggle per page (local storage)? The default is no.
4. **Syntax highlighting:** wanted, and if so, for which languages?
5. **The external service links in navigation** (`site.links`): keep them configured by the backend, or move them into the frontend?
6. **Language preference:** a reader who switches to French and then follows an unprefixed link is redirected by `Accept-Language` again. Accept this, or remember the choice in a cookie?
7. **Media of private pages:** accept the known gap until object storage, or route `/assets/` through the access check sooner?
