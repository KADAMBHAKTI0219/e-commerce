# 🛒 E-Commerce Platform (MERN Stack + Next.js Frontend) — PRD.md

## 📘 Project Overview
This is a **full-stack e-commerce platform** using **MERN (MongoDB, Express.js, React.js, Node.js)** with **Next.js** for the frontend. It includes **role-based authentication** for Admin, Seller, and User with dashboards and secure payment integration.

---

## 🚀 Tech Stack

### Frontend
- **Framework:** Next.js 14 (App Router)
- **Styling:** Tailwind CSS
- **State Management:** Redux Toolkit
- **Form Handling:** React Hook Form
- **API Calls:** Axios
- **Charts:** Recharts / Chart.js
- **Authentication:** JWT-based with middleware protection
- **UI Components:** shadcn/ui, Lucide Icons

### Backend
- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** MongoDB + Mongoose
- **Auth:** JWT + bcrypt.js
- **File Upload:** Cloudinary
- **Payment:** Stripe + PayPal
- **Validation:** Joi / express-validator
- **Logging:** Morgan / Winston

---

## 🧠 System Architecture

### User Roles
| Role | Access | Description |
|------|---------|-------------|
| **Admin** | Full Access | Manage all users, sellers, orders, and analytics |
| **Seller** | Partial Access | Manage their own products and orders |
| **User** | Limited | Can browse, buy, review, and track orders |

---

## 🔐 Authentication & Authorization

### Features:
- JWT-based auth
- Role-based authorization
- Password hashing (bcrypt)
- Forgot/Reset password via email
- Google / GitHub OAuth (optional)
- Refresh token system

### Endpoints:
| Method | Endpoint | Description |
|--------|-----------|-------------|
| POST | `/api/auth/register` | Register user or seller |
| POST | `/api/auth/login` | Login |
| GET | `/api/auth/me` | Get logged-in user info |
| POST | `/api/auth/logout` | Logout |

---

## 🧾 Modules Overview

### 1️⃣ User Module
- Register, login, manage profile
- View orders, wishlist, addresses

### 2️⃣ Product Module
- CRUD for products (Admin/Seller)
- Category, tags, stock, images
- Ratings & reviews

### 3️⃣ Order Module
- Place and manage orders
- Track order status
- Seller sees only their orders

### 4️⃣ Payment Module
- Stripe + PayPal checkout
- Payment verification
- Refunds (Admin only)

### 5️⃣ Analytics & Reports (Admin)
- Revenue & Sales charts
- Active sellers, users
- Top-selling products

---

## 💻 Dashboards

### Admin
- Manage users, sellers, products
- Review orders
- Analytics dashboard
- Approve/reject sellers

### Seller
- Manage store products
- View product orders
- Sales analytics dashboard

### User
- View profile & orders
- Wishlist management
- Track order status

---

## 🧰 Backend Folder Structure

```
/server
 ├── /config
 │   ├── db.js
 │   ├── cloudinary.js
 │   ├── stripe.js
 │   ├── paypal.js
 ├── /controllers
 ├── /middlewares
 │   ├── authMiddleware.js
 │   ├── roleMiddleware.js
 ├── /models
 │   ├── User.js
 │   ├── Product.js
 │   ├── Order.js
 │   ├── Review.js
 ├── /routes
 ├── server.js
```

---

## 🎨 Frontend (Next.js) Folder Structure

```
/client
 ├── /app
 │   ├── /admin
 │   ├── /seller
 │   ├── /user
 │   ├── /products
 │   ├── /checkout
 │   ├── layout.js
 │   └── page.js
 ├── /components
 ├── /redux
 ├── /hooks
 ├── /lib
 ├── /services
 ├── tailwind.config.js
 ├── next.config.js
```

---

## ⚙️ Environment Variables

```
PORT=5000
MONGO_URI=your_mongo_uri
JWT_SECRET=your_secret_key
CLOUDINARY_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_SECRET=
STRIPE_SECRET_KEY=
PAYPAL_CLIENT_ID=
NEXT_PUBLIC_API_URL=http://localhost:5000
```

---

## 📈 Future Enhancements
- AI-powered product recommendations
- Real-time chat between seller and buyer
- Coupon & referral system
- Push notifications
- Multi-language & multi-currency support

---
