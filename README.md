# Neural-Seed-Sites

Static landing pages (no build step). Each folder is one Cloudflare Pages project.

| Folder | Page | Production domain (not attached yet) | Pages project |
|---|---|---|---|
| `hub/` | Neural Seed (hub) | neural-seeds.com | `neural-seed-hub` |
| `ship/` | Yuimaru Ship LP | yuimaru-ship.box-pals.com | `yuimaru-ship-lp` |

- Analytics: set `ga4` and `clarity` in `window.NS_ANALYTICS` in each `index.html` (placeholders now). They load only on the production host.
- Sea photo: set `--hero-image` in `:root` (e.g. `url('/images/sea.webp') center / cover`).
- Legal: privacy policy and the 特定商取引法 notice link to the Landy LP (`https://webdesign.neural-seeds.com/#privacy`, `#tokushoho`; the hash opens the modal once the Landy LP change is live).
- Contact: mailto + address + copy button only (no form).
