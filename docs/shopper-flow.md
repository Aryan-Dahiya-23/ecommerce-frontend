# Check a shopper journey

Start with the Network panel open and a development account. Keep Stripe in test mode.

| Browser route | What to check |
| --- | --- |
| `/products` and `/:category` | Compare a category with the full catalog. The [category page](../src/pages/CategoryPage.jsx) fetches `GET /products`. |
| `/product/:id` | Open a result and compare its name and price with the selected item. |
| `/signup` and `/signin` | The [sign-in form](../src/components/SignIn/SignIn.jsx) calls `/login`, then loads the customer by email through `/user`. |
| `/success` and `/orders` | After test payment, compare the purchase with the [order list](../src/components/Orders/Orders.jsx). |

## Follow the cart

Add an item, change its quantity and check the subtotal. Inspect the [cart component](../src/components/Cart/Cart.jsx) and its `POST /updateuser` request. Refresh to check the saved cart.

At checkout, the client posts `userEmail` and `subtotal` to `/create-checkout-session` and reads `session.url`. A response containing only `sessionId` belongs to the other checkout endpoint.

## Diagnose integration problems

- **Catalog request blocked** — compare the address bar origin with the backend CORS setting. If the browser calls the wrong host, restart the client after editing `REACT_APP_URL`.
- **Catalog returns an empty array** — use the backend catalog guide to populate MongoDB.
- **Checkout returns to the deployed site** — check the API’s Stripe return URLs.
- **Payment succeeds but the order is missing** — inspect the backend webhook delivery before repeating checkout. The redirect and order update happen independently.
