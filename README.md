# Audioverse storefront

This React client lets shoppers browse electronics, save products, manage a cart and review purchases. The separate Audioverse API supplies the product catalog and creates Stripe Checkout sessions.

[Backend](https://github.com/Aryan-Dahiya-23/Audioverse-backend) · [Full-stack project](https://github.com/Aryan-Dahiya-23/Audioverse)

## Start the storefront

1. Start the backend on port 4000 with a populated development catalog. Configure its CORS origin and checkout return URLs for `http://localhost:3000`.
2. Create `.env.local` beside `package.json` with the API origin, without a trailing slash.

   ```dotenv
   REACT_APP_URL=http://localhost:4000
   ```

3. With Node.js and npm installed, run the following from this directory.

   ```sh
   npm ci
   npm start
   ```

Open [the catalog](http://localhost:3000/products). Restart the development server after editing the environment file. React embeds the API origin at build time. Keep payment credentials in the backend.

## Work on the client

[App.jsx](src/App.jsx) defines navigation. [Pages](src/pages) compose the [store components](src/components). Use [Check a shopper journey](docs/shopper-flow.md) to follow a browser action to its API call.

Run `npm test` for the interactive React test runner or `npm run build` to generate the production bundle in `build/`. A static host needs an index fallback for direct visits to nested routes.
