# ATTACK — Games & Gaming Components Store

A single-file, zero-build storefront (`index.html`) selling games and gaming
components, with search, wishlist, spec comparison, and a simulated checkout.
No dependencies to install — it's plain HTML/CSS/JS plus Google Fonts.

## Deploy to Vercel (free) — pick one

### Option A: Vercel website (no terminal needed)
1. Go to https://vercel.com/new
2. Choose **"Deploy without Git"** / drag-and-drop, and drag this whole
   `attack-store` folder (or just `index.html`) onto the page.
3. Click **Deploy**. Vercel gives you a live `*.vercel.app` URL in ~10 seconds.

### Option B: Vercel CLI
```bash
npm i -g vercel        # one-time install
cd attack-store
vercel                 # follow the prompts (first deploy = preview)
vercel --prod          # promote to your production URL
```

### Option C: GitHub + Vercel (auto-redeploy on every push)
1. Push this folder to a new GitHub repo.
2. In Vercel, click **Add New → Project**, import that repo.
3. Framework preset: **Other** (it's static — no build command needed).
4. Deploy. Every future `git push` redeploys automatically.

No environment variables, build step, or backend are required — `vercel.json`
in this folder just sets clean caching headers.

## Local preview
Just double-click `index.html`, or serve it locally:
```bash
npx serve .
```

## What's inside
- **Pricing in INR** — all prices formatted `₹1,23,456` style via `en-IN`
  locale, with realistic Indian market rates for games and components
- **Catalog** — 18 fictional products (8 games, 10 components), each with a
  primary image + 4-image gallery, category/type filters, search, and sorting
- **Sidebar filters** — desktop left-hand sidebar (type, category, price
  range, rating); collapses into a swipe-up bottom sheet on mobile
- **Product image carousel** — arrows, clickable thumbnails, and touch-swipe
  support inside the product detail modal
- **Wishlist** — heart-toggle on every card, own drawer, "move to cart"
- **Compare** — pick up to 3 components, see a full spec-sheet comparison table
- **Simulated payment gateway** — 3-step checkout (shipping → payment →
  confirmation) with card auto-formatting/validation, a "Processing Secure
  Payment" overlay, and a mock OTP verification screen (any 6 digits work —
  it's a demo gateway, not connected to a real processor)
- **Micro-interactions** — skeleton loaders on load/filter changes, a 3D tilt
  effect on product cards, magnetic hover on primary buttons
- Fully responsive, keyboard accessible (Esc closes overlays), no external
  JS frameworks

### A note on the product images
Two different problems needed two different solutions here:

- **Components are real, physical objects** — a keyboard, a chair, a monitor.
  These now use **real photography from Unsplash** (free for commercial use,
  no attribution required under the [Unsplash License](https://unsplash.com/license)),
  one representative photo per category, with the modal gallery generating
  four "angles" from it via crop/pan/filter variants so browsing still feels
  like flipping through a real product gallery.
- **Games are fictional titles** that were invented for this demo — Nova
  Front: Siege, Ashen Realms II, etc. don't exist, so a real stock screenshot
  would actively mislead (it would look like a screenshot of a specific real
  game). Those use **distinct hand-drawn vector art per genre** instead
  (Action, RPG, Racing, Strategy, Horror, Multiplayer each get their own
  icon and accent color), so a shelf of game cards reads as six different
  genres rather than one repeated placeholder.

See `COMPONENT_IMAGE` (real photo URLs, swap in your own product photography
whenever you have it) and `GAME_GENRE_ICON` / `productArt()` (the generated
game art) in `index.html` to customize further.

All data lives in-memory (the `PRODUCTS` array and `state` object in
`index.html`) — refreshing the page resets the cart/wishlist, since this is a
front-end demo with no backend or database attached.
