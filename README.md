[restaurant_readme.md](https://github.com/user-attachments/files/36283202/restaurant_readme.md)
# 🍽️ Saffron Table – Restaurant Ordering & Table Booking App

A full-stack MERN application where customers can browse a menu, order food for delivery and reserve tables, while restaurant staff manage everything from an admin dashboard.

**Live demo:** https://restaurant-mern-amber.vercel.app

> The backend runs on Render's free tier, so the first request after a period of inactivity can take up to a minute.

---

## ✨ Features

### Customers
- Browse the menu with **category filters** and **search**
- Sign up and log in securely
- **Cart** with quantity controls and a live total
- **Checkout** with a delivery address (cash on delivery)
- **Order history** with live status (Pending, Preparing, Delivered)
- **Table booking** with date, time and guest count
- Booking requests that clash with an existing slot are rejected

### Admin dashboard
- Separate admin login
- View all orders and update their status
- View all bookings and approve or cancel them
- Add, edit and delete **menu items** with image upload
- Add, edit and delete **categories** with image upload
- Mark dishes as available or sold out

---

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, Vite, React Router, Context API, Axios, plain CSS |
| Backend | Node.js, Express |
| Database | MongoDB Atlas, Mongoose |
| Auth | JWT in httpOnly cookies, bcrypt |
| File uploads | Multer, Cloudinary |
| Deployment | Vercel (frontend), Render (backend), MongoDB Atlas (database) |

---

## 🏗️ Architecture

```
React (Vite) ──► Axios (credentials) ──► Express API ──► MongoDB Atlas
                                            │
                                            └──► Cloudinary (images)
```

- Login sets a **JWT in an httpOnly cookie**, so the token is never readable from JavaScript.
- A `protect` middleware guards customer routes and an `adminOnly` middleware guards admin routes.
- In production, Vercel **rewrites** `/api/*` to the Render backend, so the browser treats API calls as same-origin and the auth cookie works reliably.

---

## 📁 Project Structure

```
Restaurant_mern/
├── Backend/
│   ├── config/          # MongoDB and Cloudinary setup
│   ├── controllers/     # Business logic (auth, menu, cart, order, booking)
│   ├── middlewares/     # JWT auth, admin check, multer upload
│   ├── models/          # Mongoose schemas
│   ├── routes/          # Express routers
│   └── index.js
└── frontend/
    ├── src/
    │   ├── components/  # Navbar, MenuCard, route guards
    │   ├── context/     # Auth, Cart and Toast providers
    │   ├── pages/       # Customer pages and pages/admin
    │   └── api.js       # Axios instance and error handling
    └── vercel.json      # API rewrite and SPA fallback
```

---

## 🔌 API Reference

Base path: `/api`

| Area | Method | Endpoint | Access |
|---|---|---|---|
| Auth | POST | `/auth/register` | Public |
| | POST | `/auth/login` | Public |
| | POST | `/auth/admin/login` | Public |
| | POST | `/auth/logout` | Public |
| | GET | `/auth/is-auth` | Logged in |
| | GET | `/auth/profile` | Logged in |
| Category | GET | `/category/all` | Public |
| | POST | `/category/add` | Admin |
| | PUT | `/category/update/:id` | Admin |
| | DELETE | `/category/delete/:id` | Admin |
| Menu | GET | `/menu/all` | Public |
| | POST | `/menu/add` | Admin |
| | PUT | `/menu/update/:id` | Admin |
| | DELETE | `/menu/delete/:id` | Admin |
| Cart | GET | `/cart/get` | User |
| | POST | `/cart/add` | User |
| | DELETE | `/cart/remove/:menuId` | User |
| Orders | POST | `/order/place` | User |
| | GET | `/order/my-orders` | User |
| | GET | `/order/orders` | Admin |
| | PUT | `/order/update-status/:orderId` | Admin |
| Bookings | POST | `/booking/create` | User |
| | GET | `/booking/my-bookings` | User |
| | GET | `/booking/bookings` | Admin |
| | PUT | `/booking/update-status/:bookingId` | Admin |

---

## 🚀 Run Locally

### Prerequisites
- Node.js 18 or newer
- A MongoDB Atlas database (or local MongoDB)
- A free Cloudinary account

### 1. Clone

```bash
git clone https://github.com/divyaroy0909-droid/Restaurant_mern.git
cd Restaurant_mern
```

### 2. Backend

```bash
cd Backend
npm install
```

Create `Backend/.env`:

```env
PORT=5000
NODE_ENV=development
MONGO_URL=your_mongodb_connection_string
JWT_SECRET=a_long_random_string

ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=choose_a_strong_password

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Optional. Defaults to http://localhost:5173
CLIENT_URL=http://localhost:5173
```

Start the server:

```bash
npm run server      # with nodemon
# or
npm start
```

### 3. Frontend

```bash
cd frontend
npm install
```

Create `frontend/.env`:

```env
VITE_API_URL=http://localhost:5000/api
```

```bash
npm run dev
```

Open http://localhost:5173.

### 4. Get started as admin
1. Go to `/admin/login` and sign in with `ADMIN_EMAIL` and `ADMIN_PASSWORD`.
2. Add a **category** first, then add **menu items** to it.
3. Sign up as a normal customer in another browser to place orders and book tables.

---

## ☁️ Deployment

**Backend (Render)**
- Root directory: `Backend`, build command `npm install`, start command `npm start`
- Add every variable from the `.env` above, with `NODE_ENV=production`
- Set `CLIENT_URL` to your Vercel URL (no trailing slash)
- In MongoDB Atlas, allow network access from `0.0.0.0/0`

**Frontend (Vercel)**
- Root directory: `frontend`, framework preset Vite
- Environment variable: `VITE_API_URL=/api`
- In `frontend/vercel.json`, point the `/api/:path*` rewrite at your Render URL

---

## 🧠 What I Learned

- Designing a REST API with clear separation between routes, controllers and middleware
- Cookie-based JWT authentication and role-based authorisation
- How `SameSite`, `Secure` and CORS with credentials behave differently on localhost and in production
- Handling image uploads with Multer and Cloudinary
- Structuring React state with Context API and protecting routes by role
- Deploying a split frontend and backend, and keeping secrets out of Git

---

## 🔭 Future Improvements

- Online payments (Razorpay or Stripe)
- Email or SMS notifications for order and booking updates
- Real-time order tracking with WebSockets
- Reviews and ratings for dishes
- Pagination and search on the admin tables

---

## 👤 Author

**Divya Roy**
GitHub: [@divyaroy0909-droid](https://github.com/divyaroy0909-droid)

---

If you like this project, a ⭐ on the repo is appreciated.
