# 🍔 Thunk Sepeti

A modern food ordering application built with **React**, **Redux**, and **Redux Thunk**.

The project simulates a real-world food delivery platform where users can browse restaurants, view restaurant menus, add products to the cart, update quantities, and manage their orders.

---

## 🚀 Features

- 📍 Display nearby restaurants based on user location
- 🍽️ Browse restaurant details and menus
- 🛒 Add products to the shopping cart
- ➕ Increase or decrease product quantity
- 🗑️ Remove items from the cart
- 💰 Dynamic order summary
- 🔄 Asynchronous API requests with Redux Thunk
- 🔔 Toast notifications
- ⚡ Responsive and modern UI

---

## 🛠️ Technologies

- React
- React Router DOM
- Redux
- React Redux
- Redux Thunk
- Axios
- JSON Server
- UUID
- React Toastify
- Lucide React
- Tailwind CSS

---

## 📂 Project Structure

```text
src
│
├── api
│
├── components
│   ├── Header
│   ├── Footer
│   ├── Loader
│   └── Error
│
├── pages
│   ├── Home
│   ├── Restaurant
│   └── Cart
│
├── redux
│   ├── actions
│   ├── reducers
│   └── store.js
│
├── App.jsx
└── main.jsx
```

---

## 📚 What I Learned

During this project I practiced:

- Redux Store architecture
- Redux Thunk middleware
- Asynchronous state management
- API requests with Axios
- Global state management
- Action & Reducer structure
- React Router page navigation
- Component-based architecture
- Tailwind CSS styling
- JSON Server for mock REST API

---

## ⚙️ Redux Flow

```text
Component
    │
dispatch(action)
    │
    ▼
Thunk Action
    │
(API Request)
    │
    ▼
Reducer
    │
    ▼
Redux Store
    │
    ▼
Updated UI
```

---

### Home Page

- Restaurant listing
- Restaurant ratings
- Delivery information

### Restaurant Detail

- Restaurant information
- Popular products
- Add products to cart

### Cart

- Update product quantity
- Remove products
- Order summary

---

## 🎯 Purpose

The main goal of this project is to understand how **Redux Thunk** works in a real application by handling asynchronous operations and global state management while building a food ordering interface.

---

## Preview

![Screen Gif](ThunkSepeti.gif)
