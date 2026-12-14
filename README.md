# SHITCO — Fine Excrement Co. 💩

A complete, self-contained storefront for selling literal shit. One file, zero
dependencies, zero network requests — it loads fast even on a computer carried
aboard Voyager 1.

## How to run

Just open `index.html` in any browser. That's it.

(Optionally serve it: `python -m http.server 8000` in this folder, then visit
http://localhost:8000)

## Demo account

- Email: `demo@shitco.example`
- Password: `turbid123`

Or create your own account via "Create account".

## Features

- **Catalog** — 14 specimens across 6 categories: Liquid, Solid, Gaseous,
  Powder, Crystallised, and Rare Reserves. Ratings, stock levels, sale/rare tags.
- **Search & sort** — live search, filter by category, sort by price/rating/name.
- **Cart** — slide-out drawer, quantity controls, stock limits, free shipping
  over €100, persists across visits.
- **Secured login** — sign up / sign in / sign out. Passwords are never stored
  in plaintext (SHA-256 with a unique random salt per user via WebCrypto).
  Checkout requires an account; order history is kept per user.
- **Fancy effects** — animated gold-sheen headline, floating emojis, scroll
  reveal on cards, hover lift, badge pop animation, toasts. All animations
  respect `prefers-reduced-motion`.
- **Responsive** — tested at desktop, tablet and phone widths.

## Security notes

- No user input is ever injected as HTML (everything rendered via
  `textContent`) — no XSS vectors.
- Password hashing: SHA-256(salt + password), 16-byte random salt per user.
- All `localStorage` reads are defensive (try/catch + schema checks).
- No external scripts, fonts, or trackers — nothing to tamper with.

Note: this is a frontend demo. Accounts, cart and orders live in the browser's
localStorage; there is no real backend or payment processing.

## Tests

`test-auth.cjs` — run with `node test-auth.cjs`. Covers signup/signin
round-trip, wrong-password rejection, duplicate-email rejection, plaintext
leak check, salt uniqueness, corrupt-storage resilience. Result: 8/8 passed.