# MERN E-Commerce Store

A full-stack E-Commerce web application developed using the MERN Stack (MongoDB, Express.js, React.js, and Node.js).

## Features

- User Registration and Login
- JWT Authentication
- Product Browsing
- Category and Brand Filters
- Shopping Cart
- Wishlist / Favorites
- Product Reviews and Ratings
- PayPal Payment Integration
- Admin Dashboard
- Role-Based Access Control
- Product Image Upload
- Sales Analytics Dashboard

## Tech Stack

- **Frontend:** React.js, Redux Toolkit, Tailwind CSS
- **Backend:** Node.js, Express.js
- **Database:** MongoDB, Mongoose
- **Authentication:** JWT
- **Payment Gateway:** PayPal

## Project Structure

```text
MERN-Ecommerce-Store/
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── utils/
│   └── index.js
├── frontend/
├── package.json
├── package-lock.json
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Rashmijakhar05/MERN-Ecommerce-Store.git
cd MERN-Ecommerce-Store
```

### 2. Install Dependencies

Install backend dependencies:

```bash
cd backend
npm install
```

Install frontend dependencies:

```bash
cd ../frontend
npm install
```

### 3. Environment Variables

Create the required `.env` files and configure your MongoDB connection string, JWT secret, PayPal credentials, and other required environment variables.

Never share your secret credentials publicly.

### 4. Run the Application

Run the backend and frontend in separate terminals using the scripts configured in their respective `package.json` files.

## Author

**Rashmi Jakhar**

- GitHub: [Rashmijakhar05](https://github.com/Rashmijakhar05)
