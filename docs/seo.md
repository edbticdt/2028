# Search engines and link previews

How the site is found and shown: in search results, and as a preview when
someone shares a link on LinkedIn, Mastodon, a chat app or a mailing list.
Read this before adding a page, renaming one, or changing `site.yaml` or the
layout's `<head>`.

Most of it is automatic: the layout builds the tags below from each page's
front matter and from `src/_data/site.yaml`. What a page's author writes is
the title, the description, and whether the page is still a placeholder.

## Each page

- **`title`**, in the front matter: what the page is, in a few words. The
  layout adds the conference name and city: "Conference Venue - EDBT/ICDT
  2028, Aarhus". Every title is different from every other.
- **`description`**: one or two sentences saying what the reader finds on
  the page, written for a person, not stuffed with keywords. Search results
  cut long ones, so keep it short. Every description is different too.
- **`placeholder: true`** while the page only says that its content will be
  announced. See "Placeholder pages".
- **One `h1`**, matching the title. Headings say what each part is about;
  see [accessibility.md](accessibility.md).
- **Real text, not images of text.** Search engines read the text; a
  programme or a call only in a PDF or a picture is invisible to them.

## The site's address

`url` in `site.yaml` is where the site is published,
`https://edbticdt.github.io/2028/`, ending in `/`. The layout builds every
full address from it: the canonical link, link previews, the sitemap and the
event data. The next edition changes it there and nowhere else.

**A page's address never changes once it is published.** Search engines,
other sites and old emails link to it. A page is renamed only before its
first publication; after that, keep the old name.

## Tags in every page's head

Set by `src/_includes/base.njk`:

- `<title>` and `<meta name="description">`, from the front matter. The home
  page's title is the conference name, its dates once `dates` in `site.yaml`
  is no longer "To be announced", and the city and country.
- `<link rel="canonical">`: the page's one official address. The home page's
  is the site's root, not `index.html`.
- **Open Graph** tags (`og:title`, `og:description`, `og:url`, `og:image` and
  its size and alt text, `og:site_name`), and `twitter:card`: what link
  previews show. The preview image is the cover photo; its size and alt text
  come from `cover` in `site.yaml`. See [ogp.me](https://ogp.me/).
- `<meta name="robots" content="noindex">` on placeholder pages and the 404
  page, instead of the canonical link.

The 404 page's preview tags are the home page's: see "The 404 page".

## Event data

The home page carries the conference as a schema.org
[Event](https://schema.org/Event) in JSON-LD
(`src/_includes/partials/event-data.njk`): name, description, address
(city and country), image, and the dates once `start_date` and `end_date` are
set in `site.yaml` as `YYYY-MM-DD`. Search engines use it for event listings,
which need the dates, so set them as soon as `dates` is set. The block is
data, not a script the browser runs; the site still has no JavaScript.

## Placeholder pages

A page whose content is still "will be announced here" has
`placeholder: true` in its front matter. It stays in the menu, but it gets
`noindex` and is left out of the sitemap, so search results don't send
readers to an empty page. **When you fill a page in, delete the
`placeholder: true` line**; that is all it takes for it to be listed.

## Sitemap

`src/sitemap.njk` builds `sitemap.xml`: every page except placeholders and
the 404 page. It needs no editing: a new page is in it, a filled-in
placeholder joins it.

## robots.txt

Search engines read `robots.txt` only at the root of a host, so this site,
under `/2028/`, cannot have its own: the only one that counts is
`https://edbticdt.github.io/robots.txt`, in the organisation's repository,
`edbticdt/edbticdt.github.io`. To point search engines at this site's
sitemap, that file has the line:

```text
Sitemap: https://edbticdt.github.io/2028/sitemap.xml
```

Changing it is done in that repository, not this one. Until then, the
sitemap can be submitted in a search engine's webmaster tools.

## The 404 page

`src/pages/404.md`, published as `404.html`, is the page meant for an address
under `/2028/` that has no page. It has `noindex` and is not in the menu or
the sitemap.

**Not verified**: that GitHub Pages serves it for this site. GitHub's
[custom 404 page guide](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-custom-404-page-for-your-github-pages-site)
only says to name the file `404.html` in the publishing source; it says
nothing about project sites under a path such as `/2028/`, about sites
published by a workflow, or about the response status. Check it once on the
live site: open a missing address two folders deep, such as
`https://edbticdt.github.io/2028/a/b.html`, and look for this page, styled.

### Links at any depth

A server that uses a 404 page shows it at the address that was asked for, at
any depth, such as `/2028/old/venue.html`, where relative links would point
one folder too deep. So on this page alone, the layout starts every link to
the site's own pages and files with the site's root path: `/2028/` when built
with `npm run build:pages` or packed with `npm run package`, `/` with
`npm run build`. That prefix is the `root` variable in `base.njk`, empty on
every other page; a template that adds a link to a page or file of the site
writes it as `{{ root }}venue.html`. In-page links, such as `#top`, take no
prefix. A `<base>` tag would have done the same in one line, but it would
also send the in-page links (the skip link, back to top) to the home page.

Text in `404.md` itself is rendered before the layout, so it writes the
prefix out: `{{ '/' | url }}index.html`.

The release package keeps the same `/2028/` links in its `404.html`, and its
README says how to change them and how to set up Apache or nginx to use the
page.

### Its tags

- `<title>` and description: its own, "Page Not Found", for the browser tab.
- `noindex`, and no canonical link: it is not a page to list or to point to.
- **Link previews describe the home page**: `og:title`, `og:description` and
  `og:url` are the home page's. The page is never shown at `404.html`, only
  at the broken address someone shared, so a preview of that address shows
  the conference rather than "404.html". Whether a preview service reads the
  tags of a page answered with a 404 status at all depends on the service.

## Speed

Search engines rank fast, stable pages higher, and readers stay on them:

- Every image has `width` and `height`, so nothing moves while it loads.
  Photos are at most 1600 pixels wide and come in two widths through
  `srcset`, as the cover does; see [adding-content.md](adding-content.md).
- The cover photo, the largest thing on the home page, is fetched first
  (`fetchpriority="high"`). Don't lazy-load it.
- Stylesheets are linked directly, never through `@import`, which makes the
  browser wait for one file before it finds the next.
- Fonts are served by the site, with `font-display: swap`, and nothing is
  loaded from another host: see [design.md](design.md), "Fonts".

## The favicon

`favicon` in `site.yaml`, a path under `src/images/`, is the icon in the
browser tab, which some search engines also show next to results. It is
`logos/favicon.svg`: E and I, for EDBT and ICDT, in white over a red bar on
the logo's navy (`#18203A`) and red (`#C94743`), drawn with rectangles so it
needs no font. An image file can't use the site's stylesheets, so its
colours are in a `<style>` block inside it. Keep it simple: it is shown at
16 pixels. If `favicon` is emptied, browsers ask for `/favicon.ico` at the
root of the host, the organisation's site.

## Checking a change

1. `npm run build`, then read the `<head>` of a changed page in `_site/`:
   title, description, canonical or `noindex`, the `og:` tags.
2. `_site/sitemap.xml` lists the pages you expect, with full addresses.
3. For the home page, the JSON-LD block in `_site/index.html` is valid JSON.
4. After publication, a link preview checker or a search engine's rich
   results test can be pointed at the live page. That is a request to an
   outside service, so it is the maintainer's to run.
