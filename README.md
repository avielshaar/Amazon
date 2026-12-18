# Amazon Clone

A storefront on the MERN stack: a product catalog served by a REST API, a product page, a cart with stock checks, and JWT sign up / sign in. The React frontend and the Express backend are deployed separately on Vercel.

This is a learning project, not a shop. It is a copy of the Amazon layout with a small catalog of seeded products.

| | |
| --- | --- |
| Live storefront | https://amazon-frontend-liard.vercel.app/ |
| API | https://amazon-backend-nine.vercel.app/api/v1/products |

## What it does

- **Catalog.** The home page loads every product from the API and shows it as a grid of cards with image, title, star rating, review count, price and an Add to Cart button. A product with `countInStock: 0` shows a disabled Out of Stock button instead.
- **Product page.** `/product/:token` fetches one product by its `token` field and shows the image, the description, a price and stock card, and Add to Cart. Adding from here goes straight to the cart.
- **Cart.** Items, quantities and the subtotal live in React context (`useReducer`) and are mirrored to `localStorage`, so the cart survives a reload. The plus button asks the API for the product before it increases the quantity, and refuses to go past `countInStock`. The minus button stops at one, and the trash button removes the item.
- **Accounts.** Sign up hashes the password with bcrypt on the server and returns a JWT (7 day expiry). Sign in checks the password against the hash and returns the same shape: user id, name, email and token. The header shows the name and a sign out option that clears the stored user and cart.
- **Feedback.** Toasts for API errors, a spinner while a request is in flight, and a message box when a request fails.

## Where the cart stops

The checkout button on the cart page sends you to `/signin?redirect=/shipping`, and there is no `/shipping` route, no order model, and no payment step. `src/Pages/Shipping.jsx` contains a shipping form, but it is not mounted in `App.jsx` and its submit handler navigates to a `/payment` route that does not exist either. So the flow ends at the cart by design of what was built, not by a bug in the cart itself.

Two other pieces are placeholders: the search box in the header has no handler, and no route is protected by the token (the API checks the password at sign in, but product requests are public).

## API

| Method | Path | What it does |
| --- | --- | --- |
| GET | `/api/v1/products` | Every product |
| GET | `/api/v1/products/:id` | One product by Mongo id |
| GET | `/api/v1/products/token/:token` | One product by its `token` field |
| POST | `/api/v1/users/signup` | Create a user, returns the user and a JWT |
| POST | `/api/v1/users/signin` | Check credentials, returns the user and a JWT |

There is no seed endpoint: an earlier unauthenticated one that wiped and re-inserted the database was removed for security. `backend/data.js` holds only the product catalog, for local use.

## Project layout

```
Amazon/
├── backend/
│   ├── controllers/     products, users
│   ├── models/          Product, User
│   ├── routes/          productsRouter, usersRouter
│   ├── data.js          product catalog (local use only, not served)
│   ├── utils.js         JWT signing
│   ├── index.js         Express app, Mongo connection
│   └── vercel.json      serverless entry
└── frontend/
    ├── src/
    │   ├── Components/  cart, product, header, footer, rating, search box
    │   ├── Pages/       HomePage, Description, Cart, SignIn, SignUp, Shipping
    │   ├── Reducers/    home page, product page, store
    │   ├── Store.jsx    context + useReducer
    │   └── main.jsx     axios base URL per environment
    └── vite.config.js
```

## Run it locally

You need Node.js 18 or newer and a MongoDB database (local or Atlas).

Backend:

```bash
cd backend
npm install
# create backend/.env, see the variables below
npm run dev
```

`npm run dev` runs `nodemon index.js`, which reads `PORT` (default 8080) and serves `/api/v1/*`.

Frontend:

```bash
cd frontend
npm install
npm run dev
```

Vite serves on port 5173 and proxies nothing: `src/main.jsx` sets `axios.defaults.baseURL` to `http://localhost:8080` in development and to the deployed backend in a production build.

Note: there is no HTTP seed endpoint, so a fresh local database starts empty and the home page renders an empty grid until products are inserted into MongoDB directly (the catalog in `backend/data.js` can be loaded with a local script).

## Environment variables

`backend/.env`:

```env
PORT=8080
MONGO_CONNECTION_STRING=mongodb+srv://<user>:<password>@<cluster>/Amazon
JWT_PW=replace_with_a_long_random_string
```

The code reads `MONGO_CONNECTION_STRING` and `JWT_PW`. The names matter: `JWT_SECRET` is not used.

## Deployment

The frontend is a static Vite build on Vercel, with `frontend/vercel.json` rewriting every path to `index.html` so client side routes resolve. The backend is a second Vercel project built from `backend/vercel.json`, which builds `*.js` with `@vercel/node`. The deployed frontend points at `https://amazon-backend-nine.vercel.app`.

The backend allows every origin (`cors()` with no options) and accepts JSON and urlencoded bodies.

## Contributors

- Aviel Shaar ([@avielshaar](https://github.com/avielshaar))
- Ori Bennett ([@OriBennett](https://github.com/OriBennett))
