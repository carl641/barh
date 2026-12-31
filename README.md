# Bar H Solutions

Static rebuild of the [barhsolutions.com](https://barhsolutions.com/) site — plain HTML, CSS and
JavaScript, no build step.

## Structure

```
index.html                      homepage
aluminum-docks.html             aluminum docks: the six styles (platform, gable, hip roof, sun deck,
                                commercial & community, custom), standard features, specs
steel-docks.html                steel dock, the budget option (steel tube trusses, gable roof)
ohio-river-valley.html          area page: Henderson, Evansville, Owensboro and the Ohio River towns
land-between-the-lakes.html     area page: Kentucky Lake & Lake Barkley towns
middle-tennessee-corridor.html  area page: Clarksville–Nashville corridor towns
blog.html                       blog index: cards linking to every article (newest first)
aluminum-vs-wood-docks-providence-ky.html
                                article: aluminum vs. wood docks, aimed at Providence, KY
shared-dock-planning-hoa-marina.html
                                article: planning a shared dock, for HOAs and marinas
replacing-aluminum-dock-what-to-keep.html
                                article: what to keep when replacing an aluminum dock
ohio-river-valley/              city pages nested under their area page:
  boat-dock-builders-{evansville-in,newburgh-in,owensboro-ky,henderson-ky,vincennes-in}.html
middle-tennessee-corridor/
  boat-dock-builders-{nashville-tn,clarksville-tn,hopkinsville-ky,madisonville-ky}.html
land-between-the-lakes/
  boat-dock-builders-{benton-gilbertsville-ky,cadiz-eddyville-ky,murray-ky,paris-tn}.html
assets/css/styles.css           all styles (design tokens at the top)
assets/js/main.js               mobile nav, nav dropdowns, standard features, build rotator, quote form, footer year
assets/img/                     logo, favicon, photography
```

## Product line (prototype for review)

The old Premier / Timber / Aluminum series framing is gone. Docks are now grouped as:

- **Aluminum**, in six styles: platform, gable roof, hip roof, sun deck, commercial & community,
  custom. They share one page, `aluminum-docks.html`, with an anchor per style (`#platform`,
  `#gable`, `#hip-roof`, `#sun-deck`, `#commercial`, `#custom`). The homepage `#docks` grid links
  to them. Until each style has its own photo, a roof-profile line drawing (inline SVG,
  `currentColor`) stands in.
- **Steel dock**, the budget option (`steel-docks.html`, built from the old Timber page). The
  higher-tier steel series (Premier) is no longer promoted.
- **Commercial & community** also gets its own homepage band (`#commercial`) so HOAs,
  municipalities and larger projects can see that Bar H builds for them.

The old URLs redirect (`vercel.json`, `.htaccess`): `/premier-series-docks` → `/aluminum-docks#hip-roof`,
`/timber-series-docks` → `/steel-docks`, `/aluminum-series` → `/aluminum-docks`, `/about` → `/#about`. The
three area pages are new URLs that the live site does not have; their slugs are the ones the
location-page plan proposed.

The nav's **Docks** item is a link and a dropdown at once: `a.sub-link` goes to the homepage
`#docks` section (`index.html#docks` from a series page), and the caret beside it is its own
`button.sub-toggle` that opens the panel. Splitting them is what lets the label navigate while the
panel still opens on hover, click, tap and keyboard — a single control cannot do both. The panel
lists aluminum docks, commercial & community, custom docks and the steel dock.

**Where we build** works the same way: the label goes to the homepage `#areas` section and its
caret opens a panel of the three area pages. `main.js` handles any number of these, closing one
when another opens. The second caret makes the desktop row about 25px wider. With Barlow loaded it
still fits at 901px (26px to spare), but on the fallback fonts it wraps there, so between 901px and
1020px the nav's gaps tighten from 28px to 20px.

`styles.css` and `main.js` are linked with a `?v=` stamp (`styles.css?v=20261231a`, `main.js?v=20261022b`). There is no build step
to hash filenames, so browsers and CDNs will happily serve a cached stylesheet for days after a
deploy — which looks exactly like a change that never shipped. **Bump the stamp in every page
whenever you edit the CSS or JS**, or returning visitors keep the old layout.

## Running locally

Any static server works, e.g.:

```
python3 -m http.server 8000
```

then open <http://localhost:8000>. Page links are clean and relative (`./`,
`steel-docks`, `./#docks`, no `.html`), so the site works from a domain root or a subfolder
preview such as `/barh/`; the host must serve `steel-docks` from `steel-docks.html`.
Netlify, Cloudflare Pages and GitHub Pages do this by default; `vercel.json` (Vercel) and
`.htaccess` (Apache) enable it. `python3 -m http.server` does not, so use
`npx serve` locally (it strips `.html` by default). Asset paths stay document-relative.
Old `.html` URLs are 301-redirected to the clean ones on Vercel and Apache.

