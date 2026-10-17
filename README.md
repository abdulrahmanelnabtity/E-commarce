# 🛒 E-Commerce Store

A responsive e-commerce storefront built with **React** and **Tailwind CSS**. Browse products by category and brand, manage a cart and wishlist, and go through checkout — all backed by the Route Academy e-commerce REST API.

🔗 **Live demo:** [e-commarce-seven.vercel.app](https://e-commarce-seven.vercel.app/)

---

## ✨ Features

- 🛍️ Product listing, product details and **category / brand** browsing
- 🛒 **Cart** — add, update quantity, remove items
- ❤️ **Wishlist**
- 💳 **Checkout** and **order history** (`/allorders`)
- 🔐 **Authentication** — register, login, and a full **password-reset flow** (forgot password → verify code → reset)
- 🚧 **Protected routes** for signed-in pages
- 🎠 Image sliders on the home page (react-slick)
- 🔔 Toast notifications and form validation (Formik + Yup)
- ⚡ Server-state caching with **TanStack Query**
- 📱 Responsive layout and a custom 404 page

---

## 🛠️ Tech Stack

| | |
|---|---|
| **UI** | React 18, Tailwind CSS, CSS Modules, Font Awesome, Lucide icons |
| **Routing** | React Router 7 |
| **Data** | Axios, TanStack Query (React Query) |
| **Forms** | Formik, Yup |
| **State** | React Context (user, cart, wishlist) |
| **Tooling** | Vite, ESLint |

---

## 📁 Project Structure

```
src/
├── components/   # Pages and UI (Home, Products, Cart, Checkout, Login, Wishlist, ...)
├── Context/      # User, Cart and Wishlist providers
├── Hooks/        # useProducts, useCategories, useBrands (React Query)
└── assets/       # Images and logos
```

---

## 🚀 Getting Started

```bash
git clone https://github.com/abdulrahmanelnabtity/E-commarce.git
cd E-commarce
npm install
npm run dev
```

Other scripts: `npm run build` · `npm run preview` · `npm run lint`

The app talks to `https://ecommerce.routemisr.com/api/v1`, so no local backend is needed.

---

## 👤 Author

**NEXORA** — Full Stack Developer (.NET | React)
[LinkedIn](https://github.com/abdulrahmanelnabtity) · [GitHub](https://github.com/abdulrahmanelnabtity)
