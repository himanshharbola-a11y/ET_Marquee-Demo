# ET Marquee — A-List demo

A static prototype of Marquee's own real estate, rendered in the Economic Times
theme. Built to be deployed on Vercel as-is.

## What this is

Marquee is a paid recognition product for Indian wealth creators, under Economic
Times. This demo shows one journey end to end:

**hamburger → ET Marquee → Marquee A-List → a name → the full article.**

The chrome is not a lookalike. The masthead, the L1/L2 navigation, the side menu
and the typography are ET's own stylesheets, ET's own markup shapes and ET's own
Faustina/Montserrat webfaces, all vendored into `assets/`.

## Deploying

No build step, no dependencies. Point Vercel at this repository and deploy.

```
vercel deploy          # or connect the repo in the Vercel dashboard
```

`vercel.json` sets `cleanUrls` + `trailingSlash` and a one-year immutable cache
on `/assets/*`. Nothing else is needed.

To preview locally:

```
python -m http.server 8000
```

Root-relative asset paths (`/assets/...`) mean it must be served over HTTP —
opening `index.html` straight off disk will not pick up the CSS.

## Structure

```
index.html              → the A-List (same page as /a-list/)
a-list/                 → IP page: the cut, then every published article
  <person-slug>/        → one full article per person
35-under-35/            → IP page, nothing published yet
matriarchs/             → IP page, nothing published yet
made-in-series/         → IP page, nothing published yet
assets/css/et.css       → ET's stylesheets, url()s rewritten to local files
assets/css/marquee.css  → Marquee's own layer on top
assets/js/nav.js        → ET's side-menu behaviour: hover opens, click pins
assets/fonts/           → Faustina + Montserrat woff2
assets/img/             → sprites and article photography
```

## The articles

Five ET pieces from **August 2016**, chosen so the demo does not compete in
search with ET's current output. They predate ET Prime, so they are free
articleshows and are reproduced **in full**, with each reporter's byline and an
origin note on every page.

| Person | Company | Published | Words |
| --- | --- | --- | --- |
| Meena Ganesh | Portea Medical | 8 Aug 2016 | 510 |
| Suneet Singh Tuli | DataWind | 11 Aug 2016 | 1,038 |
| Hari Menon | BigBasket | 17 Aug 2016 | 469 |
| Shubhra Chadda & Vivek Prabhakar | Chumbak | 18 Aug 2016 | 462 |
| Naveen Tewari | InMobi | 23 Aug 2016 | 541 |

## Read this before you make it public

- **Every page ships `<meta name="robots" content="noindex, nofollow">`.** That
  is deliberate. None of these five people has cleared their name for
  publication, and Marquee's standing rule is that a person clears every name
  that goes out. Remove the tag once names are cleared and rights are settled —
  it is one line in the page shell.
- **Age reduces SEO collision, it does not remove duplicate content.** Those 2016
  URLs are still live and indexed on economictimes.indiatimes.com. Republishing
  the full text on another domain is duplicate content against ET's own pages,
  whoever owns it. The clean fixes are a canonical pointing at the ET original,
  or a syndication note agreed with the desk.
- **No outbound link, request or reference to ET exists in this repo.** Assets
  are vendored; verified as zero references and zero remote requests.

## Provenance

Article text, photography and bylines belong to The Economic Times. This is an
internal prototype, not a publication.
