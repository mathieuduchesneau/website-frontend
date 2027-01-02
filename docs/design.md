# Website frontend: design

- **Status:** proposal, for review
- **Scope:** the browser side of the website, and its contract with the backend ([website](https://github.com/mathieuduchesneau/website))

## 1. Summary

The website becomes two cooperating parts:

- **The backend** (FastAPI, Python) owns content and data. It resolves URLs, authorises actions, reads each page's markdown and metadata, has the markdown rendered, and fills an HTML template with the result.
- **The frontend** (this repository: TypeScript, Preact and Vite for the browser, Rust for the renderer) owns presentation. It provides that HTML template, the stylesheets, a small script that enhances the page and adds the interactive features, and **the renderer**: a service that converts markdown into sanitised HTML, running beside the backend and reachable by it alone (section 7).

Rendering happens on the server, but its code belongs to the frontend: the markup of an article and the stylesheets that style it live in the same repository and ship in the same release. The backend sends markdown and receives HTML; it never depends on what that HTML contains.

**The frontend is the glue.** The backend is one application among others that the reader's browser talks to; it knows nothing about the others (the chatbot, the external services). The frontend connects them: its template links to them, its islands call them, and its security policy allows them, from configuration supplied at deployment (section 3.7).

Every page is a real document with a clean URL. Each page response contains the site's frame (header, navigation, language switch, footer), the page's metadata (for link previews and search engines) and the article itself, as HTML. Every reader, with or without JavaScript, human or crawler, receives the complete article in the first response. The interactive features (comments, live updates, the writer mode, search, the chat) live in client-side components mounted on the page, called "islands" (section 8.4).

## 2. Goals, non-goals and costs

### Goals

1. **One renderer, on the server, owned by the frontend.** The renderer converts markdown to sanitised HTML for every page, and for the writer mode's preview through the backend's API (section 10), so there is never a second renderer. Math is typeset as KaTeX typesets it (section 7.1).
2. **Clean URLs.** A path to a page plus an optional `#fragment`. No query strings and no actions (such as `/edit`) in URLs. A query string on a page request (tracking parameters on a shared link) is ignored and never appears in canonical URLs.
3. **Real pages.** Every link is an ordinary page load. Back, forward, new tabs and bookmarks work natively.
4. **Previews and search.** Link previews (LinkedIn, Teams, Slack, Discord, Messages, ...) show a title, description and image. Search engines and AI assistants read the article text in the HTML.
5. **Small and fast.** The article needs no JavaScript. Initial JavaScript stays within a size budget enforced in CI, and heavy features (the editor) load only where they are used.
6. **Clear ownership.** The backend can change without touching presentation, and the frontend can change without touching the backend, within a versioned contract: the template context, the renderer interface and the API (section 11). Changing the markdown renderer, the syntax highlighter or KaTeX is a frontend release.
7. **Every screen size.** Phones and desktops are equally important. One HTML document per page, adapted to the screen by CSS alone (section 8.7). The backend never detects devices, and the page layout is not decided by JavaScript.

### Non-goals

- A single-page application with a client-side router.
- Rendering articles in the browser, or a second markdown renderer.
- Serving article text to model-training crawlers specifically. The target is people who look the author up through search engines and AI assistants.

### Accepted costs

- **Two release pipelines and a version pair** to manage, for a site with one author. This buys independent ownership of the two parts.
- **A second language in this repository.** The renderer is written in Rust (section 7), so the frontend repository has two toolchains: Node for the browser build, Rust for the renderer. This buys a small, fast server process (about 10 MB of memory per render process at rest, under 20 MB after rendering every page repeatedly, ready in about 10 ms; measured December 2026, section 7.3), with no JavaScript runtime on the server, none in the backend and none in the reader's browser for the article.
- **A younger math library.** katex-rs, which typesets the math, is a Rust implementation of KaTeX, mostly maintained by one person, while KaTeX has a team. Its output is checked against KaTeX's in CI (section 14). If it stalls, the renderer can run KaTeX itself behind the same interface (section 6.5); nothing outside the renderer changes.
- **The content's markdown dialect is owned by the frontend.** Authors write the syntax the renderer understands (section 7.1); a change to it is a major contract change, and the frontend's CI renders the whole content to catch breakage (section 14).
- **The writer mode's preview depends on the backend.** Each preview is an API call (section 10), so it needs the network: a few milliseconds of rendering plus the round trip.

## 3. Architecture

### 3.1 Parts

| Part | Owner | Produces |
|---|---|---|
| Backend | website | Page responses (template + data + rendered article), content media (`/assets/`), the JSON API, `sitemap.xml`, `robots.txt`, health endpoints |
| Frontend | website-frontend | The page template (`index.html`, Jinja), static files (JS, CSS, fonts, icons), the interface strings, the links to other applications, and the renderer (markdown to sanitised HTML) |
| Contents | website-contents | Markdown pages with front matter, media |

### 3.2 Deployment unit

The backend repository builds one image. The frontend repository builds two from the same build, with the same version tag: **frontend** (nginx, the static files and the template) and **renderer** (the renderer, a single binary). They run side by side in one deployment unit (a Kubernetes pod):

```
deployment unit "website"
├── init step: "template"   frontend image; writes the configured index.html into a shared scratch volume, then exits
├── sidecar:   "git-sync"   pulls website-contents every 30 s into a shared content volume
├── sidecar:   "renderer"   renderer image; markdown to sanitised HTML, listening on 127.0.0.1 only
├── container: "backend"    backend image; reads the template and the content volume, calls the renderer
└── container: "frontend"   frontend image; a static file server (nginx, unprivileged) for /static/
```

- **The renderer is reachable by the backend alone.** The containers of a unit share one network namespace, and the renderer listens on `127.0.0.1`, so only processes inside the unit can reach it: not other units, not the reverse proxy, not the internet. The renderer performs no authentication; reaching it at all means being the backend, which enforces access control (section 9.4). The unit's network policy admits only the reverse proxy, as a second layer.
- **The internet never talks to the renderer.** The public parts are the backend and nginx, which serves only files. The renderer, its dependencies and their advisories stay behind the backend.
- **The deployment pins the same frontend tag for the init step, the renderer and the frontend container**, so the template, the stylesheets and the renderer that produces the markup they style always come from one release.
- The renderer is a native sidecar: it starts, and passes its startup probe, before the backend starts (section 3.8).

- **git-sync** (a native sidecar, as today) publishes each new revision by switching a `current` symbolic link to a complete checkout, so the backend never sees a half-written tree. The backend reads the files through that link and knows nothing else of git-sync (section 3.4).
- The init step fills the template's configuration placeholders (section 3.7) while copying it.
- The init step runs to completion before both containers start, so the template is always present when the backend starts. The backend needs no retry logic.
- The scratch volume lives and dies with the unit. Every new unit starts with the template of the frontend image it runs.
- The backend serves no JavaScript or CSS. The reverse proxy sends `/static/` to the frontend container and everything else to the backend.
- The static file server does not serve `index.html` (the raw template). It sends the security headers of section 5.3 on every response, errors included, and never marks a `404` as immutable.

### 3.3 Releases and rollouts

Static file names are hashed, so a page always asks for the exact files of the build that produced it. Three situations can make a page and what it asks for next disagree:

- **During a rollout (version skew)**, the old and the new unit both serve traffic for a few seconds. A page from one release can request its files from a unit of the other release and receive `404`. A page opened before a release can also request a lazily loaded file after the old unit is gone. Draining and surge settings shorten the window but cannot close it: a rollout that adds the new unit before removing the old one has two healthy units by design.
- **After a release**, a browser revalidating a cached page could keep it if the server answered `304 Not Modified` for unchanged markdown.
- **After a content update**, the same skew exists between units, because each one pulls the contents on its own (every 30 s). It affects whatever takes a second request: an image of a new article, or the link to that article from a section page, can answer `404` if the request reaches a unit that does not have it yet. This is accepted: it lasts at most one pull interval, and reloading is enough. A published media file is never deleted or changed under the same name, so older pages keep their images. For images, object storage (section 13) removes the skew.

Rules:

1. **A skewed page stays readable, and recovers its features.** The article and the frame are in the HTML, so a missing file never hides content. A small inline script reloads the page until the page and its files match, so the chat and the other features come back (section 7.5); lazily loaded files recover as described in section 8.2.
2. **The `ETag` of a page is a hash of the response body.** Anything that changes the page (the content, a translation added, an ancestor's title, the template, a renderer or dependency update) changes the `ETag`, so browsers fetch the new page. Computing it is cheap, since the article HTML is cached.
3. **Rollouts add the new unit before removing the old one**, and the new unit receives traffic only once ready (section 3.8).

**Later, an additive technique: a shared asset store.** Once media move to object storage (section 13), CI also uploads each release's static files to an append-only bucket, before the deployment changes. The frontend container serves its own files first and falls back to the bucket for files of other releases, on the same origin, so the security policy is unchanged. A page then finds its files on any unit. Serving local files first also keeps the bucket's expiry rule from affecting files the current release still uses.

### 3.4 Content source

The backend reads content through a single object that behaves like a read-only dictionary: its keys are a language and a path, its values are pages (metadata, markdown, rendered HTML). The page handler, `page.languages`, the breadcrumbs, `sitemap.xml` and `/api/search` use only this object.

- **Today:** the markdown files. Looking up a page checks its file's modification time and size. If they have not changed since the last lookup, the page in memory is returned; otherwise the file is read and validated again (section 6.3). A file that does not exist is a missing key. An edit is therefore visible at the next request, with no background task, no startup scan and nothing to configure, and it works the same way for a file saved in development and for a new revision published in production.
- **Listing the pages** (the sitemap, the search) walks the directory and looks up each page the same way.
- **Memory is bounded:** only existing files are kept, never the paths that were asked for.
- **Rendered HTML** is kept with a hash of the markdown it came from, so a file written again with the same content is not rendered again. A page is rendered when it is first requested (a few milliseconds; concurrent requests for the same page share one render).
- **Failures stay local to a page.** When a page cannot be rendered (the renderer is unavailable, or the render exceeds its limit), the backend serves the page's last rendered version if it has one, and otherwise answers `503` with `Retry-After` for that page alone. A page whose front matter is invalid answers `404`. Every other page and the unit's readiness are unaffected; the failure is logged with the file's name.
- **Media** (`/assets/`, and the image dimensions of section 6.3) are read from the same content tree, outside this interface, until they move to object storage (section 13).
- **Later:** the database. Replacing the source changes no URL, response or template variable.
- **`sitemap.xml`** is generated from the listing on request and served with an `ETag`. `lastmod` is the page's `updated` date, or `published`; it is omitted when the page has neither, and never comes from the current date or from the file.

### 3.5 Page request

```
browser ──GET /en/blog/post──▶ reverse proxy ──▶ backend
                                                 1. resolve path
                                                 2. look the page up (section 3.4)
                                                 3. take the article HTML from the cache, or have the renderer render it
                                                 4. render the template with data
browser ◀──── HTML: frame, <head> metadata, article ────┘
browser ──GET /static/index-3f9a2c.js (cached)──▶ frontend container
browser: the script activates the article's controls and mounts the interactive features
```

### 3.6 Backend configuration

| Variable | Status | Meaning |
|---|---|---|
| `WEBSITE_TEMPLATE_FILE` | new | Path of the built template, e.g. `/template/index.html` in the deployment unit. The backend refuses to start if it is missing |
| `WEBSITE_ORIGIN` | new | The site's origin, e.g. `https://example.com`; the source of every absolute URL (section 4) |
| `WEBSITE_RENDERER_URL` | new | The renderer's address inside the unit, e.g. `http://127.0.0.1:9000` |
| `WEBSITE_CONTENTS_DIR` | kept | The content files, until the content source moves to the database (section 3.4) |
| `WEBSITE_BASE_DIR` | kept | Base for default paths |
| `WORKERS`, `HOST`, `PORT` | kept | Server process settings |
| `WEBSITE_API_DOCS` | new | `true` serves FastAPI's interactive documentation (`/docs`, `/redoc`, `/openapi.json`); default `false`, the production setting |
| `WEBSITE_FRONTEND_DIR`, `WEBSITE_TEMPLATES_DIR` | removed | Replaced by `WEBSITE_TEMPLATE_FILE` |
| `WEBSITE_STATIC_DIR`, `WEBSITE_SERVE_STATIC` | removed | The frontend container serves `/static/` |
| `WEBSITE_LOCALES_DIR` | removed | Interface strings move into the template (section 8.5) |
| `WEBSITE_SERVICES_*_URL` | removed | Links to other applications belong to the frontend (section 3.7) |

Logs (access and errors) go to standard output, from both containers.

A boolean variable is parsed from its value (`true` or `false`), and any other value stops the backend at startup. Presence alone never enables a feature.

### 3.7 Frontend configuration

The same frontend image runs in every environment. What differs (the addresses of other applications) is supplied by the deployment as environment variables of the init step, which writes them into the template.

| Variable | Placeholder | Used for |
|---|---|---|
| `CHATBOT_ORIGIN` | `__CHATBOT_ORIGIN__` | The chat island's endpoint and the `connect-src` directive (sections 8.4, 9.2) |
| `GRAFANA_URL` | `__GRAFANA_URL__` | Navigation link |
| `MLFLOW_URL` | `__MLFLOW_URL__` | Navigation link |

- **Explicit list:** only the placeholders listed here are replaced. A listed variable that is missing stops the init step.
- **Validation:** each value is checked before it is written: an origin is `https://host` with an optional port; a URL is an absolute `https` URL without quotes, spaces or angle brackets. An invalid value stops the init step, so the unit never becomes ready and the previous version keeps serving.
- **Order:** placeholders are replaced before the backend compiles the template. They use no Jinja syntax, and the recovery script contains none, so its hash is unaffected.
- Adding an application is a frontend change: a placeholder, its validation, and its use in the template or an island.

### 3.8 Health and probes

Today the probes request `/en/home`, which ties the unit's health to one content page. Instead:

| Container | Readiness | Liveness |
|---|---|---|
| backend | `GET /healthz/ready`: `200` once the template has passed the startup checks (section 6.1), the renderer answers its health check (section 6.5), and the content directory is readable. Rendering is not awaited: one page that fails to render must not keep the site from serving | `GET /healthz/live`: `200` while the process serves requests |
| frontend | `GET /healthz` on nginx: `200` | same |
| renderer | Startup probe: a command in the container (`/renderer healthcheck`, the renderer binary as a client) that calls `GET /healthz` on localhost, since the kubelet cannot reach a localhost-only port | The same command |

The health paths are not pages: they are excluded from the sitemap and from the page route, and carry `Cache-Control: no-store`.

## 4. URLs

| Pattern | Served by | Meaning |
|---|---|---|
| `/{lang}/{path}` | backend | A page. `{path}` maps to `{path}.md`, or to `{path}/index.md` for a section |
| `/{path}` (no language) | backend | `307` redirect to `/{lang}/{path}`, language chosen from `Accept-Language`, if the page exists in either language; otherwise `404` (section 5.1) |
| `/` | backend | Redirect to the home page in the negotiated language |
| `/static/…` | frontend | Build output: hashed, immutable files |
| `/assets/…` | backend (later: object storage) | Content media: images, PDFs |
| `/api/…` | backend | JSON API used by the islands |
| `/sitemap.xml`, `/robots.txt` | backend | Generated |

- Languages: `en`, `fr`. The preferred language is the supported language with the highest `q` in `Accept-Language`, ignoring region subtags (`fr-CA` counts as `fr`); `en` when none matches. A page and its translation share the same `{path}` under different languages (`/en/blog/post`, `/fr/blog/post`).
- Fragments (`#section`, later `#comment-42`) address parts of a page. Heading identifiers are in the rendered HTML (section 7.2), so the browser scrolls to a fragment natively, without JavaScript.
- Pages answer `HEAD` like `GET`, without a body.
- `/static/` is the frontend's prefix (Vite `base`), distinct from `/assets/`, which already serves content media.
- The site's absolute URLs (canonical, Open Graph, sitemap) are built from a configured origin (`WEBSITE_ORIGIN`, section 3.6), never from the request's `Host` or `X-Forwarded-*` headers. The backend trusts forwarded headers only from the reverse proxy.

## 5. The page response

### 5.1 Status codes

| Case | Status | Template data |
|---|---|---|
| Path breaks a URL rule (below) | `400` | `page.kind = "invalid_url"` |
| Page found | `200` | Full page |
| Page found, cannot be rendered and never was (section 3.4) | `503` with `Retry-After` | n/a: a short plain error, not cached |
| Path without language, page exists in either language | `307` to the preferred language | n/a |
| Path not in normal form, page exists | `307` to the normal form | n/a |
| Page missing, published in another language | `404` | `page.kind = "not_found"`, with links to the languages where the page is published |
| Page missing (with or without language in the path) | `404` | `page.kind = "not_found"` |

- **URL rules.** Every page's path is at most 256 characters long and 5 segments deep, language included, and holds no `..` segment, backslash or control character. The backend checks the decoded path before anything else, so a path that breaks a rule never reaches the language redirect, the caches or the disk, and all later work is bounded. The language of the answer is the path's first segment when it is a supported language, otherwise the preferred one. The refused path is written to the log, escaped, with the rule it breaks; never to the page. A path that follows the rules but has no page is a `404`.
- The redirect always uses the language preferred by `Accept-Language`, even when the page exists only in the other language. The reader then receives the `404` with a link to the translation, and chooses.
- Every page is public; there is no private page. Text that must stay private is not in the published contents.
- **Drafts.** A `BlogPosting` without a `published` date is a draft. It is found only at its own address, where it answers `200` with a banner and `noindex`. Nothing leads to it: it is absent from the sitemap, the search and `page.languages`. It is unlisted, not secret.
- **Normal form** (as today): lowercase; no trailing or repeated slashes; no `index` segment (`/en/blog/index` becomes `/en/blog`); characters other than letters, digits, `-` and `/` are removed, so a link pasted with a trailing `)` or `...` still finds its page. A query string is ignored (section 2).
- These rules keep the current behaviour, with three changes: there are no non-public pages (`scope` is removed, with its `403`), paths that break a URL rule answer `400` instead of `500`, and `HEAD` is answered instead of `405`.
- The `400` and `404` responses render the same template, so they show the site's frame in the right language, with a link to the home page. They carry no page-specific `og:` metadata and carry `<meta name="robots" content="noindex">`.

### 5.2 Content negotiation

A request receives the raw markdown of the page instead of HTML, on the same URL, when its `Accept` header ranks `text/markdown` strictly higher than `text/html` (q-values honoured; `*/*` alone gives HTML):

```http
HTTP/1.1 200 OK
Content-Type: text/markdown; charset=utf-8
Vary: Accept
X-Robots-Tag: noindex
Link: <https://example.com/en/blog/post>; rel="canonical"
```

- A missing page or a path that breaks a URL rule, requested as markdown, returns its `404` or `400` with a short plain-text body. Requested as HTML, it renders the template (section 5.1).
- The HTML response also carries `Vary: Accept`. Each representation has its own `ETag`.
- HTML pages advertise the markdown representation with `<link rel="alternate" type="text/markdown" href="…">`, pointing to the same URL.
- Coding agents request markdown first. Browsers, and the chat assistants tested, request HTML.

### 5.3 Headers

**Caching**

| Response | `Cache-Control` | Reason |
|---|---|---|
| Pages (`200`, `404`, HTML or markdown) | `no-cache`, with the `ETag` of section 3.3 | Content can change at any time under the same URL. The browser keeps a copy and revalidates it on every use; an unchanged page costs a `304` with no body. |
| Path that breaks a URL rule (`400`) | `no-store` | Nothing to keep. |
| `/static/…` | `public, max-age=31536000, immutable` | File names contain a hash of their content, so changed content gets a new name. The browser never revalidates. |
| `/assets/…` | `no-cache`, with an `ETag` | A media file can change under the same name (`cv.pdf`), so it follows the page rule. |
| Redirect without language | `no-cache` | The destination depends on the reader. |

**Variants:** pages carry `Vary: Accept` (HTML or markdown, section 5.2) and `Content-Language`. The redirect without language carries `Vary: Accept-Language`.

**Security:** all responses carry `X-Content-Type-Options: nosniff` and the header policy of section 9.2. HTML pages also carry the page policy, written into the template by the frontend (section 9.2).

## 6. The template contract

### 6.1 Mechanism

The frontend's `index.html` is a Jinja template. Vite builds it: it replaces the entry `<script type="module" src="/src/main.ts">` with the hashed script and appends the stylesheet and preload links before `</head>`, leaving the rest of the file untouched. The backend reads the built file named by `WEBSITE_TEMPLATE_FILE` (section 3.6) and compiles it once, at startup, with no template loader: there is a single file, with no includes or inheritance. The environment sets, explicitly:

- `autoescape=True`: every `{{ value }}` is HTML-escaped (`&`, `<`, `>`, `"`, `'`). Set explicitly rather than left to Jinja's file-extension detection, so that renaming the file cannot disable escaping;
- `undefined=StrictUndefined`: a missing variable is an error, not an empty string.

```python
source = template_file.read_text(encoding="utf-8")
env = jinja2.Environment(autoescape=True, undefined=jinja2.StrictUndefined)
template = env.from_string(source)
```

Each page response renders this compiled template with its context and the status code of section 5.1.

Rules for writing the template so that Vite leaves Jinja intact:

- `vite-ignore` on every `<link>` or `<meta>` whose URL is templated (Vite would otherwise try to resolve `{{ … }}` as an asset). Vite removes the attribute from the output.
- Always a space inside delimiters: `{% endif %}`, never `{%endif%}`, because Vite substitutes `%NAME%` patterns.
- No Jinja inside inline module scripts or `<style>` elements, which Vite bundles. Non-module scripts, such as JSON-LD, are left untouched.

**Contract version.** The template's first line declares the contract version it needs, `{# contract: 1.0 #}`. The contract has its own version number, separate from the two packages' versions (section 11). At startup the backend:

1. reads the declared version and refuses to start if the major differs from its own, or if the minor is greater than the one it supports;
2. compiles the template and renders it against a built-in context, so that a syntax error or a missing variable fails at startup, not on the first request.

A unit that fails either check never becomes ready, so a rollout stops and the previous version keeps serving.

The backend passes data and the article rendered by the renderer only. All other markup, including every `<meta>` tag and the site's frame, belongs to the template.

### 6.2 Context, contract version 1.0

- Every key is always present. Optional values are `None`, never absent, so that tests such as `{% if page.image %}` work under `StrictUndefined`.
- All URLs are absolute unless stated.
- All text is plain text; the template escapes it. The one exception is `page.html`, which is sanitised HTML from the renderer (section 9.3).

**`site`** (the same on every page)

| Variable | Type | Example |
|---|---|---|
| `site.origin` | string | `https://example.com` |
| `site.name` | string | `Mathieu Duchesneau` |
| `site.backend_version` | string | `0.4.0` |
| `site.year` | integer | `2026`; the current year, for the footer |

**`page`**

| Variable | Type | Notes |
|---|---|---|
| `page.kind` | `"page"`, `"not_found"` or `"invalid_url"` | For `invalid_url`, the URLs below (`url`, `languages`) are those of the home page, so the refused path never enters the context |
| `page.lang` | `"en"` or `"fr"` | Also used for `<html lang>` and to pick interface strings |
| `page.url` | string | Canonical URL, e.g. `https://example.com/en/blog/post` |
| `page.type` | string | A schema.org type, from front matter: `BlogPosting` or `WebPage`. The template uses it as is in the JSON-LD and derives the more general `og:type` from it (`website` for `WebPage`, `article` for the others) |
| `page.title` | string | From front matter. Empty for the other kinds: the template uses its own text |
| `page.description` | string or `None` | From front matter; the template falls back to a site description |
| `page.image` | `{url, alt, width, height, type}` or `None` | From front matter; absolute URL. `None` also when the file cannot be read (section 6.3) |
| `page.published` | ISO 8601 date or `None` | From front matter. A `BlogPosting` without it is a draft: the template shows the banner and `noindex` |
| `page.updated` | ISO 8601 date or `None` | From front matter |
| `page.html` | string | The page body as returned by the renderer (section 6.5). Empty for the other kinds |
| `page.languages` | mapping of language to URL | The languages in which the page is published, English first, e.g. `{"en": "https://example.com/en/blog/post", "fr": "https://example.com/fr/blog/post"}`. The template derives the `hreflang` links from it (the first is also `x-default`; a draft has none), the links of the `404` page and the language switch, which shows the catalogue's other languages as unavailable. Adding a language changes no variable |
| `page.breadcrumbs` | list of `{label, url}` | The page's ancestors that exist as pages, from the top of the tree down to the page itself (last entry). Empty when the page has no such ancestor, and for the other kinds |

Rules:

- The interface strings (navigation labels, the language switch, error page text) are not part of the context. They live in the frontend (section 8.5).
- Adding an optional variable is a minor change. Removing, renaming or changing the meaning of a variable is a major change.
- The frontend repository holds fixture contexts: one per `page.kind`, both languages, with and without optional values. Their `page.html` values are produced by this repository's renderer. CI renders the template against each fixture under `StrictUndefined`.

### 6.3 Front matter

```yaml
---
type: BlogPosting
title: Giving MLflow a guest user
short_title: MLflow guest user
description: How a read-only guest account lets visitors explore an MLflow server.
published: 2026-12-20
updated: 2026-12-22
image: /assets/png/mlflow-guest-cover.png
image_alt: The experiments page, seen as the guest user
---
```

| Field | Type | Required | Accepted values |
|---|---|---|---|
| `type` | string | yes | `WebPage`, `BlogPosting` |
| `title` | string | yes | 1 to 128 characters |
| `short_title` | string | no | 1 to 32 characters. For places with little room, such as breadcrumbs, which use `title` when it is absent |
| `description` | string | for a `BlogPosting` with `published` | 1 to 256 characters |
| `published` | date | no | `YYYY-MM-DD`, on a `BlogPosting` only. Without it, the article is a draft (section 5.1) |
| `updated` | date | no | `YYYY-MM-DD`. On a `BlogPosting`, needs `published` and is not before it |
| `image` | string | no | A path under `/assets/` ending in `.png`, `.jpg` or `.jpeg` (section 12 gives the file's dimensions) |
| `image_alt` | string | with `image` | 1 to 256 characters; refused without `image` |

- **Any other field is refused**, so a misspelled name is an error rather than a value silently ignored.
- **`type`** is a schema.org type, the most specific of the vocabularies that describe a page, so the others derive from it. `BlogPosting` is an article; every other page, including the section pages that introduce articles, is a `WebPage`. A new kind of article, such as `ScholarlyArticle`, is one more accepted value and changes nothing in the template. It is required, so that an article is never published as an ordinary page by omission.
- **`image`:** the backend resolves it to an absolute URL and supplies its dimensions and type, read from the file and kept until the file changes, as for pages (section 3.4). A missing or unreadable file is not an error of the page: `page.image` is `None`, the article is served without a preview image, and the failure is logged. The check before publication (below) does report it.

**Parsing.** The backend separates the front matter from the body with `python-frontmatter` (YAML through PyYAML's safe loader) and validates it with a pydantic model in strict mode, so YAML's implicit conversions are errors too (`title: no` is a boolean, `title: 2026` a number: both need quotes). An error names the file and the field. The renderer receives the body only. When content moves to the database, the same model validates the stored metadata, and only the file loader of section 3.4 knows about front matter.

**Checked before publication.** The backend provides a command that loads every page of a directory and lists the errors, missing images included. The CI of website-contents runs it, so an invalid page is caught in its pull request and not by a reader.

**Breadcrumbs.** The backend derives `page.breadcrumbs` from the content tree through the content source (section 3.4), for every kind of page, not only articles:

- an entry exists for each ancestor directory that has a page (`index.md`) in the same language; directories without a page are skipped;
- labels come from each page's `short_title`, or `title`, in the page's language;
- the home page is not an ancestor (it is a sibling of the top-level sections), so it does not appear;
- a page with no ancestor (`/en/home`, `/en/blog`) has an empty list.

The template decides the presentation: markup, separators, styling and the JSON-LD `BreadcrumbList`.

### 6.4 Template sketch

```html
{# contract: 1.0 #}
{% set t = strings[page.lang] %}
{% set draft = page.type == "BlogPosting" and not page.published %}
<!DOCTYPE html>
<html lang="{{ page.lang }}">
<head>
  <meta charset="utf-8">
  {# The build writes the page policy and the recovery script here (sections 7.5 and 9.2). #}
  <meta http-equiv="Content-Security-Policy" content="default-src 'self'; script-src 'self' 'sha256-…'; …; connect-src 'self' __CHATBOT_ORIGIN__; …">
  <script>{% raw %}/* recovery script, minified, inserted by the build */{% endraw %}</script>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" href="/static/favicon.ico">
  {% if page.kind == "page" %}
  <title>{{ page.title }}{% if site.name not in page.title %} · {{ site.name }}{% endif %}</title>
  <meta name="description" content="{{ page.description or t.site_description }}">
  <link rel="canonical" href="{{ page.url }}" vite-ignore>
  <link rel="alternate" type="text/markdown" href="{{ page.url }}" vite-ignore>
  {% if draft %}
  <meta name="robots" content="noindex">
  {% else %}
  {% for lang, url in page.languages.items() %}
  <link rel="alternate" hreflang="{{ lang }}" href="{{ url }}" vite-ignore>
  {% endfor %}
  <link rel="alternate" hreflang="x-default" href="{{ page.languages.values() | first }}" vite-ignore>
  {% endif %}
  <meta property="og:type" content="{{ 'website' if page.type == 'WebPage' else 'article' }}">
  <meta property="og:title" content="{{ page.title }}">
  <meta property="og:locale" content="{{ t.og_locale }}">
  {% if page.image %}
  <meta property="og:image" content="{{ page.image.url }}" vite-ignore>
  {% endif %}
  {# ... remaining Open Graph and Twitter tags ... #}
  {% if page.type != "WebPage" and not draft %}
  {% set ld = {"@context": "https://schema.org", "@type": page.type,
               "headline": page.title, "mainEntityOfPage": page.url, "inLanguage": page.lang,
               "datePublished": page.published,
               "author": {"@type": "Person", "name": site.name, "url": site.origin}} %}
  {% if page.updated %}{% set _ = ld.update({"dateModified": page.updated}) %}{% endif %}
  {% if page.image %}{% set _ = ld.update({"image": page.image.url}) %}{% endif %}
  <script type="application/ld+json">{{ ld | tojson }}</script>
  {% endif %}
  {% else %}
  <title>{{ t.invalid_url_title if page.kind == "invalid_url" else t.not_found_title }} · {{ site.name }}</title>
  <meta name="robots" content="noindex">
  {% endif %}
  <meta name="chatbot-origin" content="__CHATBOT_ORIGIN__">
  <script type="module" src="/src/main.ts"></script>
</head>
<body>
  <header>
    {# real links: site name (home), Blog, __GRAFANA_URL__, __MLFLOW_URL__ #}
    <nav aria-label="{{ t.languages }}">
      {% for lang in strings if lang != page.lang %}
      {% if lang in page.languages %}<a href="{{ page.languages[lang] }}" hreflang="{{ lang }}" lang="{{ lang }}">{{ lang }}</a>
      {% else %}<span aria-disabled="true" lang="{{ lang }}">{{ lang }}</span>{% endif %}
      {% endfor %}
    </nav>
  </header>
  <main>
    {% if page.breadcrumbs %}
    <nav aria-label="{{ t.breadcrumb }}">
      <ol>
        {% for c in page.breadcrumbs %}
        <li>{% if loop.last %}<span aria-current="page">{{ c.label }}</span>{% else %}<a href="{{ c.url }}">{{ c.label }}</a>{% endif %}</li>
        {% endfor %}
      </ol>
    </nav>
    {% endif %}
    {% if page.kind == "page" %}
    {% if draft %}<p role="note">{{ t.draft_banner }}</p>{% endif %}
    <article id="article">{{ page.html | safe }}</article>
    {% elif page.kind == "invalid_url" %}
    <h1>{{ t.invalid_url_title }}</h1>
    <p>{{ t.invalid_url_text }}</p>
    <p><a href="/{{ page.lang }}/home">{{ t.back_home }}</a></p>
    {% else %}
    {% if page.languages %}
    <h1>{{ t.translation_only_title }}</h1>
    <p>{{ t.translation_only_text }}</p>
    <ul>{% for lang, url in page.languages.items() %}<li><a href="{{ url }}" hreflang="{{ lang }}" lang="{{ lang }}">{{ t.read_in[lang] }}</a></li>{% endfor %}</ul>
    {% else %}
    <h1>{{ t.not_found_title }}</h1>
    <p>{{ t.not_found_text }}</p>
    {% endif %}
    <p><a href="/{{ page.lang }}/home">{{ t.back_home }}</a></p>
    {% endif %}
  </main>
  <footer>
    © {{ site.year }} {{ site.name }}
    {# links to Google Scholar, GitHub and LinkedIn (also JSON-LD sameAs) #}
    <span>{{ t.version }} {{ site.backend_version }} · {# frontend version, written by the build #}</span>
  </footer>
</body>
</html>
```

`strings` is the interface string catalogue (section 8.5). The build writes it into the template as a Jinja assignment (`{% set strings = {...} %}`) before the first use, so it is part of the template, not of the context.

### 6.5 Renderer interface

The backend talks to the renderer over HTTP inside the unit (section 3.2), with one request:

```http
POST /render
Content-Type: text/markdown; charset=utf-8
Content-Language: fr

…the page body, without front matter…
```

The response is the article as sanitised HTML (`text/html`), which the backend stores as is and passes to the template as `page.html`; it never parses or changes it.

- **`Content-Language`** is the page's language. The renderer writes a few labels itself (admonition titles, the copy button's name; section 7.2) and takes them from the interface strings (section 8.5) in that language. A language the catalogue lacks answers `400`.
- **Errors:** a body over 512 KB answers `413`; a render that exceeds its time limit answers `503` (section 7.3). Invalid markup in the markdown, such as invalid TeX, is never an error: it renders as visible source (section 7.2).
- **No version negotiation.** The interface is markdown (and its language) in, HTML out. The renderer and the template come from the same frontend release (section 3.2), so the template's contract check (section 6.1) covers the renderer too.
- **`GET /healthz`** answers `200`, for the probe (section 3.8).

## 7. Rendering

### 7.1 Renderer

The renderer is a small Rust service in this repository (`renderer/`). It combines four libraries, each used through its own options, with a little code between them (heading identifiers, math, code blocks, labels):

| Feature | Provided by |
|---|---|
| CommonMark (paragraphs, lists, emphasis, links, images, block quotes, code, hard breaks, escapes), tables, strikethrough | **comrak**, a CommonMark and GitHub Flavored Markdown implementation, with its `table` and `strikethrough` options. Raw HTML is enabled and sanitised afterwards (section 9.3) |
| Admonitions (`> [!NOTE]`, `> [!WARNING] Title`) | comrak's `alerts` option: GitHub's five types, note, tip, important, warning and caution |
| Layout blocks (`::: center` … `:::`) | comrak's `block_directive` option, which wraps the block in a `div` with that class. The classes are the ones the stylesheets define (`center`, `link-row`); the sanitiser removes any other |
| Author attributes on links and images (`{target="_blank"}`, `{width="50%"}`) | comrak's `link_attributes` option. It passes any attribute, event handlers included, so the sanitiser's allowlist decides what stays |
| Heading identifiers and links | The renderer: the identifier rule of section 7.2, written through comrak's heading hook |
| Math (`$…$`, `$$…$$`) | comrak's `math_dollars` option finds the math; **katex-rs**, a Rust implementation of KaTeX that tracks KaTeX's releases, typesets it: output HTML plus hidden MathML (for assistive technologies and agents), errors shown rather than raised, no trusted commands, limits on macro expansion and sizes. Its output has the same DOM as KaTeX's; only the order of attributes differs |
| Syntax highlighting | **giallo**: the TextMate grammars and themes of VS Code (Shiki's collection), producing CSS classes for a light and a dark theme. The grammars of the languages the renderer supports are compiled into a bundle at build time |
| Labels | The interface strings (section 8.5), compiled into the renderer, in the request's language (section 6.5) |
| Sanitising | **ammonia** (section 9.3) |

- **Dollar signs.** A `$` followed by a space never opens math, and "$5 and $6" stays text. An unescaped `$` can still pair with a later `$` in the same paragraph, even one inside inline code, so dollar amounts are written `\$5`.
- **One KaTeX version.** katex-rs states the KaTeX release it follows; the stylesheets take KaTeX's CSS and fonts from the `katex` package of that same release. CI fails if the two differ.
- **One theme build.** The renderer's build also writes the two theme stylesheets for the highlighter, from the same theme files as its grammar bundle; the class names come from that build and are never written by hand (section 7.3).
- **Versions** are pinned by the lock files (`Cargo.lock` for the renderer, `package-lock.json` for KaTeX's stylesheet). A dependency update that changes the output shows in the content corpus test (section 14), in the update's pull request.
- **Front matter** never reaches the renderer (section 6.3).

### 7.2 Output

The markup is internal to this repository: the renderer produces it and the stylesheets style it, in the same release. It is not part of the contract with the backend.

| Content | Markup |
|---|---|
| Ordinary markdown | Standard HTML elements |
| Headings | `<h2 id="h-why"><a class="heading-link" href="#h-why">Why</a></h2>`: `id` by the rule below, and the text as a link to the heading, so a reader can copy a heading's URL without JavaScript. A heading that already contains a link keeps its text as written, since links cannot be nested |
| Admonitions | comrak's `<div class="markdown-alert markdown-alert-{type}"><p class="markdown-alert-title">{Title}</p>…body…</div>`. The title is the author's, or else the type's label in the page's language. Bodies may contain any markdown, including lists and code |
| Code | giallo's `<pre class="giallo g-l-code g-d-code"><button …></button><code data-lang="{language}">`, one `<span class="giallo-l">` per line and, inside, one `<span>` per token with a class for each theme (`g-l-3 g-d-3`). Code without a language, or in an unknown one, has the same markup without token classes |
| Copy button | `<button type="button" class="copy" aria-label="{label}" hidden></button>`, first in every `<pre>`. The label is in the page's language. The button has no text: the stylesheet draws its icon. It stays hidden until the script reveals it (section 8.2), so a reader without JavaScript never sees a control that does nothing |
| Math | KaTeX's `<span class="katex">`, typeset with KaTeX's stylesheet and fonts, plus hidden MathML; display math in `<span class="katex-display">`. Invalid TeX shows as its source, in red, with the error message as a tooltip |
| Layout blocks | `<div class="center">…</div>` |
| Tables with aligned columns, ordered lists not starting at 1 | `align` on `th` and `td` (GitHub's markup), which the stylesheet maps to `text-align`; `start` on `ol` |
| Author attributes and raw HTML | Kept within the sanitiser's allowlist (section 9.3) |

The article needs no JavaScript to display: math and highlighting run on the server, and the browser receives HTML and CSS. **The renderer produces all of the article's markup**, including the elements the script later makes interactive; the script adds behaviour only and never builds markup in the article.

**Heading identifiers are public URLs** (`/en/blog/post#h-why`), so their rule is stable, and changing it is a major change: `h-`, followed by the heading text lowercased, accents removed (`é` becomes `e`), and every run of other characters, apostrophes included, replaced by a single `-`, trimmed at both ends; a repeated identifier on the same page gets `-1`, `-2`, and so on. `À propos de l’infrastructure` gives `h-a-propos-de-l-infrastructure`. The text includes inline code and the source of inline math.

### 7.3 Process

- **Processes:** one binary, run as a supervisor and two render processes. The supervisor serves HTTP and hands each render to an idle render process; further requests wait in its queue. A render process keeps nothing between renders.
- **Time limit:** each render is given 2 s, more than the slowest measured input. When a render exceeds it, the supervisor kills that render process and starts another (a few milliseconds), and the request answers `503`. Processes are used because a thread cannot be stopped from outside: comrak can cancel its own parsing, but the highlighter and the sanitiser cannot.
- **Limits:** a body over 512 KB is refused (section 6.5). The adversarial test (section 14) keeps every known pathological input well under the time limit, so the kill is a safety net rather than a routine; a construct found to come close gets a limit of its own.
- **Image:** built in two stages. The first, in the official Rust image, runs `cargo build --release --locked` and writes the grammar bundle and the two theme stylesheets. The second holds the binary and the bundle alone, on a minimal base image (no package manager, no shell), run as a non-root user with a read-only root filesystem. The frontend image's build copies the theme stylesheets from the first stage, so the stylesheets and the renderer that emits their classes always come from the same build.
- **Measured** on a prototype with the current contents, ported to this dialect (December 2026):
  - **output:** the same as a markdown-it renderer (the reference JavaScript implementation of CommonMark, with the equivalent plugins) on every page for headings and their identifiers, links, images, code, admonitions and text; every formula has the same DOM as KaTeX's;
  - **speed:** ready in about 10 ms; all 21 pages rendered in about 20 ms;
  - **memory:** about 10 MB at rest and under 20 MB after rendering every page repeatedly, per process;
  - **adversarial inputs** at 512 KB (macro and brace bombs, unclosed math, deep nesting, 125,000 formulas, 500 KB of prose or code, a huge table): all finished, the slowest in 1.5 s (20,000 nested raw HTML elements, in the sanitiser).

### 7.4 Without JavaScript, and when the script fails

The article, math included, is in the HTML, so:

- **clients without JavaScript** see the full rendered article inside the normal frame, with working heading links; the copy buttons stay hidden;
- **agents and crawlers** read it as ordinary page content. In a live test (December 2026), ChatGPT's fetcher read page HTML without running JavaScript, claude.ai's browser rendered pages like a human, and a coding agent requested `text/markdown` (section 5.2); all of them receive the article;
- **a script that fails to load** (version skew, a blocked file) or fails at run time never hides the article, the navigation or fragment links. The interactive features, the chat first among them, are restored by the recovery script (section 7.5).

### 7.5 Recovery from skew and asset failures

A constant inline script (under 1 KB) sits at the top of `<head>`, before any other script or stylesheet. Its source lives in this repository; the build minifies it and writes it into the template, inside `{% raw %}`, so Jinja never alters it. Its purpose is to bring back the features that depend on the page's files, the chat in particular, when those files fail to load.

- **Detection:** a capture-phase `error` listener on `window` catches failed loads of `<script>` and `<link>` elements whose URL is under `/static/`. This covers the entry script, its static imports at any depth, preloads and stylesheets. Failures elsewhere are ignored.
- **Retry:** the first failure reloads the page immediately. Further failures reload after 0.5 s, 1 s, 2 s and so on, until 5 s have passed since the first failure. Each reload is a new request, so it reaches whichever unit answers; once the old unit is gone, the page and its files match.
- **Giving up:** when the 5 s are spent, the script stops reloading. The article stays readable; the features stay unavailable until the next page load. A failure that lasts that long is a broken or blocked file, not skew.
- **State:** the time of the first failure and the attempt count are kept in `sessionStorage`, per tab, and shared with the lazy-import recovery of section 8.2. A new cycle starts only once the previous one is over 30 s old, so a permanently broken file cannot cause a reload loop. Without `sessionStorage`, the script does not retry.
- **Security:** the script is allowed by its hash only (section 9.2). No other inline script runs.

The detection, hash and loop-guard behaviour was verified in Chromium, Firefox and WebKit in December 2026, with a 404 on the entry script and on a static import, a wrong MIME type, and the production policy plus the hash.

Alternatives considered: pinning a visitor to one release (needs a version-aware router, and does not cover pages opened before a release); copying the previous release's files into each image (an old unit cannot hold the files of a later release); tuning draining and surge (shortens the window only).

## 8. The frontend

### 8.1 Stack

- **Preact** with **@preact/signals**: about 10 KB gzipped together, for the interactive features.
- **Vite** for building, TypeScript checked by `tsc`.
- No markdown renderer, sanitiser or math library in the browser: the article arrives rendered. They run in the renderer (section 7), on the server.
- No client-side router: pages are real documents.

### 8.2 Script lifecycle

1. **Activate the article's controls.** The script reveals the copy buttons the renderer emitted (section 7.2) and handles their clicks with a single listener on the document, which copies the text of the clicked button's code block to the clipboard and marks the button `copied` for a moment. If the clipboard is unavailable, the buttons stay hidden. The script changes nothing else in the article; heading links are plain HTML and need no script.
2. **Mount the interactive features** the page needs (section 8.4).

The browser scrolls to `location.hash` by itself, since heading identifiers are in the HTML.

**Lazily loaded features** (the writer mode's editor, the chat's conversation code) are fetched with dynamic `import()`. During a rollout such a file may be missing (section 3.3), and a failed dynamic import fires no element event, so the recovery script cannot see it. The script listens for Vite's `vite:preloadError` event, fired when a dynamic import or its stylesheet fails, and reloads the page on the schedule and with the state of section 7.5. When it gives up, the feature reports that it is unavailable.

**Known gap:** a lazy import can fail long after the page loaded, for example when writer mode is entered in a tab opened before a release. The automatic reload then discards unsaved state on the page. The shared asset store (section 3.3) closes this gap, since the tab's files remain available. Once it exists, a later failure can show a notice offering a reload instead of reloading automatically.

Progressive enhancements, optional and harmless where unsupported:

- **Cross-document view transitions** (`@view-transition { navigation: auto; }`).
- **Speculation rules** to prefetch a page when a link is hovered, delivered by the `Speculation-Rules` response header rather than an inline script (section 9.2).

### 8.3 Styling the article

The frontend's stylesheets style the renderer's output (section 7.2): standard elements, the admonition markup, KaTeX's markup (KaTeX's own stylesheet, 3.5 KB compressed, part of the site's stylesheet; its fonts are downloaded by the browser only on pages that use them), and the highlighter's two theme stylesheets (section 7.3), the dark one applied under `prefers-color-scheme: dark`. Headings get a `scroll-margin-top`, so that a fragment target is not hidden under a fixed header. The stylesheets are developed against the renderer's output for the real contents (section 15).

Before the switch, the current pages rendered by the current site and by the renderer are compared as HTML trees, outside code and math, to catch anything the renderer changes or the sanitiser removes; the accepted differences are listed in the test.

### 8.4 Interactive features (later)

None changes the URL.

- **Chat:** an island outside the article. It is not part of the page's HTML: the script creates its element after the page has loaded, so clients without JavaScript, crawlers and reader modes never see it. It appears once, directly in its final state: closed on narrow screens and open on wide ones by default, then as the reader last left it during the visit. Its conversation code loads when it is open. On narrow screens it opens full screen; on wide screens it floats and stays clear of the footer. It calls the chatbot application directly, at the configured origin (section 3.7), with no proxy through the backend. The chatbot is public by design and is a separate application. Consequences:
  - the chatbot answers with `Access-Control-Allow-Origin` for the site's origin (its responsibility);
  - it speaks the standard OpenAI-compatible Chat Completions API (`POST /v1/chat/completions`, streamed as server-sent events), so any compliant chatbot implementation can replace another without a frontend change;
  - the conversation and the open or closed state are kept in `sessionStorage`, so they survive page loads within the visit;
  - the model is taken from the standard `GET /v1/models` (`data[0].id`), and its name is shown in the chat's information tooltip, or a "not available" text when the request fails;
  - the persona instructions (who the assistant speaks about) belong to the chatbot application. Until it provides them, the island sends them as the first system message, as today.
- **Search:** an overlay; results come from `GET /api/search` (section 10).
- **Writer mode:** a toggle on the page. Collaborative editing on the markdown text (CodeMirror, Yjs), loaded only when the mode is entered. Its preview goes through the backend's `POST /api/render` (section 10) to the same renderer as the pages, with updates throttled while typing.
- **Comments and live updates:** loaded after the page has loaded. A live connection (WebSocket) opens after the page has loaded and closes on `pagehide`, so that the browser's back/forward cache keeps working.

### 8.5 Interface strings

Interface strings (navigation labels, the breadcrumb label, the language switch's label and the per-language "read in" links, the footer's labels, the error pages' titles, text and links (invalid address, missing page, translation only), the chat's title, greeting, placeholder, button, error and "not available" texts, the draft banner, the copy button's label, the site description, the `og:locale` value) live in one catalogue in this repository, in English and French. The build compiles it into the template (the `strings` dictionary of section 6.4), into the islands, and into the renderer (the labels of section 7.2). The backend's locale files retire.

The backend handles languages only as codes (`en`, `fr`, ...). Everything shown to readers about a language belongs to the catalogue: its name (written in that language, such as "Français"), its `og:locale` value and the interface translations. A code that the catalogue lacks fails the backend's startup render, so a language is added completely or not at all: the code in the backend's supported list, the catalogue entries in the frontend, then the content.

### 8.6 Budget

CI fails when the initial JavaScript of a page exceeds **30 KB gzipped** (excluding lazily loaded features). The budget is revisited deliberately, never raised silently.

### 8.7 Screen sizes

Phones and desktops are equally important. Styles adapt with media queries; the stylesheet loads in `<head>` before the first paint, so the right layout applies from the first frame. Components with distinct small-screen behaviour:

- **Navigation:** fits or collapses into a menu built without JavaScript (`<details>` or the `popover` attribute), so it works before and without the script.
- **Language switch:** every other supported language is listed; a language in which the page does not exist is shown greyed out and is not a link.
- **Breadcrumbs:** the parent only, as a back link, on narrow screens; the full trail on wide ones.
- **Chat:** full screen when open on narrow screens (section 8.4).
- **Wide content** (code blocks, tables, equations): scrolls horizontally inside its own box; the page itself never scrolls sideways.
- **Images:** never wider than their container.
- **Touch targets:** at least 44 CSS pixels.

The current styles (reading column width, tables, blockquotes, code, admonitions) are the starting point of the visual design.

## 9. Security

### 9.1 Injection

- Template values are escaped by Jinja's autoescaping. JSON-LD is serialised with `|tojson`, which escapes `<`, `>`, `&` and `'`.
- The template uses `|safe` on exactly one value, `page.html`, which the renderer has sanitised (section 9.3). No other page data is ever marked safe.

### 9.2 Content Security Policy

The policy has two parts, because a policy delivered in a `<meta>` element cannot set `frame-ancestors`, and because the chatbot's origin is known to the frontend, not to the backend.

**Page policy:** written by the frontend build into the template, as the first element after `<meta charset>`. The build computes the hash of the recovery script (section 7.5) from the exact text it inserts, so the two cannot drift:

```
default-src 'self';
script-src 'self' 'sha256-<hash of the recovery script>';
style-src-elem 'self';
style-src-attr 'unsafe-inline';
img-src 'self';
font-src 'self';
connect-src 'self' __CHATBOT_ORIGIN__;
form-action 'self';
object-src 'none';
base-uri 'none'
```

**Header policy:** sent by the backend and the frontend container on every response:

```
frame-ancestors 'none'
```

A browser enforces every policy it receives, so the header contains **only** `frame-ancestors`. Adding `script-src` or `default-src` to it would block the recovery script despite its hash. A test enforces this.

- **Scripts:** files from the site, plus the recovery script by its hash. `'unsafe-hashes'` and `'strict-dynamic'` are not used (`'strict-dynamic'` would disable `'self'`). JSON-LD is data and is never executed.
- **Style attributes** (`style-src-attr 'unsafe-inline'`): KaTeX positions every part of a formula with `style` attributes. Allowing them is low-risk (they cannot run script) and keeps stylesheets and `<style>` elements restricted to the site's own files.
- **Connections:** the site and the chatbot (section 8.4). The chatbot's origin is a placeholder filled at deployment (section 3.7).
- **Images:** the site and, once media move, the object storage origin. No arbitrary `https:` origins, so raw HTML cannot load third-party tracking images.
- **No `data:` URLs:** Vite's `assetsInlineLimit` is set to `0`, so no asset is inlined, and the policy allows none.
- **Speculation rules** come from a response header, so no further inline-script exception is needed.
- **Development:** the Vite development server needs a relaxed policy; it applies only there.
- **Responses that are not HTML pages** (static files, markdown, the API) carry the header policy only.

### 9.3 Sanitising the rendered HTML

The renderer sanitises **the whole rendered article**, not only the raw HTML the author wrote: comrak's options produce attributes too (its link attributes would pass event handlers and `javascript:` links). It uses **ammonia**, with an explicit allowlist derived from the markup of section 7.2 and the current contents. Highlighted code uses classes only, so it is sanitised like the rest of the article.

**Trusted fragments.** KaTeX's output and the copy buttons need markup that authors must never be allowed to write (`style` on any element, `svg` for some stretchy symbols, `button`). The renderer therefore:

1. typesets each formula into a separate fragment, and leaves in its place, and at the start of each code block, a placeholder carrying a random value generated for this render;
2. sanitises the article with the allowlist, in which `style`, `svg` and `button` are not allowed;
3. replaces each placeholder with its fragment or with the copy button, in one pass.

The placeholders are inserted in the parsed document, by the renderer itself, so text in the markdown can never be taken for one, and an author cannot predict the random value.

**The allowlist:**

- the standard elements of the renderer's output and the elements the contents' raw HTML uses;
- `id` on headings only; `class` only with the values the stylesheets define (admonitions, layout blocks, highlighting, heading links); `data-lang` on `code`; `align` on `th` and `td`; no `style` attribute anywhere;
- `a` with `href` (`http`, `https`, `mailto` and relative URLs only), `title`, and `target` with the value `_blank` only; every link receives `rel="noopener noreferrer"`;
- `img` with `src`, `alt`, `title`, `width`, `height`;
- everything else is removed: scripts, event-handler attributes, `javascript:` and `data:` URLs, `form`, `input`, `button`, `textarea`, `select`, `style` elements, `iframe`, `object`, `embed`, `base`, `meta`;
- **before other authors can write:** heading identifiers written by authors must carry the `h-` prefix.

Sanitising happens once, in the renderer, before any reader receives the HTML. Today the only authors are trusted, but collaborative editing will add others, and sanitising from the start avoids a later gap. The writer mode's preview goes through the same renderer, so through the same sanitiser.

### 9.4 Access control (later)

- Reading is public. Access control covers actions (writing, deleting, previewing), enforced by the backend on API requests with an OpenID Connect session. The sign-in flow starts from an action in the island.
- **The renderer performs no access control.** It is reachable only from inside the unit (section 3.2), so every request it receives comes from the backend, which has already checked the caller.
- Pages are never placed behind a redirect to a sign-in page at the proxy, because link-preview fetchers and search engines would then index the sign-in page.

## 10. API

Version 1 is small; it grows with the features.

| Endpoint | Purpose | Notes |
|---|---|---|
| `GET /api/search?q=…` | Site search | JSON. `X-Robots-Tag: noindex`. Scans the published pages at first; later the database's full-text search (per-language configuration), through the content source (section 3.4) |
| `POST /api/render` (later) | Writer mode preview | Restricted to signed-in writers (section 9.4) and rate-limited per user. The backend checks the caller, then forwards the markdown (at most 512 KB) to the renderer (section 6.5) and returns its HTML. The preview is therefore rendered exactly like the published page |

Later: comments, sessions, live updates and collaborative editing (WebSocket). The API is covered by the contract version (section 6.1): a breaking change to it is a major contract change.

`robots.txt` must not disallow `/api/` or `/static/`.

FastAPI's interactive documentation is off in production (`WEBSITE_API_DOCS`, section 3.6).

## 11. Versioning

- **The contract** (template context, renderer interface and API) has its own version, `major.minor`, declared by the template (section 6.1); the renderer ships with the template (section 6.5). The markdown dialect the renderer accepts is part of it: removing or changing a syntax the contents use is a major change.
- **Both packages** follow semantic versioning. A change of contract major is a major release of both. A compatible contract addition is a minor release of the side that adds it. A release with no interface change is a patch.
- **The deployment** pins exact versions of the images: the backend's, and one tag for the frontend's two images (section 3.2). A pair is compatible when the backend supports the contract version declared by the template, which the backend checks at startup.

## 12. Link previews and search engines

Requirements the template and the backend meet together:

- **Tags:**
  - `<title>`, meta description, canonical;
  - `hreflang` for every language in which the page is published, plus `x-default`, the version for readers of any other language: the English page, or the French one when there is no English page. It is never the URL without language, whose redirect sends a crawler (no `Accept-Language`) to English, a `404` for a page that exists only in French;
  - Open Graph: `og:type`, `og:title`, `og:description`, `og:url`, `og:site_name`, `og:locale` (`en_CA`, `fr_CA`), `og:locale:alternate`, and `og:image` with `:width`, `:height`, `:alt`, `:type`;
  - `twitter:card` (`summary_large_image`);
  - JSON-LD for every published page whose `type` is not `WebPage`, with that type, headline, author, `published` date, and the `updated` date and image when present (section 6.3);
  - JSON-LD `BreadcrumbList` when the page has breadcrumbs, so search results show the path by title.
- **Attribute syntax:** double quotes, `property="og:…"`. Metadata sits early in `<head>`.
- **Preview images:** 1200×630, PNG or JPEG, under 300 KB, absolute HTTPS URL, a new URL when the image changes (fetchers cache by URL). No SVG.
- **`sitemap.xml`:** lists every page in each language it is published in, drafts excluded, with its alternates and `lastmod` (section 3.4). `robots.txt` points to it.

## 13. Media

Content media move to object storage later.

- **Public media** keep stable URLs, because preview fetchers cache images by URL.
- **Static files** of past releases can share the same storage (section 3.3).

## 14. Testing

| Test | Checks |
|---|---|
| Contract | The template renders against every fixture context under `StrictUndefined` (frontend CI), and against the backend's built-in context at startup. The hash in the page policy matches the inline script in the rendered output |
| Content corpus | The frontend's CI renders every page of website-contents with the renderer and compares the result with the committed output, so a dependency update or a dialect change that alters an article shows in its pull request. A reference page also exercises every row of section 7.2, code containing `$` and backticks, prose with dollar amounts, and invalid TeX |
| Content source | A saved file is seen at the next request; a page added, moved or removed; a new revision switched in while requests run; an unchanged file is neither read nor rendered again |
| Front matter | Each rule of section 6.3, and the message that names the file and the field; an invalid page answers `404` and the others are served; a page whose image is missing is served without it |
| Drafts | Banner and `noindex`; absent from the sitemap, the search, and the language switch and `hreflang` links of its translation |
| Renderer interface | Both CIs test `POST /render` as described in section 6.5: the size limit (`413`), the time limit (`503`, then the next render succeeds), an unknown language (`400`), labels in each language, the heading identifier rule (section 7.2) |
| Adversarial inputs | The frontend's CI renders a set of pathological inputs at the size limit (section 7.3); each finishes well under the time limit |
| One KaTeX version | The KaTeX release katex-rs follows equals the version of the `katex` package that provides the stylesheet and fonts |
| KaTeX parity | Every formula of the contents and of the reference page is typeset by katex-rs and by KaTeX (that package), and the two are compared as DOM trees |
| Sanitiser | Scripts, event handlers, `javascript:` URLs and forbidden elements are removed, whether written as raw HTML or as author attributes; a `style`, `svg` or `button` written by an author is removed while KaTeX's output and the copy buttons survive; classes outside the allowlist are removed; text resembling a placeholder stays text; the raw HTML patterns of the contents survive; `target` keeps its value and links gain `rel` |
| Markup | Rendered fixtures pass an HTML validator, with `align` on table cells as the one accepted finding |
| Size budget | Section 8.6 |
| Migration parity | The current pages, current site against renderer, before the switch (section 8.3) |
| Browser smoke test | A fixture page, served with the production headers and policy, loads in a headless browser, shows the article, scrolls to a fragment, and logs no console errors or policy violations |
| No JavaScript | The same page with scripting disabled shows the frame and the rendered article, with typeset math and highlighted code |
| Skew recovery | With the entry script returning `404` once, the page reloads and the chat appears. With it always missing, the article and navigation stay intact and the page stops reloading after 5 s. A failed lazy import follows the same schedule. No policy violation is logged |
| Header policy | Page responses carry a header policy containing only `frame-ancestors` |
| Frontend configuration | The init step fills every placeholder, and fails on a missing or invalid value |
| Screen sizes | The smoke test also runs at a phone width (390 px): no horizontal page scroll, navigation reachable, chat closed |
| Routing | Normal-form redirects, ignored query strings, `HEAD`, each URL rule (`400`, in the path's language, or the preferred one without it, and never showing the path), a trailing `...` removed, health endpoints |

## 15. Development

- **Frontend alone:** the Vite development server with fixture contexts whose `page.html` comes from the renderer, run locally on the contents, through a small Jinja preview script, so the template, the stylesheets and the renderer can be worked on together without the backend.
- **Together:** a backend development mode that loads the source `index.html`, renders it with real data and a local renderer (`WEBSITE_RENDERER_URL`), and proxies `/static/` and the hot-reload WebSocket to the Vite development server.

## 16. Migration

1. **This document** is reviewed and merged.
2. **Frontend:** scaffold (Vite, Preact, the template, the string catalogue, fixtures, CI with the contract test and the budget); the renderer (section 7) with its interface, sanitiser and tests; the article stylesheets against the renderer's output; the chat island (replacing the current chat widget); then the visual design. Both images built on every release.
3. **Backend:**
   - the content source (section 3.4): the object that serves pages, front matter with `python-frontmatter` and a pydantic model, and the command that checks a directory (section 6.3);
   - the renderer client (section 6.5); markdown2, Pygments and latex2mathml leave the backend;
   - a page handler that fills the template with the version 1.0 context;
   - content negotiation, `sitemap.xml` and `robots.txt`;
   - the startup checks;
   - the header policy (section 9.2);
   - forwarded headers trusted only from the proxy;
   - the health endpoints, `HEAD`, the URL rules answering `400`, and `WEBSITE_API_DOCS`;
   - removal of the old templates, the locale files, the chat widget and the service URL variables.
4. **Contents:**
   - the admonitions ported to `> [!TYPE] Title` (21 occurrences), and the two hand-written HTML admonitions (the DNS-01 article) to native ones, by a script; their types map to GitHub's five (hint to tip, attention to warning, danger and error to caution);
   - raw HTML replaced by author attributes where possible (images, links that open in a new tab), and styled blocks by layout blocks (`::: center`, `::: link-row`);
   - dollar amounts written `\$`;
   - front matter (section 6.3): `scope` removed; `type: BlogPosting` on articles and `type: WebPage` on every other page; on articles, a `description` and the `published` date, taken from the git history;
   - the front matter check in the CI;
   - the page that documents the markdown syntax rewritten for the new renderer;
   - `short_title` on section pages, whose titles are long.
5. **Deployment:** the unit described in section 3.2, renderer included, with its probes (section 3.8) and network policy, on a pre-production environment first.
6. **Switch:** after the parity review and the preview checks (link preview debuggers, a no-JavaScript fetch, an agent fetch).

## 17. Open questions

1. **A site-wide default preview image:** which design?
2. **Writer mode:** should the device remember the toggle per page (local storage)? The default is no.
3. **Language preference:** a reader who switches to French and then follows an unprefixed link is redirected by `Accept-Language` again. Accept this, or remember the choice in a cookie?
