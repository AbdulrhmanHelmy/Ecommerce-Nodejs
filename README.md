# Ecommerce Node.js API

Express and MongoDB backend for the [Next.js ecommerce storefront](https://github.com/AbdulrhmanHelmy/-Ecommerce-NextJS). Express routes delegate HTTP handling to controllers. Mongoose models represent users, products, orders, and promotion codes. User documents also hold cart and wishlist data.

| Route prefix | Responsibilities |
| --- | --- |
| `/api/products` | Catalog browsing and product lookups by slug, ID, code, category, team, or brand. |
| `/api/auth` | Registration, sign-in, and current account. |
| `/api/users` | Storefront sign-in, profile, cart, wishlist, and order operations. |
| `/api/promo` | Promotion-code lookup and management routes. |
| `/api/admin` | Administration for products, orders, promotions, and users. |

Sign-in issues a JWT. The storefront sends it in the `Authorization: Bearer` or `x-auth-token` header, depending on the page. Route middleware verifies the token for signed-in user operations, and the admin middleware applies to protected management routes. Review individual route policies before deploying. Some promotion and management routes are public in the current implementation.

## Local development

Use Node.js 20 or newer and a MongoDB instance. Set `MONGO_URI`, `JWT_SECRET`, and optionally `PORT` in a local `.env`. Use a unique development signing secret. Start the API and run the existing product-slug tests:

```sh
npm ci
node server.js
```

In another shell, run `node --test`. The default API origin is `http://localhost:5000` and `GET /` responds with a service status message. Configure the storefront to use `http://localhost:5000/api`.
