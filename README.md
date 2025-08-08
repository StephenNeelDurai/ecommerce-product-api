# E-commerce Product API
## Backend Developer - Stephen Neeldurai

## Tech Stack
- Node.js
- Express.js

## Setup Instructions

```bash
npm install
node server.js
```

## Endpoints

### GET /products
Returns all products.

### GET /products/:id
Returns a single product by ID.

### GET /products?category=Apparel
Filter products by category.

### POST /products
Add a new product (requires name, price, category).

## Sample cURL

```bash
curl http://localhost:3000/products
curl http://localhost:3000/products/1
curl "http://localhost:3000/products?category=Apparel"
curl -X POST http://localhost:3000/products -H "Content-Type: application/json" -d '{"name": "New Shirt", "price": 29.99, "category": "Apparel"}'
```