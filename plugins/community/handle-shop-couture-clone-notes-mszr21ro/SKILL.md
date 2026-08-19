# Handle Shop Couture Clone Notes

## Source
- Original URL: https://handleshopcouture.com/
- Source repository: no public repository found through GitHub search.
- Original author: Handle Shop Couture; the storefront is served by Shopify.
- License: no source or asset license was found. Deployment and reuse rights are unknown.
- Attribution: retain attribution for internal study; obtain permission before public or commercial use of the brand, copy, photography, or fonts.

## Stack
- Static HTML, CSS, and vanilla JavaScript in `index.html`.
- No runtime framework, package dependency, analytics, tracking, or remote asset request.
- Playwright is installed only for local reconnaissance and verification scripts.

## Scope
- Complexity: L6 Shopify commerce storefront.
- Mode: responsive presentation-layer prototype, not a Shopify mirror.
- High-fidelity areas: palette, locally hosted Jost typography, header hierarchy, hero treatment, product/editorial imagery, collection and product grids, footer, and responsive breakpoints.
- Approximated areas: homepage content density, review content, hero rotation, search, cart, wishlist, and newsletter behavior.
- Excluded: checkout, customer accounts, live catalog/inventory, payment, Shopify APIs, product and collection routes, and third-party review/search services.
- Main risks: no public license was located; original route reconnaissance was partly rate-limited; this clone is materially shorter and less content-dense than the live storefront.

## Run
```bash
python3 -m http.server 8123
```
Open http://127.0.0.1:8123/.

## Implementation
- Rebuilt the homepage as one responsive static document using harvested local images and fonts.
- Added rotating hero slides, navigation anchors, search/cart/mobile drawers, quick add, wishlist persistence, newsletter validation, Escape dismissal, focus return, and localStorage-backed cart state.
- Added semantic labels, visible focus styles, 44px controls, and `data-od-id` markers on major regions and repeated cards.
- Checkout is deliberately disabled and clearly identified as prototype behavior.

## Original vs Clone
| Area | Original | Clone | Difference | Evidence |
|---|---|---|---|---|
| Hero | Shopify media carousel | Three local full-bleed image slides | Video omitted | `RECON/screenshots/*-1440.png` |
| Navigation | Deep collection menus and routes | Responsive anchor navigation and mobile drawer | No secondary routes | `RECON/interactions/clone-interactions.md` |
| Commerce | Live product, account, and checkout flows | Search, wishlist, local cart, disabled checkout | No backend or inventory | `RECON/interactions/clone-interactions.json` |
| Content | 148 images, 201 links, 5,236px desktop height | 26 images, 34 links, 4,344px desktop height | Deliberately compact prototype | `RECON/comparison.md` |
| Mobile | Shopify mobile storefront | 390px responsive grid and drawers | Clone is 833px taller due to stacked review/guarantee content | `RECON/visual-diff-390.json` |

## Assessment
- Source evidence: 3/5; strong homepage captures, but several secondary routes were rate-limited or closed.
- Structural fidelity: 2/5; all primary homepage concepts are represented, but source DOM density and routes are not reproduced.
- Visual fidelity: 2/5; palette/type/assets match, while whole-page pixel diff is 37.84% desktop and 41.42% mobile due to content and height differences.
- Motion/interaction: 4/5; core prototype interactions work with no console or network errors.
- Responsive: 4/5; verified at 1440, 768, and 390px.
- Functional completeness: 3/5 for prototype scope, 1/5 relative to the complete Shopify storefront.
- Content replacement: 4/5; captured local source assets are used and runtime is self-contained.
- Legal/deployment risk: 1/5; licensing and public deployment rights are unknown.
- Overall: suitable as a local storefront study, not a production or publishable commerce replacement.

## Replacement Map
- Copy and product data: `index.html` markup and the `products` array.
- Images: `assets/images/handleshopcouture.com/`.
- Colors: `:root` variables near the top of `index.html`.
- Fonts: local `@font-face` rules in `index.html`; files are under `assets/fonts/cdn.shopify.com/`.
- Interactions: the inline script at the end of `index.html`.

## Verification
- [x] Local server loads with zero console warnings, console errors, page errors, or runtime network events.
- [x] Screenshots captured at 1440, 768, and 390px in `RECON/screenshots/`.
- [x] Interaction probe completed 22 actions with 12 observable state changes.
- [x] Strict fidelity gates found no font, image, or key palette failures.
- [x] Desktop and mobile visual diffs generated in `RECON/visual-diff-*.json` and `.png`.
- [x] Clone route map and clone interaction probe regenerated after the final font cleanup.
- Not verifiable: checkout/account/inventory integrations, complete route fidelity, asset publication rights, and original interactions evidence (the original interaction JSON was unavailable).
- Audit note: `CLONE_AUDIT.md` still reports external URLs inside the staged skill/reference files and package lock, plus expected source-brand residue in this faithful local study. No external URL is referenced by `index.html` or its runtime assets.

## Provenance

Formalized by Open Design from candidate 7fff3c56-03db-451c-b87e-5b30c4e697dd.
