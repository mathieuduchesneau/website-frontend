# Website frontend: design

- **Status:** proposal, for review
- **Scope:** the browser side of the website, and its contract with the backend ([website](https://github.com/mathieuduchesneau/website))

## 1. Summary

The website becomes two cooperating parts:

- **The backend** (FastAPI, Python) owns content and data. It resolves URLs, authorises actions, reads each page's markdown and metadata, converts the markdown into sanitised HTML, and fills an HTML template with them.
- **The frontend** (this repository: TypeScript, Preact, Vite) owns presentation. It provides that HTML template, the stylesheets, and a small script that enhances the page and adds the interactive features.

Converting markdown to HTML changes the format of the content, not its presentation: the HTML carries the structure the author wrote (headings, lists, code, emphasis), and how it looks is decided by the frontend's template and stylesheets, apart from the `style` attributes the content itself carries (section 6.5).

**The frontend is the glue.** The backend is one application among others that the reader's browser talks to; it knows nothing about the others (the chatbot, the external services). The frontend connects them: its template links to them, its islands call them, and its security policy allows them, from configuration supplied at deployment (section 3.7).

Every page is a real document with a clean URL. Each page response contains the site's frame (header, navigation, language switch, footer), the page's metadata (for link previews and search engines) and the article itself, as HTML. Every reader, with or without JavaScript, human or crawler, receives the complete article in the first response. The interactive features (comments, live updates, the writer mode, search, the chat) live in client-side components mounted on the page, called "islands" (section 8.4).

## 2. Goals, non-goals and costs

### Goals

1. **One renderer, on the server.** The backend converts markdown to sanitised HTML. The writer mode's preview uses the same renderer through the API (section 10), so there is never a second renderer.
2. **Clean URLs.** A path to a page plus an optional `#fragment`. No query strings and no actions (such as `/edit`) in URLs. A query string on a page request (tracking parameters on a shared link) is ignored and never appears in canonical URLs.
3. **Real pages.** Every link is an ordinary page load. Back, forward, new tabs and bookmarks work natively.
4. **Previews and search.** Link previews (LinkedIn, Teams, Slack, Discord, Messages, ...) show a title, description and image. Search engines and AI assistants read the article text in the HTML.
5. **Small and fast.** The article needs no JavaScript. Initial JavaScript stays within a size budget enforced in CI, and heavy features (the editor) load only where they are used.
6. **Clear ownership.** The backend can change without touching presentation, and the frontend can change without touching the backend, within a versioned contract that includes the vocabulary of the rendered HTML (section 6.5).
7. **Every screen size.** Phones and desktops are equally important. One HTML document per page, adapted to the screen by CSS alone (section 8.7). The backend never detects devices, and the page layout is not decided by JavaScript.

### Non-goals

- A single-page application with a client-side router.
- Rendering articles in the browser, or a second markdown renderer.
- Serving article text to model-training crawlers specifically. The target is people who look the author up through search engines and AI assistants.

### Accepted costs

- **Two release pipelines and a version pair** to manage, for a site with one author. This buys independent ownership of the two parts.
- **The rendered HTML is part of the contract.** The frontend's stylesheets depend on the markup the backend's renderer emits, including the syntax highlighter's class names (section 6.5). A change of renderer or highlighter is a contract change.
- **The writer mode's preview depends on the backend.** Each preview is an API call (section 10), so it needs the network: tens of milliseconds for a typical page, a few hundred for a very long one.

## 3. Architecture

### 3.1 Parts

| Part | Owner | Produces |
|---|---|---|
| Backend | website | Page responses (template + data + rendered article), content media (`/assets/`), the JSON API, `sitemap.xml`, `robots.txt`, health endpoints |
| Frontend | website-frontend | The page template (`index.html`, Jinja), static files (JS, CSS, fonts, icons), the interface strings, and the links to other applications |
| Contents | website-contents | Markdown pages with front matter, media |

### 3.2 Deployment unit

The backend and the frontend ship as two images that run side by side in one deployment unit (a Kubernetes pod), as peers:

```
deployment unit "website"
├── init step: "template"   frontend image; writes the configured index.html into a shared scratch volume, then exits
├── sidecar:   "git-sync"   pulls website-contents every 30 s into a shared content volume
├── container: "backend"    backend image; reads the template and the content volume
└── container: "frontend"   frontend image; a static file server (nginx, unprivileged) for /static/
```

- **git-sync** (a native sidecar, as today) publishes each new revision by switching a `current` symbolic link to a complete checkout, so the backend never sees a half-written tree. The backend rebuilds its content index when that link changes (section 3.4).
- The init step fills the template's configuration placeholders (section 3.7) while copying it.
- The init step runs to completion before both containers start, so the template is always present when the backend starts. The backend needs no retry logic.
- The scratch volume lives and dies with the unit. Every new unit starts with the template of the frontend image it runs.
- The backend serves no JavaScript or CSS. The reverse proxy sends `/static/` to the frontend container and everything else to the backend.
- The static file server does not serve `index.html` (the raw template). It sends the security headers of section 5.3 on every response, errors included, and never marks a `404` as immutable.

### 3.3 Releases and rollouts

Static file names are hashed, so a page always asks for the exact files of the build that produced it. Two situations can make a page ask for files its unit does not have:

- **During a rollout (version skew)**, the old and the new unit both serve traffic for a few seconds. A page from one release can request its files from a unit of the other release and receive `404`. A page opened before a release can also request a lazily loaded file after the old unit is gone. Draining and surge settings shorten the window but cannot close it: a rollout that adds the new unit before removing the old one has two healthy units by design.
- **After a release**, a browser revalidating a cached page could keep it if the server answered `304 Not Modified` for unchanged markdown.

Rules:

1. **A skewed page stays readable, and recovers its features.** The article and the frame are in the HTML, so a missing file never hides content. A small inline script reloads the page until the page and its files match, so the chat and the other features come back (section 7.3); lazily loaded files recover as described in section 8.2.
2. **The `ETag` of a page is a hash of the response body.** Anything that changes the page (the content, a translation added, an ancestor's title, the template, a renderer or dependency update) changes the `ETag`, so browsers fetch the new page. Computing it is cheap, since the article HTML is cached.
3. **Rollouts add the new unit before removing the old one**, and the new unit receives traffic only once ready (section 3.8).

**Later, an additive technique: a shared asset store.** Once media move to object storage (section 13), CI also uploads each release's static files to an append-only bucket, before the deployment changes. The frontend container serves its own files first and falls back to the bucket for files of other releases, on the same origin, so the security policy is unchanged. A page then finds its files on any unit. Serving local files first also keeps the bucket's expiry rule from affecting files the current release still uses.

### 3.4 Content source

The backend reads content through a single interface: list the pages (language, path, metadata, last update) and get one page. The page handler, `page.languages`, `sitemap.xml` and `/api/search` use only this interface.

- **Today:** the markdown files, indexed in memory at startup and rebuilt when git-sync switches to a new revision (the backend checks the `current` link's target at most every few seconds). The rebuild happens off the request path; requests keep using the previous index until the new one is complete.
- **Rendered HTML** is produced during the index rebuild, off the request path, and kept with the index; a page is rendered once per content revision and process, never on a request. Rendering is CPU-bound, so it runs outside the server's event loop (in a thread).
- **Media** (`/assets/`, and the image dimensions of section 6.3) are read from the same content tree, outside this interface, until they move to object storage (section 13).
- **Later:** the database. Replacing the source changes no URL, response or template variable.
- **`sitemap.xml`** is generated from the interface, kept in memory, rebuilt when content changes, and served with an `ETag`. `lastmod` comes from each page's `updated` value, never from the current date.

### 3.5 Page request

```
browser ──GET /en/blog/post──▶ reverse proxy ──▶ backend
                                                 1. resolve path
                                                 2. read markdown + front matter
                                                 3. render and sanitise the markdown (cached)
                                                 4. render the template with data
browser ◀──── HTML: frame, <head> metadata, article ────┘
browser ──GET /static/index-3f9a2c.js (cached)──▶ frontend container
browser: the script enhances the article and mounts the interactive features
```

### 3.6 Backend configuration

| Variable | Status | Meaning |
|---|---|---|
| `WEBSITE_TEMPLATE_FILE` | new | Path of the built template, e.g. `/template/index.html` in the deployment unit. The backend refuses to start if it is missing |
| `WEBSITE_ORIGIN` | new | The site's origin, e.g. `https://example.com`; the source of every absolute URL (section 4) |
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
| backend | `GET /healthz/ready`: `200` once the template has passed the startup checks (section 6.1) and the content index is built | `GET /healthz/live`: `200` while the process serves requests |
| frontend | `GET /healthz` on nginx: `200` | same |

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
- Fragments (`#section`, later `#comment-42`) address parts of a page. Heading identifiers are in the rendered HTML (section 6.5), so the browser scrolls to a fragment natively, without JavaScript.
- Pages answer `HEAD` like `GET`, without a body.
- `/static/` is the frontend's prefix (Vite `base`), distinct from `/assets/`, which already serves content media.
- The site's absolute URLs (canonical, Open Graph, sitemap) are built from a configured origin (`WEBSITE_ORIGIN`, section 3.6), never from the request's `Host` or `X-Forwarded-*` headers. The backend trusts forwarded headers only from the reverse proxy.

## 5. The page response

### 5.1 Status codes

| Case | Status | Template data |
|---|---|---|
| Page found | `200` | Full page |
| Path without language, page exists in either language | `307` to the preferred language | n/a |
| Path not in normal form, page exists | `307` to the normal form | n/a |
| Path longer than 256 characters or deeper than 5 segments | `404` | `page.kind = "not_found"` |
| Page missing, translation exists | `404` | `page.kind = "not_found"`, with links to the languages where the page exists |
| Page missing (with or without language in the path) | `404` | `page.kind = "not_found"` |

- The redirect always uses the language preferred by `Accept-Language`, even when the page exists only in the other language. The reader then receives the `404` with a link to the translation, and chooses.
- Every page is public. A page whose `scope` is not `public` answers `404`, like a missing page, and is left out of every listing. Drafts are an open question (section 17).
- **Normal form** (as today): lowercase; no trailing or repeated slashes; no `index` segment (`/en/blog/index` becomes `/en/blog`); characters other than letters, digits, `-` and `/` are removed. A query string is ignored (section 2).
- These rules keep the current behaviour, with three changes: non-public pages answer `404` instead of `403`, over-long or over-deep paths answer `404` instead of `500`, and `HEAD` is answered instead of `405`.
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

- A missing page requested as markdown returns `404` with a short plain-text body. Requested as HTML, it renders the template (section 5.1).
- The HTML response also carries `Vary: Accept`. Each representation has its own `ETag`.
- HTML pages advertise the markdown representation with `<link rel="alternate" type="text/markdown" href="…">`, pointing to the same URL.
- Coding agents request markdown first. Browsers, and the chat assistants tested, request HTML.

### 5.3 Headers

**Caching**

| Response | `Cache-Control` | Reason |
|---|---|---|
| Pages (`200`, `404`, HTML or markdown) | `no-cache`, with the `ETag` of section 3.3 | Content can change at any time under the same URL. The browser keeps a copy and revalidates it on every use; an unchanged page costs a `304` with no body. |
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

The backend passes data and the rendered article only. All other markup, including every `<meta>` tag and the site's frame, belongs to the template.

### 6.2 Context, contract version 1.0

- Every key is always present. Optional values are `None`, never absent, so that tests such as `{% if page.image %}` work under `StrictUndefined`.
- All URLs are absolute unless stated.
- All text is plain text; the template escapes it. The one exception is `page.html`, which is sanitised HTML (section 9.3).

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
| `page.kind` | `"page"` or `"not_found"` | |
| `page.lang` | `"en"` or `"fr"` | Also used for `<html lang>` and to pick interface strings |
| `page.url` | string | Canonical URL, e.g. `https://example.com/en/blog/post` |
| `page.default_url` | string | The URL without language (`https://example.com/blog/post`), used for `hreflang="x-default"`: it redirects by language |
| `page.type` | string | From front matter (`blog`, ...); `website` when absent. The template maps it to `og:type` (`article` or `website`) |
| `page.title` | string | From front matter. For `not_found`, empty: the template uses its own text |
| `page.description` | string or `None` | From front matter; the template falls back to a site description |
| `page.image` | `{url, alt, width, height, type}` or `None` | From front matter; absolute URL |
| `page.published` | ISO 8601 string or `None` | From front matter |
| `page.updated` | ISO 8601 string or `None` | From front matter |
| `page.html` | string | The page body rendered to sanitised HTML, in the vocabulary of section 6.5. Empty for `not_found` |
| `page.languages` | list of `{lang, url, exists}` | One entry per supported language, in a fixed order: the same path in that language, and whether the page exists there. The requested language is `page.lang`. The template derives the `hreflang` links (entries that exist), the links of the `404` page (other entries that exist) and the language switch (every other entry) from this list, so adding a language changes no variable |
| `page.breadcrumbs` | list of `{label, url}` | The page's ancestors that exist as pages, from the top of the tree down to the page itself (last entry). Empty when the page has no such ancestor, and for `not_found` |

Rules:

- The interface strings (navigation labels, the language switch, error page text) are not part of the context. They live in the frontend (section 8.5).
- Adding an optional variable is a minor change. Removing, renaming or changing the meaning of a variable is a major change.
- The frontend repository holds fixture contexts: one per `page.kind`, both languages, with and without optional values. Their `page.html` values come from the backend's reference rendering (section 6.5). CI renders the template against each fixture under `StrictUndefined`.

### 6.3 Front matter

Current fields are `type`, `scope` and `title`. Every page is public; a non-public `scope` answers `404` until drafts are decided (section 17). Version 1.0 adds optional fields:

```yaml
---
scope: public
type: blog
title: Giving MLflow a guest user
short_title: MLflow guest user
description: How a read-only guest account lets visitors explore an MLflow server.
image: /assets/png/mlflow-guest-cover.png
image_alt: The experiments page, seen as the guest user
published: 2026-12-20
updated: 2026-12-22
---
```

The backend resolves `image` to an absolute URL and supplies its dimensions and type (read once from the file and cached).

`type: blog` marks articles and the section pages that introduce them; both receive article metadata (section 12). Metadata fields without a value, such as a missing `published`, are omitted rather than sent empty.

`short_title` is a shorter form of the title, for places with little room, such as breadcrumbs. When absent, `title` is used.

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
<!DOCTYPE html>
<html lang="{{ page.lang }}">
<head>
  <meta charset="utf-8">
  {# The build writes the page policy and the recovery script here (sections 7.3 and 9.2). #}
  <meta http-equiv="Content-Security-Policy" content="default-src 'self'; script-src 'self' 'sha256-…'; …; connect-src 'self' __CHATBOT_ORIGIN__; …">
  <script>{% raw %}/* recovery script, minified, inserted by the build */{% endraw %}</script>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" href="/static/favicon.ico">
  {% if page.kind == "page" %}
  <title>{{ page.title }}{% if site.name not in page.title %} · {{ site.name }}{% endif %}</title>
  <meta name="description" content="{{ page.description or t.site_description }}">
  <link rel="canonical" href="{{ page.url }}" vite-ignore>
  <link rel="alternate" type="text/markdown" href="{{ page.url }}" vite-ignore>
  {% for l in page.languages | selectattr("exists") %}
  <link rel="alternate" hreflang="{{ l.lang }}" href="{{ l.url }}" vite-ignore>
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
  {% set ld = {"@context": "https://schema.org", "@type": "BlogPosting",
               "headline": page.title, "mainEntityOfPage": page.url, "inLanguage": page.lang,
               "author": {"@type": "Person", "name": site.name, "url": site.origin}} %}
  {% if page.published %}{% set _ = ld.update({"datePublished": page.published}) %}{% endif %}
  {% if page.updated %}{% set _ = ld.update({"dateModified": page.updated}) %}{% endif %}
  {% if page.image %}{% set _ = ld.update({"image": page.image.url}) %}{% endif %}
  <script type="application/ld+json">{{ ld | tojson }}</script>
  {% endif %}
  {% else %}
  <title>{{ t.not_found_title }} · {{ site.name }}</title>
  <meta name="robots" content="noindex">
  {% endif %}
  <meta name="chatbot-origin" content="__CHATBOT_ORIGIN__">
  <script type="module" src="/src/main.ts"></script>
</head>
<body>
  <header>
    {# real links: site name (home), Blog, __GRAFANA_URL__, __MLFLOW_URL__ #}
    <nav aria-label="{{ t.languages }}">
      {% for l in page.languages | rejectattr("lang", "equalto", page.lang) %}
      {% if l.exists %}<a href="{{ l.url }}" hreflang="{{ l.lang }}" lang="{{ l.lang }}">{{ l.lang }}</a>
      {% else %}<span aria-disabled="true" lang="{{ l.lang }}">{{ l.lang }}</span>{% endif %}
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
    <article id="article">{{ page.html | safe }}</article>
    {% else %}
    {% set elsewhere = page.languages | rejectattr("lang", "equalto", page.lang) | selectattr("exists") | list %}
    {% if elsewhere %}
    <h1>{{ t.translation_only_title }}</h1>
    <p>{{ t.translation_only_text }}</p>
    <ul>{% for l in elsewhere %}<li><a href="{{ l.url }}" hreflang="{{ l.lang }}" lang="{{ l.lang }}">{{ t.read_in[l.lang] }}</a></li>{% endfor %}</ul>
    {% else %}
    <h1>{{ t.not_found_title }}</h1>
    <p>{{ t.not_found_text }}</p>
    <p><a href="/{{ page.lang }}/home">{{ t.back_home }}</a></p>
    {% endif %}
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

### 6.5 Rendered HTML vocabulary

`page.html` is part of the contract. The frontend's stylesheets rely on this markup, and only on this markup:

| Content | Markup |
|---|---|
| Ordinary markdown (headings, paragraphs, lists, emphasis, links, images, block quotes, tables, strikethrough, inline code) | Standard HTML elements |
| Heading identifiers | `id="h-{slug}"` on each heading, the slug derived from the heading text; the prefix avoids collisions with page elements and `document` properties |
| Admonitions (`!!! type`, `!!! type "Title"`, or `!!! type ""` for no title; body indented by four spaces) | `<aside class="admonition {type}"><strong>{Type}</strong><em>{Title}</em>…body…</aside>`, the current markup, for every type: note, tip, hint, important, attention, caution, warning, danger, error. Bodies may contain any markdown, including lists and code |
| Fenced code blocks in a known language | `<div class="codehilite"><pre><span></span><code>…</code></pre></div>`, with tokens wrapped in `<span class="{token}">` using **Pygments token classes** (`k` keyword, `nf` function name, `s2` string, ...) |
| Code without a language, or indented | A bare `<pre><code>…</code></pre>`, with no wrapper and no token classes |
| Code in a language Pygments does not know | `<pre><code class="language-{name}">…</code></pre>`, without token classes |
| Math | MathML, rendered natively by browsers: `$$…$$` gives `<math display="block">` (inside the paragraph when it is not separated by blank lines), `$…$` gives `<math display="inline">`. A `$` followed by a digit or a space is never math, so "$5 and $6" stays text |
| Tables with aligned columns, ordered lists not starting at 1 | `style="text-align:…"` on `th` and `td`; `start` on `ol` |
| Attributes written by the author (`{target="_blank"}` after a link, `{width="50%"}` after an image, `{.name}` before a block) | The attribute on the element, within the sanitiser's allowlist (section 9.3); this covers what the contents previously needed raw HTML for |
| Raw HTML written by the author | Kept as written, within the sanitiser's allowlist (section 9.3) |

- **Pygments' class vocabulary** is stable and documented. The frontend's code colours are a stylesheet for these classes, generated from a Pygments style (`pygmentize -S <style> -f html`) or written for the token families; the current theme is the starting point.
- **Reference rendering:** the backend's CI renders a reference page that exercises every row of this table (every admonition type, code in each language the content uses, code without a language and in an unknown language, code containing backticks and `$`, an aligned table, block and inline math, prose with dollar amounts, author attributes, the raw HTML patterns of the content) and publishes the result. The frontend uses it as a fixture to develop and test its stylesheets. A dependency update that changes the output fails the backend's comparison test before it reaches production.
- **Versioning:** a change to this vocabulary, such as another syntax highlighter or a different admonition markup, is a major contract change (section 11).

## 7. Rendering

### 7.1 Renderer

The backend renders with **markdown-it-py** and the official plugins of the same project (`mdit-py-plugins`, Executable Books). Each feature the contents use is native to the parser or one of these plugins:

| Feature | Provided by |
|---|---|
| CommonMark (paragraphs, lists including lists directly after a paragraph, emphasis, links, images, block quotes, code, hard breaks, escapes) | markdown-it-py core, `commonmark` preset |
| Tables (with column alignment), strikethrough | Core rules `table` and `strikethrough`, enabled on the `commonmark` preset (the `gfm-like` presets also enable automatic linking, which is not wanted) |
| Front matter | `front_matter_plugin`; the YAML is parsed with a safe loader |
| Admonitions | `admon_plugin`, rendered through its `render` hook to the markup of section 6.5 |
| Syntax highlighting | The `highlight` option with `highlight_verbatim=True`, calling Pygments' `HtmlFormatter(cssclass="codehilite", wrapcode=True)` |
| Math | `dollarmath_plugin(allow_space=False, allow_digits=False, double_inline=True)`, rendered to MathML by `latex2mathml`; an invalid formula is shown as its source instead of failing the page |
| Heading identifiers | `anchors_plugin(min_level=1, max_level=6)` with an ASCII slug function and the `h-` prefix; duplicates get `-1`, `-2` |
| Author attributes | `attrs_plugin` and `attrs_block_plugin` |
| Sanitising | `nh3` (section 9.3) |

- **Versions:** `markdown-it-py>=4.4.0` and `mdit-py-plugins>=0.8.0`, pinned exactly in the lock file. Releases can change the output, so the reference rendering (section 6.5) and the parity corpus (section 8.3) run on every dependency update.
- **The admonition renderer** depends on the plugin's token structure; a test covers it.
- **CommonMark differences from the previous renderer**, none used by the contents today: an ordered list that does not start at 1 cannot interrupt a paragraph; underscores inside words (`snake_case`) are not emphasis; `markdown="1"` inside an HTML block is not supported.
- **Defects of the previous renderer (markdown2) that this removes:** placeholders leaking into code that contains backticks (visible today on the MLflow article), prose with dollar amounts turned into math, a cache that grows and slows every render for the life of the process, and a page failure on an empty formula.

On the current contents, after the syntax port of section 16, the output is identical to today's except for the MLflow fix, HTML comments, and small layout-equivalent changes on three pages (verified December 2026). It is also about six times faster, and linear in input size.

The rendered HTML is produced during the index rebuild (section 3.4). The same function serves pages and the writer mode's preview (section 10), so both always agree.

### 7.2 Without JavaScript, and when the script fails

The article is in the HTML, so:

- **clients without JavaScript** see the full rendered article inside the normal frame;
- **agents and crawlers** read it as ordinary page content. In a live test (December 2026), ChatGPT's fetcher read page HTML without running JavaScript, claude.ai's browser rendered pages like a human, and a coding agent requested `text/markdown` (section 5.2); all of them receive the article;
- **a script that fails to load** (version skew, a blocked file) or fails at run time never hides the article, the navigation or fragment links. The interactive features, the chat first among them, are restored by the recovery script (section 7.3).

### 7.3 Recovery from skew and asset failures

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
- No markdown renderer, sanitiser or math library in the browser: the article arrives rendered.
- No client-side router: pages are real documents.

### 8.2 Script lifecycle

1. **Enhance the article** in place, without changing its text: for example, an anchor link on each heading and a copy button on each code block.
2. **Mount the interactive features** the page needs (section 8.4).

The browser scrolls to `location.hash` by itself, since heading identifiers are in the HTML.

**Lazily loaded features** (the writer mode's editor, the chat's conversation code) are fetched with dynamic `import()`. During a rollout such a file may be missing (section 3.3), and a failed dynamic import fires no element event, so the recovery script cannot see it. The script listens for Vite's `vite:preloadError` event, fired when a dynamic import or its stylesheet fails, and reloads the page on the schedule and with the state of section 7.3. When it gives up, the feature reports that it is unavailable.

**Known gap:** a lazy import can fail long after the page loaded, for example when writer mode is entered in a tab opened before a release. The automatic reload then discards unsaved state on the page. The shared asset store (section 3.3) closes this gap, since the tab's files remain available. Once it exists, a later failure can show a notice offering a reload instead of reloading automatically.

Progressive enhancements, optional and harmless where unsupported:

- **Cross-document view transitions** (`@view-transition { navigation: auto; }`).
- **Speculation rules** to prefetch a page when a link is hovered, delivered by the `Speculation-Rules` response header rather than an inline script (section 9.2).

### 8.3 Styling the article

The frontend's stylesheets style the vocabulary of section 6.5, and give headings a `scroll-margin-top` so that a fragment target is not hidden under a fixed header: standard elements, the admonition markup, the Pygments token classes and MathML. They are developed and tested against the backend's reference rendering. A test corpus of the current pages, rendered by the current backend and by the new one, is compared as HTML trees before the switch, attributes included (for example `target`), to catch anything the renderer changes or the sanitiser removes; the accepted differences (section 7.1) are listed in the test. After the switch, the corpus's new output is committed and the comparison stays as a regression test for dependency updates.

### 8.4 Interactive features (later)

None changes the URL.

- **Chat:** an island outside the article. It is not part of the page's HTML: the script creates its element after the page has loaded, so clients without JavaScript, crawlers and reader modes never see it. It appears once, directly in its final state: closed on narrow screens and open on wide ones by default, then as the reader last left it during the visit. Its conversation code loads when it is open. On narrow screens it opens full screen; on wide screens it floats and stays clear of the footer. It calls the chatbot application directly, at the configured origin (section 3.7), with no proxy through the backend. The chatbot is public by design and is a separate application. Consequences:
  - the chatbot answers with `Access-Control-Allow-Origin` for the site's origin (its responsibility);
  - it speaks the standard OpenAI-compatible Chat Completions API (`POST /v1/chat/completions`, streamed as server-sent events), so any compliant chatbot implementation can replace another without a frontend change;
  - the conversation and the open or closed state are kept in `sessionStorage`, so they survive page loads within the visit;
  - the model is taken from the standard `GET /v1/models` (`data[0].id`), and its name is shown in the chat's information tooltip, or a "not available" text when the request fails;
  - the persona instructions (who the assistant speaks about) belong to the chatbot application. Until it provides them, the island sends them as the first system message, as today.
- **Search:** an overlay; results come from `GET /api/search` (section 10).
- **Writer mode:** a toggle on the page. Collaborative editing on the markdown text (CodeMirror, Yjs), loaded only when the mode is entered. Its preview is rendered by the backend through `POST /api/render` (section 10), with updates throttled while typing.
- **Comments and live updates:** loaded after the page has loaded. A live connection (WebSocket) opens after the page has loaded and closes on `pagehide`, so that the browser's back/forward cache keeps working.

### 8.5 Interface strings

Interface strings (navigation labels, the breadcrumb label, the language switch's label and the per-language "read in" links, the footer's labels, both error pages' titles, text and links, the chat's title, greeting, placeholder, button, error and "not available" texts, the site description, the `og:locale` value) live in one catalogue in this repository, in English and French. The build compiles it into the template (the `strings` dictionary of section 6.4) and into the islands. The backend's locale files retire.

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
- The template uses `|safe` on exactly one value, `page.html`, which the backend has sanitised (section 9.3). No other page data is ever marked safe.

### 9.2 Content Security Policy

The policy has two parts, because a policy delivered in a `<meta>` element cannot set `frame-ancestors`, and because the chatbot's origin is known to the frontend, not to the backend.

**Page policy:** written by the frontend build into the template, as the first element after `<meta charset>`. The build computes the hash of the recovery script (section 7.3) from the exact text it inserts, so the two cannot drift:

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
- **Style attributes** (`style-src-attr 'unsafe-inline'`): existing raw HTML in the contents and markdown tables with aligned columns use `style` attributes. Allowing them is low-risk (they cannot run script) and keeps stylesheets and `<style>` elements restricted to the site's own files.
- **Connections:** the site and the chatbot (section 8.4). The chatbot's origin is a placeholder filled at deployment (section 3.7).
- **Images:** the site and, once media move, the object storage origin. No arbitrary `https:` origins, so raw HTML cannot load third-party tracking images.
- **No `data:` URLs:** Vite's `assetsInlineLimit` is set to `0`, so no asset is inlined, and the policy allows none.
- **Speculation rules** come from a response header, so no further inline-script exception is needed.
- **Development:** the Vite development server needs a relaxed policy; it applies only there.
- **Responses that are not HTML pages** (static files, markdown, the API) carry the header policy only.

### 9.3 Sanitising the rendered HTML

The markdown may contain raw HTML from the author, so the backend sanitises the rendered HTML with **nh3** (bindings to the Rust library ammonia) during the index rebuild, with an explicit allowlist derived from what the renderer and the current contents produce:

```python
TAGS = {"p", "h1", "h2", "h3", "h4", "h5", "h6", "ul", "ol", "li", "em", "strong",
        "a", "img", "blockquote", "hr", "br", "pre", "code", "s",
        "table", "thead", "tbody", "tr", "th", "td", "aside", "div", "span", "center",
        "math", "mrow", "mi", "mn", "mo", "ms", "mtext", "mspace", "mfrac", "msqrt", "mroot",
        "msub", "msup", "msubsup", "munder", "mover", "munderover", "mtable", "mtr", "mtd",
        "mstyle", "mpadded", "mphantom", "menclose"}
ATTRIBUTES = {
    "*": {"class"},
    **{h: {"id"} for h in ("h1", "h2", "h3", "h4", "h5", "h6")},
    "a": {"href", "title"},
    "img": {"src", "alt", "title", "width", "height"},
    "ol": {"start"},
    "div": {"style"}, "th": {"style"}, "td": {"style"},
    "math": {"xmlns", "display"},
    "mo": {"stretchy", "fence", "form", "accent", "lspace", "rspace", "separator",
           "largeop", "movablelimits", "minsize", "maxsize"},
    "mi": {"mathvariant"}, "mn": {"mathvariant"}, "mtext": {"mathvariant"}, "ms": {"mathvariant"},
    "mover": {"accent"}, "munder": {"accentunder"}, "mfrac": {"linethickness"},
    "mspace": {"width", "height", "depth", "linebreak"},
    "mstyle": {"displaystyle", "scriptlevel", "mathvariant", "mathsize", "mathcolor", "mathbackground"},
    "mtable": {"columnalign", "rowspacing", "columnspacing", "columnlines", "rowlines", "displaystyle"},
    "mtd": {"columnalign"}, "menclose": {"notation"},
    "mpadded": {"width", "height", "depth", "lspace", "voffset"},
}
nh3.clean(html, tags=TAGS, attributes=ATTRIBUTES,
          tag_attribute_values={"a": {"target": {"_blank"}}},
          link_rel="noopener noreferrer")
```

- `id` is allowed on headings only, and `style` on `div`, `th` and `td` only, so raw HTML cannot reuse identifiers the page or its scripts rely on;
- `target` is allowed with the value `_blank` only, and every link receives `rel="noopener noreferrer"`;
- everything else is removed: scripts, event-handler attributes, `javascript:` and `data:` URLs, `form`, `input`, `button`, `textarea`, `select`, `style` elements, `iframe`, `object`, `embed`, `base`, `meta`;
- **before other authors can write:** `style` values are restricted to a list of properties (`filter_style_properties`), so content cannot overlay the page, and heading identifiers must carry the `h-` prefix;
- nh3 is pinned and kept up to date.

The allowlist covers everything the renderer of section 7.1 emits for the current contents; the parity corpus (section 8.3) detects anything it removes.

Sanitising happens once, on the server, before any reader receives the HTML. Today the only authors are trusted, but collaborative editing will add others, and sanitising from the start avoids a later gap. The writer mode's preview (section 10) goes through the same sanitiser.

### 9.4 Access control (later)

- Reading is public. Access control covers actions (writing, deleting, previewing), enforced by the backend on API requests with an OpenID Connect session. The sign-in flow starts from an action in the island.
- Pages are never placed behind a redirect to a sign-in page at the proxy, because link-preview fetchers and search engines would then index the sign-in page.

## 10. API

Version 1 is small; it grows with the features.

| Endpoint | Purpose | Notes |
|---|---|---|
| `GET /api/search?q=…` | Site search | JSON. `X-Robots-Tag: noindex`. Scans the markdown files at first; later the database's full-text search (per-language configuration), through the content source (section 3.4) |
| `POST /api/render` (later) | Writer mode preview | Restricted to signed-in writers (section 9.4). Takes markdown (at most 256 KB), returns sanitised HTML from the renderer of section 7.1, in the vocabulary of section 6.5. Renders in a separate worker process, which is terminated after a timeout (a Python thread cannot be stopped). Rate-limited per user |

Later: comments, sessions, live updates and collaborative editing (WebSocket). The API is covered by the contract version (section 6.1): a breaking change to it is a major contract change.

`robots.txt` must not disallow `/api/` or `/static/`.

FastAPI's interactive documentation is off in production (`WEBSITE_API_DOCS`, section 3.6).

## 11. Versioning

- **The contract** (template context, rendered HTML vocabulary and API) has its own version, `major.minor`, declared by the template (section 6.1).
- **Both packages** follow semantic versioning. A change of contract major is a major release of both. A compatible contract addition is a minor release of the side that adds it. A release with no interface change is a patch.
- **The deployment** pins exact versions of both images. A pair is compatible when the backend supports the contract version declared by the template, which the backend checks at startup.

## 12. Link previews and search engines

Requirements the template and the backend meet together:

- **Tags:**
  - `<title>`, meta description, canonical;
  - `hreflang` for every language of the page plus `x-default`;
  - Open Graph: `og:type`, `og:title`, `og:description`, `og:url`, `og:site_name`, `og:locale` (`en_CA`, `fr_CA`), `og:locale:alternate`, and `og:image` with `:width`, `:height`, `:alt`, `:type`;
  - `twitter:card` (`summary_large_image`);
  - JSON-LD `BlogPosting` for `type: blog` pages, with headline, author, and the dates and image when present (section 6.3);
  - JSON-LD `BreadcrumbList` when the page has breadcrumbs, so search results show the path by title.
- **Attribute syntax:** double quotes, `property="og:…"`. Metadata sits early in `<head>`.
- **Preview images:** 1200×630, PNG or JPEG, under 300 KB, absolute HTTPS URL, a new URL when the image changes (fetchers cache by URL). No SVG.
- **`sitemap.xml`:** lists every page in each language it exists in, with its alternates and `lastmod` (section 3.4). `robots.txt` points to it.

## 13. Media

Content media move to object storage later.

- **Public media** keep stable URLs, because preview fetchers cache images by URL.
- **Static files** of past releases can share the same storage (section 3.3).

## 14. Testing

| Test | Checks |
|---|---|
| Contract | The template renders against every fixture context under `StrictUndefined` (frontend CI), and against the backend's built-in context at startup. The hash in the page policy matches the inline script in the rendered output |
| Reference rendering | The backend's CI renders the reference page (section 6.5) twice and compares both with the committed result, so non-deterministic output fails; the frontend's CI styles it |
| Sanitiser | Scripts, event handlers, `javascript:` URLs and forbidden elements are removed; the raw HTML patterns of the contents, MathML and Pygments markup survive; `target` keeps its value and links gain `rel` |
| Markup | Rendered fixtures pass an HTML validator |
| Size budget | Section 8.6 |
| Renderer parity | The corpus of current pages (section 8.3) |
| Browser smoke test | A fixture page, served with the production headers and policy, loads in a headless browser, shows the article, scrolls to a fragment, and logs no console errors or policy violations |
| No JavaScript | The same page with scripting disabled shows the frame and the rendered article |
| Skew recovery | With the entry script returning `404` once, the page reloads and the chat appears. With it always missing, the article and navigation stay intact and the page stops reloading after 5 s. A failed lazy import follows the same schedule. No policy violation is logged |
| Header policy | Page responses carry a header policy containing only `frame-ancestors` |
| Frontend configuration | The init step fills every placeholder, and fails on a missing or invalid value |
| Screen sizes | The smoke test also runs at a phone width (390 px): no horizontal page scroll, navigation reachable, chat closed |
| Routing | Normal-form redirects, ignored query strings, `HEAD`, over-long paths (`404`), health endpoints |

## 15. Development

- **Frontend alone:** the Vite development server with fixture contexts, whose `page.html` comes from the backend's reference rendering, rendered by a small Jinja preview script, so the template and stylesheets can be worked on without the backend.
- **Together:** a backend development mode that loads the source `index.html`, renders it with real data, and proxies `/static/` and the hot-reload WebSocket to the Vite development server.

## 16. Migration

1. **This document** is reviewed and merged.
2. **Frontend:** scaffold (Vite, Preact, the template, the string catalogue, fixtures, CI with the contract test and the budget), the article stylesheets against the reference rendering, the chat island (replacing the current chat widget), then the visual design. Built as an image on every release.
3. **Backend:**
   - the content source interface (section 3.4), with the rendered HTML cache;
   - markdown-it-py with its plugins replacing markdown2 (section 7.1), nh3, and the reference rendering in CI;
   - a page handler that fills the template with the version 1.0 context;
   - content negotiation, `sitemap.xml` and `robots.txt`;
   - the startup checks;
   - the header policy (section 9.2);
   - forwarded headers trusted only from the proxy;
   - the health endpoints, `HEAD`, the URL limits answering `404`, and `WEBSITE_API_DOCS`;
   - the content index rebuilt on git-sync revisions;
   - removal of the old templates, the locale files, the chat widget and the service URL variables.
4. **Contents:**
   - the admonitions ported to `!!! type "Title"` (21 occurrences), and the two hand-written HTML admonitions (the DNS-01 article) to native ones, by a script;
   - raw HTML replaced by author attributes where possible (images, centred blocks, links that open in a new tab);
   - the page that documents the markdown syntax rewritten for the new renderer;
   - `short_title` on section pages, whose titles are long.
5. **Deployment:** the unit described in section 3.2, with its probes (section 3.8), on a pre-production environment first.
6. **Switch:** after the parity review and the preview checks (link preview debuggers, a no-JavaScript fetch, an agent fetch).

## 17. Open questions

1. **Front matter:** are the proposed fields right? Should `published` be required for articles?
2. **A site-wide default preview image:** which design?
3. **Writer mode:** should the device remember the toggle per page (local storage)? The default is no.
4. **Language preference:** a reader who switches to French and then follows an unprefixed link is redirected by `Accept-Language` again. Accept this, or remember the choice in a cookie?
5. **Drafts and `scope`:** will unpublished posts exist, and does `scope` stay? To be decided with the posts model.
