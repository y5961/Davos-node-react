# Home Accessories Store

An online store for home accessories, with a product catalog, a cart that is saved per user, and a management area for admins.

<!-- Add screenshots here: product list, cart, admin product management -->
<!-- ![Product list](docs/products.png) -->

## Features

- Product catalog with category filtering and a page for each product
- Register and log in with JWT authentication
- A shopping cart that is saved per user: add and remove items
- Admin area: add, edit and delete products (protected by an admin middleware)

## Tech stack

| Layer | Technologies |
|---|---|
| Client | React 19, React Router 7, Redux Toolkit, PrimeReact, Axios |
| Server | Node.js, Express 5, RESTful API |
| Database | MongoDB with Mongoose |
| Security | JWT, bcrypt password hashing, CORS configuration |

## Project structure

```
server/
  config/        DB connection and CORS options
  controllers/   auth, cart and product logic
  middleware/    verifyJWT, verifyAdmin
  models/        User, Product, Cart
  routes/        API routes
client/
  src/components/  pages and UI components
  src/store/       Redux store and user slice
```

## Getting started

**Requirements:** Node.js 20+, MongoDB

```bash
# Server
cd server
npm install
# Create a .env file (see .env.example):
#   PORT=5000
#   DB_URI=mongodb://localhost:27017/store
#   ACCESS_TOKEN_SECRET=<a long random string>
npm run dev

# Client
cd ../client
npm install
npm start
```
