# Mesa de Casa · ordering with micro front-ends

A restaurant ordering system split into **three independent Next.js apps**, joined in the browser with **Module Federation**. The customer browses the menu, adds dishes and follows the quantity and order total in Brazilian reais.

Built as an exercise for the EBAC course module on micro front-end architecture. The app's interface is in Portuguese.

## Features

- Menu with dishes, descriptions and prices.
- Order that groups repeated dishes and computes the total.
- Each part runs on its own or integrated on the same screen.
- Responsive layout: on narrow screens, the order moves below the menu.

## Architecture

| App | Port | What it does |
|---|---:|---|
| `container` | 3000 | Builds the page and loads both remotes with `React.lazy` and `Suspense` |
| `cardapio` (menu) | 3001 | Exposes the `Cardapio` component and emits the chosen dish |
| `pedido` (order) | 3002 | Exposes the `Pedido` component, groups dishes and sums the total |

The apps share no state. The menu dispatches a `CustomEvent` named `mesa:adicionar-prato` on `window`, carrying `id`, `name`, `description` and `cents` (the price in integer cents, to avoid rounding errors). The order listens for that event, validates the fields and updates its own state. The event contract and the currency formatting live in `shared/contract.js`, used by both sides.

The container fetches each remote's `remoteEntry.js`. The `CARDAPIO_URL` and `PEDIDO_URL` variables let you point to other addresses.

## Tech stack

- Next.js 14 (Pages Router) and React 18
- Module Federation with `@module-federation/nextjs-mf` and Webpack 5
- npm workspaces, `concurrently` and `cross-env`

## Getting started

Requirements: Node.js 22 or 24 and npm.

```bash
npm ci
npm run dev
```

Open http://localhost:3000. The first load takes a moment, because the three projects compile together.

To run a single app:

```bash
npm run dev -w cardapio
npm run dev -w pedido
npm run dev -w container
```

For a production build, run `npm run build -w <app>` and then `npm run start -w <app>` for each one.

### Testing the order app on its own

With the order app open at http://localhost:3002, run this in the browser console:

```js
window.dispatchEvent(new CustomEvent('mesa:adicionar-prato', {
  detail: { id: 'teste', name: 'Prato de teste', cents: 1000 }
}))
```

The order should show one item and R$ 10,00.

## Project structure

```text
apps/
  container/   # app that puts the parts together
  cardapio/    # menu remote
  pedido/      # order remote
shared/
  config.cjs   # Module Federation configuration
  contract.js  # event name and currency formatting
  base.css     # shared styles
```

## Author

Built by **Lucas de Oliveira**, Python back-end developer.

[ilucasoliveira.dev](https://ilucasoliveira.dev/en/) · [LinkedIn](https://www.linkedin.com/in/ilucasoliveira/) · [GitHub](https://github.com/ilucasoliveira)
