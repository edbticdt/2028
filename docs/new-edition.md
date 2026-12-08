# Setting up the site for a new edition

How to turn this repository into the website of a later EDBT/ICDT
conference. It is written for the web chair of that edition, who knows git
and GitHub but not this site. Plan for half a day, most of it spent on
content.

Throughout, `<year>` stands for the new edition's year, `<City>` and
`<Country>` for where it is held. Replace them as you go.

What stays the same: the layout, the stylesheets, the fonts, the build and
the checks. What changes: the values listed in step 3, the content, and the
images.

## 1. Before you start

You need:

- the right to create repositories in the `edbticdt` GitHub organisation;
- Node 26 and npm, through [fnm](https://github.com/Schniz/fnm) or another
  version manager (see [CONTRIBUTING.md](../CONTRIBUTING.md), "Setup, once");
- from the organisers: the conference name and dates, the city, the logo
  (SVG), the host institution's name, logo and web address, and a cover
  photo the conference may publish, with its credit.

Read [design.md](design.md), [accessibility.md](accessibility.md) and
[seo.md](seo.md) once: they explain the choices you will keep.

Do not create a LinkedIn page. The conference has one page for all
editions, [EDBT/ICDT Conference](https://www.linkedin.com/company/edbt-icdt-conference/),
which the menu already links to. Once the previous edition is over, its
publicity chair passes admin rights to the new edition's publicity chair.
Keep the title, and change the subtitle and the logo to the new edition.

## 2. Create the repository

Each edition is its own repository in the organisation, named after its
year, and published at `https://edbticdt.github.io/<year>/`.

1. On GitHub, create an empty repository `edbticdt/<year>`: no README, no
   licence, no `.gitignore`.
2. Copy this repository into it, with its history:

   ```sh
   git clone https://github.com/edbticdt/2028.git <year>
   cd <year>
   git remote set-url origin https://github.com/edbticdt/<year>.git
   git push -u origin main
   ```

3. **Leave GitHub Pages off for now.** The push above, and every push to
   `main` until step 8, runs the **Pages** workflow, which publishes the
   site. While the repository's Pages source isn't set, those runs can't
   publish anything, which is what you want: the copy still shows the old
   edition. Expect them to show as failed. Pages is switched on in step 8,
   once the content is reset.
4. **Version tags.** The clone brought the old edition's version tags
   (`v1.0.0` and later) into your local copy; `git push -u origin main`
   pushed none of them, so the new repository on GitHub has no tags.
   Releases follow [CONTRIBUTING.md](../CONTRIBUTING.md), "Releasing a
   version". Agree with the maintainers whether the new edition restarts
   at `v1.0.0` or continues the old numbers. To restart, delete the old tags
   from your local copy first, or tagging `v1.0.0` fails with "already
   exists":

   ```sh
   git tag -l "v*" | xargs git tag -d
   ```

Then set up the copy on your computer:

```sh
fnm use
npm ci
npm start
```

`npm start` serves the site at `http://localhost:8080/`; it updates while
you edit.

## 3. Change the edition's values

Each value lives in one place. Change every row; the build doesn't check
them.

| File | What to change |
| - | - |
| `src/_data/site.yaml` | `year`, `name`, `short_name`, `city`, `country`, `dates` (`To be announced` until known), `start_date` and `end_date` (empty until known), `description`, `url` (`https://edbticdt.github.io/<year>/`), the logos and their sizes, the host, `cover`, `team`, `copyright_holder`. Step 5 covers the images. |
| `package.json` | `name` (`edbticdt-<year>`), `description`, and the path in `build:pages`: `--pathprefix=/<year>/`. It must match the path of `url` in `site.yaml`, or the published 404 page breaks. |
| `src/humans.njk` | under THANKS, the earlier web teams to credit (add this edition's: "EDBT/ICDT 2028 (Aarhus)"); under SITE, `Source:`, the new repository's address. |
| `README.md`, `AGENTS.md` | the title, the first line, the published address. |

Then search for what is left of the old edition. Every match is either a
value to change or a historical note to keep (such as "as on the 2026 and
2027 sites" in a stylesheet comment):

```sh
git grep -n -i -e 2028 -e aarhus -- . ':!package-lock.json' ':!archive'
```

## 4. Update the history

`src/_data/history.yaml` lists where EDBT and ICDT were held. Add the
previous edition's city at the end of `joint` (for the 2029 edition:
`Aarhus`). The home page counts the list for the edition numbers, so they
update by themselves. Check them on the home page.

## 5. Replace the images

All under `src/images/`; sizes and formats are in
[adding-content.md](adding-content.md), "Images".

- **Conference logo**: the new SVG in `logos/`, set as `logo` in
  `site.yaml`, with `logo_width` and `logo_height` (the last two numbers of
  its `viewBox`). Move the old logo's source files (PDF and the like) into
  `archive/logo/`, and delete the old logo from `src/images/logos/`.
- **Host logo**: `host_logo`, `host_name`, `host_url`, `host_logo_width`,
  `host_logo_height`. `host_name` is its alt text. Without a host logo yet,
  empty `host_logo`; its place in the header is kept.
- **Cover photo**: two widths, 1600 and 800 pixels, in `cover/`; in
  `site.yaml`, `image`, `image_small`, `width`, `height`, `alt` (what it
  shows, in a sentence) and every credit field. It is also the image of
  every link preview. Delete the old cover files.
- **Favicon**: `logos/favicon.svg`, E and I for EDBT and ICDT, in the 2028
  logo's navy and red. Keep it, or redraw it in the new logo's colours: its
  colours are in the `<style>` block at its top. See [seo.md](seo.md), "The
  favicon".
- **Sponsor logos**: delete the old ones from `sponsors/`, if any.

## 6. Reset the content

The new site starts with every page as a placeholder.

- **Pages**, in `src/pages/`: in each one, set the year and city in
  `title`, `description` and the text. Keep the `# Title` heading, the
  page's only `h1`, and replace everything below it with one line saying
  the content will be announced. Add `placeholder: true` to its front
  matter, which keeps it out of search results until it has content. Keep
  `index.md`, `news.md`, `calls.md` and `404.md` as they are apart from the
  year. See [adding-content.md](adding-content.md), "Pages".
- **Menu**, `src/_data/menu.yaml`: remove entries for pages the new edition
  won't have yet. The build stops on an entry with no page behind it.
- **News**, `src/_data/news.yaml`: delete the old items; add one for the
  launch of the new site, with `date` and `datetime`.
- **Officers**, `src/_data/officers.yaml`: empty every role's `people`
  list, `[]`, and check the roles against the new edition's call. Put
  `placeholder: true` back in `src/pages/conference-officers.md`.
- **Sponsors**, `src/_data/sponsors.yaml`: empty every tier's `sponsors`
  list, `[]`. The home page then points to the sponsorship page.
- **CMT acknowledgement, mandatory with CMT**: if any track of the new
  edition reviews on Microsoft CMT, `cmt_acknowledgement` in `site.yaml`
  must carry CMT's acknowledgement, word for word; CMT's free service
  requires it. It is shown at the bottom of the home page. 2028 has it, so
  the copy keeps it: empty it only if no track uses CMT.

## 7. Check before publishing

1. Delete `_site/`, which Eleventy never clears, so no page from the old
   edition is left in it. Then build both ways; both must finish without
   errors:

   ```sh
   rm -rf _site
   npm run build
   npm run build:pages
   ```

2. Search the built site for the old edition. The only matches must be the
   thanks in `humans.txt` and the past venues on the home page
   (`index.html`):

   ```sh
   grep -r -i -l -e 2028 -e aarhus _site
   ```

3. Look at it with `npm start`: the header (name, dates, city, both logos),
   the home page (edition numbers, past venues, cover photo and credit), the
   menu, a placeholder page, and `http://localhost:8080/a/b.html`, which
   must show the 404 page, styled. Then follow "Checking a change" in
   [accessibility.md](accessibility.md).
4. Pack a test release; it must finish, and `dist/` holds the zip:

   ```sh
   npm run package -- test
   ```

## 8. Publish

1. Commit on a branch and open a pull request. Its check builds the site
   without publishing it, so it passes with Pages still off.
2. In the new repository's settings, under **Pages**, set the source to
   **GitHub Actions**.
3. Merge the pull request into `main`; the **Pages** workflow builds and
   publishes the site at `https://edbticdt.github.io/<year>/`.

Runs that failed while Pages was off (section 2) can be ignored. For
commit messages, see [CONTRIBUTING.md](../CONTRIBUTING.md), "Commit
messages".

Once it is live:

1. Open `https://edbticdt.github.io/<year>/a/b.html`: the 404 page,
   styled. If GitHub shows its own 404 page instead, GitHub Pages doesn't
   serve `404.html` for this site; the rest of the site is unaffected.
2. In the organisation's repository, `edbticdt/edbticdt.github.io`, add the
   new sitemap to `robots.txt`, next to the earlier editions' lines; see
   [seo.md](seo.md), "robots.txt":

   ```text
   Sitemap: https://edbticdt.github.io/<year>/sitemap.xml
   ```

3. Tell the previous edition's web chair the new address, so the old site
   can link to the new one.

## 9. As content arrives

Follow [adding-content.md](adding-content.md). Two things are easy to
forget:

- When a page gets its content, delete its `placeholder: true` line.
- When the dates are set, change `dates`, `start_date` and `end_date` in
  `site.yaml` together.
