# E-Commerce Online Store (Full-Stack)

A full-stack e-commerce web application that allows users to browse products, view detailed product information, manage a shopping cart, and review purchase totals.  
This project is designed to model **real-world e-commerce architecture**, with a backend that owns business logic and a frontend that consumes a clean API.

> **Focus:** API-first design, server-side cart logic, and scalable architecture — not payments or authentication (yet).

---

## Features

### Product Browsing
- Products page displaying:
  - Product image
  - Name
  - Price
  - Short description
  - “Add to Cart” action
- Product details page with:
  - Unique product ID
  - Full description
  - Pricing
  - Similar products
  - Navigation back to the products list

### Shopping Cart
- Add products to cart
- Adjust item quantities
- Remove items from cart
- View per-item subtotals
- View total purchase cost
- Server-calculated totals (no client-side price trust)

### Architecture Highlights
- Backend owns all pricing and cart logic
- Frontend acts as a client consuming a REST API
- Cart state persists across page navigation
- Database schema designed for future expansion

---

## Tech Stack

### Backend
- **FastAPI** – High-performance Python API framework
- **Uvicorn** – ASGI server
- **SQLite** – Lightweight relational database (upgradeable)
- **SQLAlchemy** – ORM for database modeling
- **Pydantic** – Request/response validation
- **Swagger/OpenAPI** – Auto-generated API documentation

### Frontend
- **React** (Vite)
- **JavaScript (ES6+)**
- **CSS / UI components**

---

## Project Structure

backend/
app/
main.py # FastAPI application entry point
database.py # Database connection and session management
models.py # SQLAlchemy models
schemas.py # Pydantic schemas
crud.py # Database operations

bash
Copy code
routers/
  products.py    # Product-related endpoints
  cart.py        # Cart-related endpoints
frontend/
src/
pages/
components/
api/

yaml
Copy code

---

## API Overview

### Products
- `GET /api/products`  
  Retrieve all products

- `GET /api/products/{id}`  
  Retrieve full product details and similar products

### Cart
- `POST /api/cart/add`  
  Add a product to the cart

- `GET /api/cart`  
  Retrieve cart contents and totals

- `PUT /api/cart/update`  
  Update product quantity

- `DELETE /api/cart/remove/{product_id}`  
  Remove product from cart

All cart totals are calculated server-side.

---

## Setup & Running Locally

### Backend
```bash
cd backend
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```


