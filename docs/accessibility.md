# Accessibility

How the site stays usable by everyone: keyboard users, screen reader users,
people who zoom or enlarge text, people with low vision or colour blindness.
Read this before changing markup, styles or content. What each component
looks like is in [design.md](design.md); how to add content, in
[adding-content.md](adding-content.md).

The target is [WCAG 2.2](https://www.w3.org/TR/WCAG22/) level AA. The
[WAI tutorials](https://www.w3.org/WAI/tutorials/) explain each technique,
and [MDN's accessibility guide](https://developer.mozilla.org/en-US/docs/Web/Accessibility)
covers HTML and ARIA.

## Page structure

- **One `h1` per page**, its title. A content page starts with `# Title`. On
  the home page, the welcome line is the `h1` (`.welcome`). The header's
  conference name is a paragraph, not a heading, so it never competes with
  the page's own `h1`.
- **Headings in order**: `h2` under the `h1`, `h3` under an `h2`. Never pick
  a level for its size; restyle it instead.
- **Landmarks**: `header`, `nav aria-label="Site menu"` and `main`, in
  `src/_includes/base.njk`. Everything on the page sits inside one of them,
  the back-to-top button included.
- **Menu group titles are `h2`** (`.vlist-title`), so screen reader users can
  jump between groups.
- **Skip link**: "Skip to content" is the first link on every page, off
  screen until it has keyboard focus, and jumps to `main`. Keep it first.
- The current page in the menu is a `span` with `aria-current="page"`, not a
  link to itself.

### Known limit: focus order on phones

Below 48em the content is shown before the menu, but in the page source the
menu comes first, so keyboard focus still visits the menu first. The skip
link is the way past it. This also applies on desktop at 200% zoom, which
gives the phone layout. Moving `main` before `nav` in `base.njk` would fix it,
at the cost of reworking the framework's float layout.

## Links

- **Link text says where it goes**, read on its own: "EDBT 2028 Call for
  Papers", never "click here" or "here".
- **A link to a file says so**: "Call for papers (PDF, 300 KB)".
- **Links in the content are underlined**, so they never rely on colour
  alone. Don't remove the underline.
- **No two adjacent links to the same page.** The header logo links home, as
  the conference name next to it does, so the logo link is taken out of the
  tab order and hidden from screen readers (`tabindex="-1"`,
  `aria-hidden="true"`).
- A link that opens a new window or tab is avoided. If one is needed, its
  text says so.

## Images

- **Every image has alt text**, the `[...]` in Markdown. It says what the
  image shows that matters here, in a short sentence, without "image of".
- **An image that only decorates has empty alt text**, `alt=""`, never no
  alt at all.
- **An image that is the only content of a link** has alt text naming where
  the link goes. A sponsor logo's alt text is the sponsor's name.
- **Text is never set inside an image.** A poster or a programme is also
  given as text or as an accessible PDF.
- **Width and height** are given for every image, so the page doesn't jump
  while it loads: in `site.yaml` for the logos, in `sponsors.yaml` for
  sponsor logos.

## Colour and contrast

- Text: at least 4.5:1 against its background (WCAG 1.4.3). Large text,
  from 24px, or about 18.7px in bold, at least 3:1.
- Focus outlines, borders that mark a control, icons: at least 3:1 (WCAG
  1.4.11).
- Colours are set in `src/css/site/tokens.css`. Before adding or changing
  one, check its ratio against every background it sits on, with the WCAG
  [contrast ratio formula](https://www.w3.org/TR/WCAG22/#dfn-contrast-ratio)
  or any checker that implements it.
- Colour is never the only sign of something: a required field, an error, a
  link, the current menu item (also bold, and marked `aria-current`).

The current colours:

| Foreground | Background | Use | Ratio |
| - | - | - | - |
| `#444` | white | body text | 9.7:1 |
| `#666` | white | captions | 5.7:1 |
| `#990000` | white | links | 8.9:1 |
| `#cc0000` | white | headings | 5.9:1 |
| `#686868` | white | menu links | 5.6:1 |
| white | `#686868` | menu item under the pointer or focused | 5.6:1 |
| white | `#990000` | current menu item | 8.9:1 |
| `#000` | white, `#686868` | focus outline | 21:1, 3.8:1 |

## Keyboard and focus

- Everything that works with a mouse works with the keyboard alone: Tab,
  Shift+Tab, Enter.
- **Never remove the focus outline** (`outline: none`) without putting a
  visible one back. Every link shows a 3px black outline on focus
  (`--color-focus`, `--focus-width` in `tokens.css`); in the menu it sits
  inside the item, because the menu hides what overflows it.
- Fixed elements, such as the back-to-top button, never cover the item that
  has focus.
- The site needs no JavaScript. A future script must not be the only way to
  reach content or a control.

## Text size, zoom and motion

- **Sizes in `rem`**, from the type scale in `tokens.css`, so text follows
  the reader's browser font size. Borders and logo slots may stay in `px`.
- **Nothing breaks at 200% zoom or at 320px wide**: one column, no sideways
  scrolling except inside a wide table (WCAG 1.4.4, 1.4.10).
- **No line heights or heights in `px` on text**, so readers can widen
  spacing (WCAG 1.4.12).
- **Motion**: transitions are short colour fades, and are switched off under
  `prefers-reduced-motion: reduce`. Nothing moves, flashes or plays on its
  own.

## Tables

For data only, never for layout. A table has a header row of `th` cells,
`scope="col"` on them (and `scope="row"` on a row header), and a `caption` or
a heading right above it saying what it lists. Markdown tables give the `th`
row; for `scope` and `caption`, write the table in HTML.

## Language

Every page is marked `lang="en"` by the layout. A passage in another
language is wrapped with its own `lang`: `<span lang="da">Aarhus
Universitet</span>`. Abbreviations are spelled out on first use on a page,
"Diversity, Equity and Inclusion (DEI)", except EDBT and ICDT.

## PDFs and other documents

A PDF on the site is tagged, has a title and a language, and its reading
order matches the page. Where it can, the same content is on a page too.
The link text gives the format and size.

## Checking a change

Before a pull request that changes markup, styles or content:

1. `npm run build`, and read the changed HTML in `_site/`: one `h1`, headings
   in order, alt text on every image, no `style` attribute.
2. On `npm start`, with the keyboard alone: Tab from the top of the page.
   The skip link appears first; every link shows the black outline; nothing
   is skipped or hidden behind the back-to-top button.
3. At 200% browser zoom, and with the window about 320px wide: nothing is
   cut off, nothing scrolls sideways except a wide table.
4. With a screen reader (VoiceOver on macOS: Cmd+F5): list the headings and
   the landmarks, and read the changed part.
5. Any new colour: its contrast ratio, as above.
6. Optionally, an automated checker on the preview. It finds only part of
   the problems; steps 2 to 4 are still needed.
