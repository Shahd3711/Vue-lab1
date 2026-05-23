# Lab 1 — Product Page 𐙚

**VueJS Course · Day 1**  
Data Binding, Directives & Computed Properties

## Project Setup

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Compile and Minify for Production

```sh
npm run build
```

### Lint with ESLint

```sh
npm run lint
```

### Format with Prettier

```sh
npm run format
```

## Vue Features Used

| Feature | Purpose |
|---|---|
| `{{ }}` | Product name, description, price, badge |
| `:src` | Image binding |
| `:class` / `:style` | Conditional badge color |
| `v-for` | Tags list & related products |
| `v-if` | Show original price only when discount > 0 |
| `computed` | Calculate discounted price |

## Bonus

`isAvailable` boolean added to product data — shows "Out of Stock" badge and disables the buy button when `false`.
