# Simple eCommerce Express BWA

A simple eCommerce REST API built with Express.js, Prisma ORM, and PostgreSQL. This project is based on the [MERN Simple eCommerce Express.js](https://buildwithangga.com/kelas/mern-simple-ecommerce-express-js) course from BuildWithAngga.

## Features

- User registration & login (JWT authentication)
- Product CRUD with image upload (multer)
- Inventory management
- Cart management
- Invoice/checkout system
- Statistics endpoints
- Secure cookie handling

## Tech Stack

- Node.js & Express.js
- PostgreSQL & Prisma ORM
- Multer (file upload)
- JWT (authentication)
- dotenv (environment config)

## Getting Started

### 1. Clone the repository

```sh
git clone https://github.com/reynaldiarya/Simple-eCommerce-Express-BWA.git
cd Simple-eCommerce-Express-BWA
```

### 2. Install dependencies

```sh
npm install
```

### 3. Setup environment variables

Copy `.env.example` to `.env` and edit as needed:

```sh
cp .env.example .env
```

### 4. Setup database

Edit `DATABASE_URL` in `.env` to match your PostgreSQL setup.

Run Prisma migrations:

```sh
npx prisma migrate dev
```

### 5. Start the server

```sh
npm run dev
```

Server will run at [http://localhost:5000](http://localhost:5000)

## API Endpoints

### Auth

- `POST /api/auth/register` — Register user
- `POST /api/auth/login` — Login user
- `POST /api/auth/logout` — Logout user

### Products

- `GET /api/products` — List all products
- `POST /api/products` — Create product (with image upload)
- `PUT /api/products/:id` — Update product
- `DELETE /api/products/:id` — Delete product

### Inventory

- `GET /api/inventories` — List inventories
- `POST /api/inventories` — Create inventory

### Cart

- `GET /api/carts` — Get user's cart
- `POST /api/carts` — Add to cart

### Invoice

- `POST /api/invoice/checkout` — Checkout cart
- `GET /api/invoice` — List invoices

### Statistics

- `GET /api/statistics/range?start=YYYY-MM-DD&end=YYYY-MM-DD`
- `GET /api/statistics/single?date=YYYY-MM-DD`

## File Uploads

Uploaded product images are stored in `/uploads` and served statically at `/uploads`.
