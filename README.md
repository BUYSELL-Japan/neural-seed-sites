# Neural-Seed-Sites

Static landing pages (no build step). Each folder is one Cloudflare Pages project.

| Folder | Page | Custom domain | Pages project (Git-connected, root dir = folder, no build, output `.`) |
|---|---|---|---|
| `hub/` | Neural Seed (hub) | neural-seeds.com (www → apex) | `neural-seed-sites` (neural-seed-sites.pages.dev) |
| `ship/` | Yuimaru Ship LP | yuimaru-ship.box-pals.com | `yuimaru-ship-lp` (yuimaru-ship-lp.pages.dev) |

- Analytics:
  - hub (neural-seeds.com): GA4 `G-YZ6RV41LHW` and Clarity `zmq8ew2nel`, as the standard tags in `<head>` of `index.html` and `404.html`. They also load on *.pages.dev previews, so filter by hostname in GA4.
  - ship (yuimaru-ship.box-pals.com): GA4 `G-0G573LBE2R` and Clarity `zmq8qsllsw`, the same way (standard tags in `<head>` of `index.html` and `404.html`; also load on *.pages.dev previews).
- Light only (no dark mode), like the Landy LP. `<meta name="color-scheme" content="light">`.
- Design: tokens and components mirror the Landy LP (`https://webdesign.neural-seeds.com/style.css`): section tag + bold heading, white cards with shadow, FAQ cards, dark final CTA band, dark footer. Button and number gradients use darker stops for contrast.
- Images: `<folder>/images/*-1200.jpg` and `*-800.jpg` (srcset). Hero image `loading="eager"`, the rest `lazy`, with width/height set.
- Legal: privacy policy and the 特定商取引法 notice link to the Landy LP (`https://webdesign.neural-seeds.com/#privacy`, `#tokushoho`; the hash opens the modal once the Landy LP change is live).
- Contact: mailto + address + copy button only (no form).
- `_headers`: `X-Robots-Tag: noindex` on `*.pages.dev` only, so the pages.dev copies are not indexed.

## Photos (replace a file with the same name and size to swap a photo)

All photos are 3:2. Each one has two files: `-1200.jpg` (1200x800) and `-800.jpg` (800x533). Keep both, same names. The footer of each page says 「※写真はイメージです」.

| File (both sizes) | Page | Where on the page | alt text | Loading |
|---|---|---|---|---|
| `hub/images/hub-hero-1200.jpg`, `hub-hero-800.jpg` | Hub (neural-seeds.com) | Hero, right of the main heading | 沖縄の商店街を歩く外国人旅行者 | eager |
| `hub/images/hub-traveler-1200.jpg`, `hub-traveler-800.jpg` | Hub | 「なぜ、作っているのか」, left of the two cards | スマホでお店を探す旅行者と、手を振って迎える店主 | lazy |
| `ship/images/yuimaru-hero-1200.jpg`, `yuimaru-hero-800.jpg` | Yuimaru Ship LP (yuimaru-ship.box-pals.com) | Hero, right of the main heading | お土産店の店主が、梱包した荷物を外国人のお客さんに渡す様子 | eager |
| `ship/images/yuimaru-packing-1200.jpg`, `yuimaru-packing-800.jpg` | Yuimaru Ship LP | 「使い方」, below the 3 steps, left of 「現在、お店の負担0円で提供中」 | やちむんを紙で包んで段ボール箱に梱包する様子 | lazy |

- If the new photo shows something different, also update its `alt` in the page's `index.html`.
- A different aspect ratio is cropped to 3:2 (`object-fit: cover`); for a different ratio, also change `width`/`height` on the `<img>`.
