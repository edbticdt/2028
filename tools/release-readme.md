# EDBT/ICDT {{year}} website, plain HTML

Version {{version}}, packed on {{date}}.

This is the complete website of the {{year}} EDBT/ICDT Joint Conference as plain
HTML and CSS, ready to edit by hand and to publish on any web server. It
needs no build tool: open `index.html` in a browser to see it, and edit the
files in any text editor.

It was generated from the Eleventy source at
<https://github.com/edbticdt/{{year}}>. If you keep working on the site for a
long time, that source is easier: the menu and the header are written once
there, and each page is a short Markdown file.

## What is where

| Path | What it holds |
| - | - |
| `*.html` | One file per page, each complete: header, menu, content |
| `css/fonts.css` | The fonts, served from `fonts/` |
| `css/yaml/` | The YAML layout framework (CC-BY 2.0): don't edit, override in `css/site/` |
| `css/site/` | The site's own styles, one file per component; colours and sizes in `tokens.css` |
| `fonts/` | The fonts, with their licences; `humans.txt` names them |
| `images/` | Logos, the cover photo, sponsor logos |
| `humans.txt` | Team, credits and copyrights |

## The pages

| File | Page |
| - | - |
{{pages}}

## Editing by hand

- **A page's text**: edit its `.html` file, between `<div id="col3_content"`
  and the matching `</div>`.
- **The menu and the header** are copied into every page. A change to
  either has to be made in every `.html` file: search and replace across
  the files does it.
- **A new page**: copy an existing page, change its `<title>`, its
  `<meta name="description">` and its content, and add a link to it in the
  menu of every page.
- **Links**: keep them relative (`venue.html`, `images/logo.svg`), never
  starting with `/`, so the site works in any folder, such as
  `https://example.org/{{year}}/`. The one exception is `404.html`, below.
- **Fonts and styles** are all local: the site makes no request to another
  server, for privacy (GDPR). Keep it that way.

## The 404 page

`404.html` is the page a reader sees at an address with no page. The server
shows it at that address, at any depth, such as `{{path}}old/venue.html`,
where relative links would point one folder too deep. So it is the one file
whose links start with the site's path, `{{path}}`, as on the live site.

To publish the site:

1. **At `{{path}}` on its server**: nothing to change in `404.html`.
2. **Under another path**, such as `/archive/{{year}}/`: in `404.html` only,
   replace every `="{{path}}` with `="` followed by that path, ending in
   `/`, such as `="/archive/{{year}}/`. Searching with the `="` keeps the full
   addresses (`{{url}}`) unchanged; see "Full addresses".
3. **Tell the server to use it.** On Apache, in the folder's `.htaccess`:

   ```text
   ErrorDocument 404 {{path}}404.html
   ```

   On nginx, in the site's `server` block:

   ```text
   error_page 404 {{path}}404.html;
   ```

   On GitHub Pages, GitHub's guide asks only for a `404.html` in the
   site's publishing source; step 4 shows whether it is used.
4. **Check it**: open a missing address two folders deep, such as
   `{{path}}a/b.html`. The page should be styled, and its menu links should
   work.

## Full addresses

The pages also name the site's published address, `{{url}}`, in full: the
canonical link and the link-preview (`og:`) tags in each page's `<head>`,
the event data on the home page, and `sitemap.xml`. Search engines and
link previews need full addresses.

- **For a copy, such as an archive**, keep them: they tell search engines
  that the original is at `{{url}}`.
- **To make a copy the site's new original**, replace `{{url}}` with the new
  address in every `.html` file and in `sitemap.xml`.
