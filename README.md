# ENRG Apparels — React Storefront

A React (Vite) frontend for the ENRG Apparels store: home, shop with category
filters, product detail, cart, checkout, login/register, and a custom
manufacturing page. Styled around a garment-hangtag visual identity (dashed
"stitch" borders, mono spec labels, safety-orange accent).

It's built to talk to your existing Express + SQLite backend (`server.js`,
`db.js`) — the one mounting `/api/auth`, `/api/products`, `/api/orders`.

## What's inside

```
src/
  api/client.js        — all fetch calls to the backend live here
  context/              — cart + auth state (persisted to localStorage)
  components/           — Navbar, Footer, ProductCard
  pages/                 — Home, Shop, ProductDetail, Cart, Checkout,
                           OrderConfirmation, Login, Register, Custom
dist/                    — pre-built static files, ready to upload as-is
```

## ⚠️ One thing to check: API endpoints

Your `routes/`, `middleware/`, and `public/` folders didn't come through in
the upload (only `server.js`, `db.js`, and `package.json` did — folders seem
to not upload as a batch). So the exact request/response shape of
`routes/auth.js`, `routes/products.js`, and `routes/orders.js` is unknown.

Everything in this app calls through **one file**: `src/api/client.js`. It
currently assumes:

| Action | Method | Path |
|---|---|---|
| List products | GET | `/api/products` |
| Get one product | GET | `/api/products/:id` |
| Register | POST | `/api/auth/register` |
| Login | POST | `/api/auth/login` |
| Logout | POST | `/api/auth/logout` |
| Create order | POST | `/api/orders` |

If your real routes differ, you only need to edit `src/api/client.js` —
nothing else in the app needs to change. If you send me the contents of your
`routes/` folder as individual files, I can match them exactly.

## Running locally (with your backend)

```bash
npm install
npm run dev
```

This starts Vite on `http://localhost:5173` and proxies `/api/*` calls to
`http://localhost:3000` (your Express server) — see `vite.config.js`. Run
your backend (`node server.js`) alongside it.

## Building for deployment

```bash
npm install
npm run build
```

This outputs static files to `dist/`. That folder is already included in
the zip, pre-built, so you can skip straight to deploying if you don't want
to run these commands yourself.

## Deploying "from the browser" (no local build needed)

Any static host that lets you drag-and-drop or upload a folder will work:

- **Netlify Drop** (app.netlify.com/drop): drag the `dist` folder in. A
  `public/_redirects` file is included so client-side routing works.
- **Vercel**: import the project, or upload `dist/` directly. A
  `vercel.json` rewrite rule is included for the same reason.
- **cPanel / shared hosting file manager**: upload the *contents* of `dist/`
  into `public_html` (or a subfolder).
- **GitHub Pages**: push this repo, then point Pages at the `dist` folder
  (or use a GitHub Action to build it).

### Connecting to your live backend

Before building, set `VITE_API_URL` to wherever your Express server is
deployed (Railway, Render, a VPS, etc.):

```bash
cp .env.example .env
# edit .env:
# VITE_API_URL=https://your-backend-domain.com
npm run build
```

If the frontend and backend end up served from the **same domain**, you can
leave `VITE_API_URL` blank — requests will just go to a relative `/api/...`
path.

## Notes

- Product images are expected at whatever path your `db.js` stores in the
  `image` column (e.g. `img/product_001.jpg`), served statically by your
  Express app's `public/` folder. `imageUrl()` in `client.js` prefixes that
  path with `VITE_API_URL` automatically.
- Cart and logged-in user are persisted to `localStorage` so they survive a
  page refresh.
- No admin dashboard is included yet (this build is the customer-facing
  storefront) — happy to add one if you need it.