## Page anatomy

**Homepage:** hero (Vimeo background video) → dock types (six aluminum style cards, then the
steel dock as a budget bar) → commercial & community → where we build → how a dock gets built →
about (Tristan Hagan's photo and full bio, in his own words) → quote form → footer.

There is no separate About page any more; the nav's **About** item and the footer's Company column
point to the homepage `#about` section. Jake Bartlett is no longer named anywhere on the site. The
About copy says Tristan leads the company "backed by a team", so it still conveys people behind
the business without naming anyone else as an owner or partner.

**Product pages** all share one structure, so a change to the chrome needs making in all three —
and in the homepage and the three area pages, which carry the same header, quote form and footer:

hero (breadcrumb, spec chips, series photo) → what sets it apart → specifications →
slip layouts → add-ons → FAQ → the other two series → quote form → footer.

All three are now built the same way. `#built` is a `.feature-split`: heading and description in
the left column, and in the right a `[data-feature-list]` of three rows, each opening to show its
shot and its copy together. Nothing is captioned, because the heading opening above a shot names
it. None of them has a `#gallery` section any more — every page's build photographs are the
`[data-rotator]` in its specifications aside.

Each row's heading is a real `<button>`: click, tap and keyboard focus open a row, and
`aria-expanded` tracks which is open. Opening one closes the others and nothing closes on its own,
so a row is always open and the column is never a set of bare headings.

**The section also pins.** `.feature-track` is 175vh tall and `.feature-pin` sticks inside it, so
once the section settles at the middle of the screen it holds while the scroll steps through the
three features — a third of the remaining track each — and then releases and the page carries on.
Clicking works while pinned, and moves the scroll to that feature's place in the track rather than
just opening it. While pinned the scroll position is what decides the open row, so opening one
without moving the scroll to match leaves the two disagreeing and the next scroll snaps the choice
away. The section is sticky, so travelling there does not move it on screen — only the rail and the
drift catch up. The row that was picked stays open on the way, instead of the features flicking past
as the page travels.

A held section reads as a stuck one if nothing in it moves, so two things move continuously while
it is held: the block drifts gently up through the pin, and the rail in the gutter beside the
features fills. `main.js` writes `--run` (0 to 1) on the section each frame and both are expressed
from it in CSS, so there is one source of truth for how far through the section you are. The rail
only exists while pinned — off a pinned viewport it would be measuring nothing.

Both rules wait on an `is-pinned` class that `main.js` adds above 900px wide, with motion allowed,
and only when the block will fit the viewport. Anything else — a narrow screen, a short one, a
`prefers-reduced-motion` setting, no JavaScript at all — collapses the track to its natural height
and leaves an ordinary accordion that scrolls past like any other section. Scroll-pinning is
disorienting enough that it should never be the only way through.

**The fit is measured, not assumed.** Pinning is exactly what makes anything off-screen
unreachable, so the block has to fit; but the block runs 623px at the narrow end of the pinned
range, where the shot sits above the copy, and only 436px once it floats into it. A fixed height
threshold picked for the worst case refuses laptops with room to spare — a 1366x768 screen leaves
about 620px of viewport, which holds the 436px block easily. `blockFits()` measures instead,
reading the tallest panel off `scrollHeight` so it need not open one to size it, and `settle()`
re-runs it on resize and load.

Phones and tablets in portrait never pin; they get the accordion. Tablets in landscape do — if that
reads badly under inertial scrolling, adding `and (hover: hover)` to the width query confines
pinning to pointer devices.

Two measurements drove the layout. The old three-column grid ran the copy at 40–45 characters a
line, under the readable band; giving the description its own column puts every width from 1440px
down to 600px between 48 and 76. And the shot only floats into the copy above 1140px, because
narrower than that the float squeezes the text back down to ~38. Below 1140px the shot sits above
the text instead and the copy keeps the whole column.

The shot carries `height:auto`. Without it the markup's `width`/`height` attributes supply a height,
`aspect-ratio` never applies, and a 1200px-tall image blows the panel out — which is exactly what
happened on the first pass.

The `.shots` grid — column count and frame shape as separate modifiers, `shots cols-3 wide` and so
on — now has no user left on the series pages, the strips and galleries it carried having become
accordion panels and rotator slides. It is kept because it is the one way this stylesheet lays out
a row of photographs, and the next page that needs one will want it.

Pick the frame shape from what the set mostly is: `wide` is 4:3, `square` is 1:1, and a shot that
does not match its frame is centre-cropped to fill it. `strip` holds its columns at every width
instead of wrapping. `.shots.cols-2` is currently unused but kept, so the modifier set has no gap
in it.

The slip layout shots are not a `.shots` row. `#configs` holds two bands, single and double slip,
stacked one above the other, each with its `img.slip-shot` filling a 38% column and the copy in a
`.slip-body` beside it. A shot carries no caption, because the band's `<h3>` already names it.

Nothing moves on hover. These are not links, and a card that lifts or zooms under the pointer reads
as one — which is why the earlier hover treatment came off. Below 760px each band stacks its shot
above its copy.

The compare row at the foot of each page is three columns, not two: the two other series, plus this
page's own photographs. `.to-gallery` is deliberately unlike the two beside it — the brand gradient
rather than white, no shot of its own, no spec list, and the whole card is a link — so the row
reads as "those two elsewhere, these ones here" rather than three equivalent things. Its rules are
scoped under `.series` so they outrank `.series article`, which sets the white card background the
gradient replaces. It points at `#gallery` on Timber and Aluminum; Premier has no gallery section
since its build photographs became the spec-aside rotator, so there it points at `#specs`.

Under 900px the row keeps the two series beside each other and drops the photos beneath them with
`grid-column: 1 / -1`, where it stops being a card and becomes a bar: laid on its side, about 100px
deep instead of 540, with the link at the far end. Under 560px the whole row is single file and every
line of the bar stacks — tag, heading, sentence, link — letting it grow taller rather than squeeze.
Note that stacking it means clearing the flex sizing the wide rule sets: in a column a `flex-basis`
is a height, so the tag's `flex: 1 0 100%` filled the bar and wrapping threw the rest into a second
column that ran off the edge.

Each carries its own `<title>`, meta description, canonical URL and three JSON-LD blocks
(`Product`, `BreadcrumbList`, `FAQPage`). The quote form arrives with that page's series
already selected.

**Area pages** (Ohio River Valley, Kentucky Lake & Lake Barkley, Clarksville–Nashville) share one
structure:

hero (breadcrumb, chips, and the area's towns) → the water → the three series → FAQ → the other two
areas → quote form → footer.

The towns sit in the hero's second column, where a series page has its photograph, because the
list is what these pages are for. `.hero-towns` is the same translucent panel as `.hero-art`; its
groups — by state, or by lake on the Kentucky Lake page — flow into two columns and never split. The
water section reuses `.features`, the three-column grid no other page was using. The other two
areas are `.area-cards`: white cards with the series tiles' gradient rule, where the whole card is
the link.

**The copy is deliberately general.** It avoids anything that depends on answers Bar H has not
given yet: which towns they have built in, whether they file permits for customers, and whether
they build on the Nashville lakes. The facts it does state are only about the water — which
agency oversees it, and on two pages a water-level figure. An HTML comment beside each of those
sections says where the figure came from. Each page carries `Service` (pointing at the homepage
`LocalBusiness` by its `@id`), `BreadcrumbList` and `FAQPage` JSON-LD. Google retired FAQ rich
results in 2026, so the markup is kept for consistency with the series pages, not for a search
feature. The quote form preselects Ohio River on the Ohio page. The other two pages leave the
water unselected, because each covers more than one option.

The roof line art is inline SVG drawn with `stroke="currentColor"`, so the same markup reads
correctly on dark and on pale backgrounds — it is a front elevation, and the roofline is what
distinguishes the three (hip / gable / arched). It survives only in the Timber and Aluminum spec
asides; everywhere else now carries a photograph.

Premier's spec aside holds a `[data-rotator]` in its place: the four build photographs stacked in
one 4:3 frame and cross-faded, advancing every five seconds. `main.js` builds the dot controls, so
a page without JavaScript shows one still photograph rather than buttons that do nothing, and skips
the timer entirely under `prefers-reduced-motion`. Rotation also pauses while the rotator is
hovered or holds keyboard focus, and stops for good once a dot is clicked. Any page can take one:
drop a `.rotator > .rotator-frame` of `<img>` in, mark the first `is-active`, and `main.js` finds
it.

Design tokens (brand navy/blue, fonts, max width) live in `:root` at the top of
`styles.css`; change them there rather than in individual rules.

**City pages** ("boat dock builders in <city>") sit one folder down from their area page, so
`/ohio-river-valley` is the parent of `/ohio-river-valley/boat-dock-builders-evansville-in`. Each
shares one structure — hero (four-level breadcrumb, chips, the water around that town) → the water
→ planning a dock there (`#planning`, reusing `.commercial` and `.checks`) → which dock fits →
FAQ → nearby cities in the same area → quote form → footer — but the copy is written per town:
who regulates that water, how it behaves, and what an owner there should settle first. Each
carries `Service`, `BreadcrumbList` and `FAQPage` JSON-LD. Because they are one level deep, every
asset and page link in them starts with `../`. The area pages link to them from a
`#cities` band and from the town names in the hero panel; the homepage `#areas` lists and every
footer link to them too. Madisonville is filed under the Clarksville–Nashville corridor because
that area page lists it.

Like the area pages, each water section carries an HTML comment naming the facts to re-check
(gauge figures, lake levels, agency names, local place names). Two things to confirm with Bar H
in particular: the **Nashville** page presumes they build on the Corps lakes around Nashville, which
the area-page copy deliberately left open, and none of the pages say whether Bar H files permits —
they only say which agencies are involved.

On Apache, `/ohio-river-valley` now names both a file (`ohio-river-valley.html`) and a folder. The
rewrite in `.htaccess` serves the file before `mod_dir` can add a trailing slash; if a host ever
redirects it to `/ohio-river-valley/`, add `DirectorySlash Off`.

## Before this goes live

Search the source for `TODO`. In rough order of how much it matters:

- **Product line review.** Confirm the six aluminum styles and their one-line descriptions, Tristan's
  title ("Founder · Mechanical engineer" is a placeholder), and prices: the steel dock shows the old
  Timber prices ($34,999 / $42,999) and the aluminum slip cards the old Aluminum Series prices
  ($39,999 / $48,999). Neither has been confirmed for the new lineup.

- **Phone numbers and email.** The quote sections list `(270) 869-5580` (Tristan Hagan); Jake's
  line was removed. Also recovered from search results rather than read off
  `barhsolutions.com/contact` — confirm before publishing. The `thagan@barhsolutions.com` address
  is still a stand-in.
- **Series specifications.** The spec tables are written to stay true for any build ("chosen at
  order", "specified per site"). Replace them with the real numbers — roof panel gauge and
  finish, decking options, flotation, anchoring, warranty, lead time.
- **Add-ons.** The four add-on columns on each series page are the questions a buyer asks, not a
  confirmed catalogue. Trim them to what Bar H actually offers.
- **Quote form endpoint.** `#quote-form` has no `action`. Until one is set, `main.js` intercepts
  submit and shows an inline confirmation — leads are not sent anywhere. Point `action` at the
  real handler (Jotform, Formspree, Netlify Forms, etc.) and `main.js` steps aside automatically.
- **Photography.** Real photos are in on the homepage (the three series tiles in `#docks`, the two
  founder portraits in `#about`), in each series page hero, in the "other two series" compare cards
  at the foot of every series page, and throughout all three series pages. The three homepage
  series photos do double duty in those compare cards, so there is one image per series to swap if
  a better shot arrives. Still line drawings: the spec aside on each series page (`.art`), now the
  only place any remain.
- **Two edits to Bar H's own Timber copy, both worth confirming.** Their live Rot-Free Construction
  paragraph reads "our **Premier** Series Dock is constructed without the use of lumber … when you
  choose **Premier**, you get it!" — on the Timber page. It looks like the paragraph was copied
  across from Premier and the name never changed. Both say Timber here. The Decorative Walkway
  paragraph also reads "truss and and tube frame walkways"; the doubled word is dropped.
  Everything else across the three pages is verbatim apart from hyphens standing in for dashes,
  which are set as em dashes.
- **Alt text everywhere was written without seeing the images**, which the build environment cannot
  reach. Someone who can see them should read it through.
- **Hot-linked images.** Every real photo except the logo is served from the Uploadcare CDN
  (`1cfzkm4ioa.ucarecd.net`) rather than committed to `assets/img/`, because that host is
  unreachable from the build environment and the files could not be downloaded. Pull them down and
  repoint the `<img class="ph">` tags at local paths if the site should be self-contained.
- **`og:image`** at `assets/img/og-cover.jpg` does not exist yet.
- **Accessories page.** The Accessories nav and footer links still point at the quote section.
- **Area-page facts.** The agency and water-level lines on the three area pages were checked
  against search extracts of TVA, Corps of Engineers and NOAA pages, not the pages themselves.
  Have Bar H read them through. The town pages the location plan proposes wait on Bar H's
  answers: which towns they have built in, with photos, and whether they handle permits.
- **Old live URLs.** The live site has `/dock-construction` and `/contact`, which this
  build does not (`/about` now exists as `about.html`). Redirect them at launch — `/dock-construction` (its Kentucky Lake & Lake Barkley
  page) to `/land-between-the-lakes`, `/contact` to `/#quote` — or whatever
  ranking they hold is lost.
- **Logo.** The header uses the real logo at `assets/img/qt=q_95.webp` (368x200).
  `assets/img/barh-logo.svg` is the old placeholder wordmark, kept unused.

## Which copy is real

*History from the series-page era. The Timber page is now `steel-docks.html`, the Aluminum page
`aluminum-docks.html`, and the Premier page is retired. Its "When you choose Timber" line now
reads "When you choose Bar H".*

The site itself was unreachable from the build environment, so the three series pages were first
written from search-engine indexes: the headline sentence on each was real, the supporting copy
around it was not.

**All three have since been corrected against the live pages.** Each `#built` carries the real
"Standard features" in Bar H's own words, and on every page the three photographs sit under the
headings that name them:

| page | standard features | single slip | double slip |
| --- | --- | --- | --- |
| Premier | Hip Roof · Decorative Walkway · Rot-Free Construction | $38,999 | $46,999 |
| Timber | Timber Frame Truss Style · Decorative Walkway · Rot-Free Construction | $34,999 | $42,999 |
| Aluminum | Extruded Aluminum Frame · Durable Construction · Rot-Free Construction | $39,999 | $48,999 |

Every price is confirmed, each shows on its slip card and in that page's hero chips, and each page's
`Product` JSON-LD carries a matching `lowPrice`. The closing mission statement is on all three. The
Aluminum page's Limited Lifetime Warranty is now a row in its specification table — the one warranty
figure anywhere on the site that is confirmed.

Worth a look: Aluminum starts above Premier ($39,999 against $38,999) while the site calls Premier
"our premium steel dock". Both figures are Bar H's own, so this is an observation rather than a
correction.

The invented third "Multi-slip" layout card is gone from all three pages, because the live site
prices single and double slip only. Two passing mentions of larger builds survive elsewhere on each
page and were left alone, since dropping a pricing card is not the same as saying Bar H will not
build one: the hero chip reading `Slips — Single, double, larger` and the specifications row
reading `Single, double and larger, drawn to the boats you own`. Delete both if the series really
does stop at two.

**Timber and Aluminum have not been corrected.** Their `#built` headings and body copy are still
the reconstruction, and on both pages the detail photographs were filed against headings that do
not name them — Timber's photos are frame/rot-free/walkway against headings about trusses, the
gable and the look; Aluminum's are extruded frame/durability/rot-free against headings about rust,
extrusion and Flotation Systems. Paste the live copy for either page and they can be fixed the
same way Premier was.
