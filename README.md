# Paradise Nursery - e-Plant Shopping

A React shopping app for a plant nursery. Browse plants by category, add them to a cart, change quantities and see the running total. Cart state is managed globally with Redux Toolkit.

**Live site:** https://adi-samson7.github.io/e-plantShopping/

## Features

- **Product listing** - plants grouped by category (name, image, description, price), rendered with `map()` from a `plantsArray`.
- **Add to Cart** - each plant has a button that dispatches `addItem`. After adding, the button is disabled and reads "Added to Cart".
- **Cart icon count** - the navbar cart icon shows the total number of items, read from the Redux store.
- **Cart page** - per-item quantity (+ / -), per-item subtotal, delete button, and the total cart amount.
- **Continue shopping** - returns to the product listing from the cart.
- **Checkout** - placeholder alert; checkout is not implemented.

## Tech stack

- React 18 with Vite
- Redux Toolkit and React-Redux
- gh-pages for deployment

## Project structure

    src/
      main.jsx        Wraps <App /> in the Redux <Provider store={store}>
      store.js        configureStore with the cart reducer
      CartSlice.jsx   Cart slice: addItem, removeItem, updateQuantity
      ProductList.jsx Product grid, Add to Cart, navbar and cart icon count
      CartItem.jsx    Cart page: quantities, subtotals, total, delete, checkout

## Redux state

The store has a single `cart` slice with `items: []`. Each item is `{ name, image, cost, quantity }`.

| Action | Payload | Effect |
| --- | --- | --- |
| `addItem` | plant object | Adds the plant with quantity 1, or increments it if already in the cart |
| `removeItem` | plant name | Removes the item from the cart |
| `updateQuantity` | `{ name, quantity }` | Sets the item's quantity |

Decrementing an item at quantity 1 removes it from the cart.

## Getting started

    npm install
    npm run dev       # start the dev server
    npm run build     # production build into dist/

## Deployment (GitHub Pages)

`vite.config.js` sets `base: "/e-plantShopping/"` to match the repository name.

    npm run deploy    # runs predeploy (build), then publishes dist/ to the gh-pages branch

In the repository, open Settings, then Pages, and select the `gh-pages` branch as the source.
