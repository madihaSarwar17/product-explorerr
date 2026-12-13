# Product Explorer (React)

A mini e-commerce app built with React, React Router, Context API + useReducer.
Data source: [DummyJSON](https://dummyjson.com/products).

## Features
- Product list with loading and error states
- Debounced (500ms) search via custom `useDebounce` hook + category filter
- Product detail page at `/product/:id`
- Cart (Context API + useReducer): add, remove, update quantity
- Navbar shows total item count
- Cart persisted in localStorage

## Setup
```bash
git clone <your-repo-url>
cd product-explorer
npm install
npm run dev
```
Open http://localhost:5173

## Structure
```
src/
  components/  Navbar, ProductCard, Loader, ErrorMessage
  hooks/       useDebounce
  context/     CartContext (reducer + provider)
  pages/       Home, ProductDetail, Cart
```
