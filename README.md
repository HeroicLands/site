# heroiclands.org

The Heroic Lands website — worldbuilding resources, Foundry VTT systems and modules, and occasional blog posts.

Built with [`@heroiclands/package-build`](https://www.npmjs.com/package/@heroiclands/package-build)
and deployed to Cloudflare Pages, served through Cloudflare as
`www.heroiclands.org`. This repository publishes everything outside a package
prefix; `/sohl/`, `/thalorna/` and the other package sites are built and
deployed by their own repositories and composed onto the same hostname by the
routing Worker in `worker/`. See [DEPLOYMENT.md](DEPLOYMENT.md).

## Prerequisites

Node.js **24 or newer** (see `package.json`'s `engines` field) and npm. The
site's content is authored in this repository and built by `package-build`,
which `npm ci` installs; nothing else is needed. The routing Worker's tests run
with Node alone (`cd worker && npm test`).

`npm ci` runs `prepare`, which sets `core.hooksPath` to the tracked `.githooks`
so every worktree runs the shell hooks that refuse assistant credits in commit
messages. Without `npm ci`, run `git config core.hooksPath .githooks`. The shared
No Attribution workflow checks PR titles, bodies and commit messages.

## Local Development

```bash
npm ci            # once
npm run serve     # preview at http://127.0.0.1:1313/, rebuilt and reloaded as you edit
```

Build locally into `build/site/` with the default internal site address:

```bash
npm run build
```

Select both site and CDN addresses explicitly for internal or public output:

```bash
npm run build -- --root internal.heroiclands.org
npm run build -- --root heroiclands.org
```

The selected root supplies `https://www.<root>/` and `https://cdn.<root>`.
Without an explicit `--root`, the site address defaults to the internal root
and configured `site.assets` remains in effect. An explicit root overrides
configured assets. The command only writes local output; publishing pages and
CDN assets are separate operations. Production CI explicitly selects
`heroiclands.org`.

The build renders every note, writes the blog's Atom feed, the tag pages, the
sitemap, the sitemap index and `robots.txt` naming every package site's
sitemap, and the search index. It writes selected-root navigation as `nav.json`
beside them. The build validates the committed roster projections before
rendering; it never changes those source files.

The search box searches this site and every package site whose index
`site.mergeIndexes` names. Each of those is read from `/<package>/pagefind/` on
the same origin, so the merged search works at `www.heroiclands.org`, where the
routing Worker serves every site on one hostname; `npm run serve` serves this
site alone, and its search finds this site's pages.

## Formatting and markdown checks

CI runs both checks, and the same commands run locally:

```bash
npm run format:check        # report files whose formatting differs; writes nothing
npm run format              # rewrite them in place
npm run lint:markdown       # markdownlint: document structure, and links that do not link
npm run lint:markdown:fix   # apply the fixes markdownlint can make
```

Each command covers the whole repository. Name files or directories after `--` to limit it, as in `npm run format -- content/blog`. The formatting is the shared Prettier configuration from `package-build`, and the markdown rules are its shared markdownlint rule set. `lint:markdown:fix` repairs only what markdownlint can fix mechanically and reports the rest.

## Checking the assets a build asks for

The site build emits image addresses; it never fetches them. A page can name an
image that was never uploaded and nothing fails — the page simply renders with
a dead URL behind it, which for a hero banner is a full-height blank band under
the title. Separate sources feed those addresses: a note's own art, the hero
the shared theme derives from a page's `type:`, and the image addresses
`package-build.config.yaml` hands the theme (the 404 hero) beside the brand
logo.

`npm run check:assets` reads the answer off the built site — every
`site.assets` address the rendered HTML and CSS actually request — and fetches
each one, failing on any non-200 and naming the page that asked for it:

```bash
npm run build -- --root heroiclands.org && npm run check:assets
```

It takes a build directory (default `build/site`) and `--base` /
`ASSET_BASE_URL` for the host.

The shared theme runs a complementary check of its own (`lint:banners`), but
the two answer different questions: the theme verifies the banner inventory it
declares, which it must do without knowing what any consumer's content or
config asks for.

## Content Structure

```
content/
  homepage.md        # the home page, /
  blog/              # the blog: its page (/blog/) and its posts
  projects/          # the projects page (/projects/) and each project's page
  author.md          # /author/
  license.md         # /license/
content-templates/   # Note templates. Not content — nothing here is published.
worker/              # The routing Worker (its own package.json and tests)
```

Every page is a note in package-build's format, published at
`/<type>-<shortcode>/` — `/doc-welcome/` is the `doc` note whose `shortcode` is
`welcome`. `site.sections` in `package-build.config.yaml` publishes a note at a
single-segment address of its own instead: `doc-blog` at `/blog/`, `doc-projects`
at `/projects/`, `doc-author` at `/author/`, `doc-license` at `/license/`,
`doc-sohl` at `/songofheroiclands/`, `doc-harnmaster3` at `/harnmaster3/`,
`doc-modules` at `/modules/` and `doc-reference` at `/reference/`. A section is
one segment, so the project pages cannot sit under `/projects/`, and a name that
is a package's (`sohl`, `hm3`) is never used. Each section name is also listed in
`SITE_SEGMENTS` in `worker/src/router.js`.

Setting and game-system pages are **not** here: `/sohl/` is published by
[Song-of-Heroic-Lands-FoundryVTT](https://github.com/HeroicLands/Song-of-Heroic-Lands-FoundryVTT)
and `/thalorna/` by [sohl-thalorna](https://github.com/HeroicLands/sohl-thalorna),
each onto the same hostname through the routing Worker.

## The package roster and the header navigation

`roster.mjs` is the one authored list of packages HeroicLands publishes — what
each is, which system it is for, and where the header places it. `npm run
roster` projects it into two derived files, each checked against the roster
by `npm run check:roster`:

- `data/roster.json` — the cross-link projection, resolving each package's
  prefix and the packages that depend on it.
- `static/nav.json` — the canonical public header menu, checked in for review.
  Builds derive their header and published `/nav.json` from the same roster,
  using the selected site origin. Package sites cache the published navigation
  through their build toolchain.

`site.inputs` in `package-build.config.yaml` names `utils/site-inputs.mjs`.
Package-build calls its default export with `{ config }` before writing output.
The provider checks both committed files against canonical public projections,
then returns `{ navigation, files: { "nav.json": text } }` using the effective
`config.homepage` origin. It consumes the builder's resolved inputs rather than
reading CLI arguments or deriving hosts itself. `utils/roster-projections.mjs`
shares the canonical checks with `npm run check:roster`; `npm run roster` alone
rewrites those files.
The provider regressions run with `cd worker && npm test`.

Adding a package is one entry in `roster.mjs`, a `npm run roster` run, and the
package's name in `site.sitemaps` in `package-build.config.yaml` — and in
`site.mergeIndexes` too when its site has a search. The Worker needs nothing;
its suite checks that `site.sitemaps` lists the roster.

## Adding Content

A page is a note: a Markdown file anywhere under `content/`, with front matter
in package-build's format.

```yaml
---
type: doc
shortcode: example
name:
  full: Page Title
description: Brief description
tags: [tag1, tag2]
---
Your content here. Link another page by its address: [[doc-license|the license]].
```

A blog post is a `doc` of `subType: post` with the day it is published; see
`content-templates/New_Blog_Post_Template.md`:

```yaml
---
type: doc
subType: post
shortcode: newpost
name:
  full: A New Post
description: What it is about.
tags: [announcements]
data:
  date: 2026-05-01
---
```

A post names its writer in `data.author`, or carries the site's byline. A note
tagged `draft` still publishes, marked as unfinished.

## Deployment

Push to `main` → the Gitea workflow `deploy-site.yml` builds the site and
publishes it to the Cloudflare Pages project `heroiclands-site`.

See [DEPLOYMENT.md](DEPLOYMENT.md) for the whole picture: the repositories that
publish `www.heroiclands.org`, the routing layer that composes them, and how to
move a package elsewhere.
