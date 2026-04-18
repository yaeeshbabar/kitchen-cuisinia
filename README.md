<a name="top"></a>

<h1 align="center">🥗 FreshMart Food Store</h1>

<p align="center">
A modern full-stack Food & Grocery Store web application (Bakery • Restaurant • Grocery Marketplace)
</p>

<p align="center">
  <img src="./preview/home-screen.png" alt="Preview" width="80%" />
</p>

---

## 🚀 Live Preview
> *(Add your deployed link here if available)*  
🌐 Frontend: https://your-frontend-url.com  
🛠️ Admin Panel: https://your-admin-url.com  
⚙️ Backend API: https://your-backend-url.com  

---

## 📸 Project Screenshots

<table>
  <tr>
    <td><img src="./preview/menu.png" width="300px" /></td>
    <td><img src="./preview/cart.png" width="300px" /></td>
    <td><img src="./preview/items.png" width="300px" /></td>
  </tr>
</table>

---

## 🧾 About the Project

**FreshMart Food Store** is a full-stack MERN-based food ordering and grocery management system inspired by modern food chains like Jalal Sons and Kitchen Cuisine.

It provides a seamless experience for customers to browse food items, manage carts, place orders, and track purchases — while admins manage products, orders, and users efficiently.

---

## 🛠️ Tech Stack

**Frontend:** React.js, Tailwind CSS, Context API  
**Backend:** Node.js, Express.js  
**Database:** MongoDB  
**Authentication:** JWT (JSON Web Token)  
**Tools:** REST API, Axios, Git, GitHub

---

## ✨ Features

### 🍔 Customer Features
- 🔐 User Authentication (Signup/Login)
- 🍕 Browse Food Categories & Menu
- 🛒 Add / Remove Items from Cart
- 📦 Place Orders Easily
- 📜 Order History Tracking
- 📱 Fully Responsive UI
- 💬 Contact & Feedback System

---

### ⚙️ Admin Features
- 📊 Admin Dashboard
- 🍽️ Add / Update / Delete Products
- 📦 Manage Orders
- 👥 Manage Users
- 📈 View Sales Overview

---

### 🔐 Backend Features
- 🗄️ MongoDB Database Integration
- 🔒 JWT Authentication & Authorization
- 🛡️ Protected Routes
- 🛒 Cart & Order Management APIs
- 🧾 RESTful API Architecture
- ⚡ Scalable Folder Structure

---

## 📁 Project Structure
Root
├── backend
│ ├── config
│ ├── controllers
│ ├── middleware
│ ├── models
│ ├── routes
│ ├── utils
│ └── app.js
│
├── frontend
│ ├── public
│ ├── src
│ │ ├── components
│ │ ├── pages
│ │ ├── context
│ │ └── assets
│
├── admin
│ ├── src
│ │ ├── components
│ │ ├── pages
│ │ └── App.jsx
│
├── preview
│ └── screenshots
└── README.md

---

## ⚙️ Environment Variables

### Backend `.env`
```env
MONGODB_URI=your_mongodb_uri
JWT_SECRET=your_jwt_secret
PORT=3000

FRONTEND_URL=http://localhost:5173
ADMIN_URL=http://localhost:5174

Frontend .env
VITE_API_URL=http://localhost:3000

Admin .env
VITE_API_URL=http://localhost:3000

🧑‍💻 Installation & Setup
1️⃣ Clone Repository
git clone https://github.com/your-username/freshmart.git
cd freshmart


# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install

# Admin Panel
cd ../admin
npm install

# Run backend
npm run dev

# Run frontend (separate terminal)
npm run dev

# Run admin panel (separate terminal)
npm run dev

npm run build

🚀 Deployment Guide
Backend: Render / Railway / Vercel
Frontend: Vercel / Netlify
Database: MongoDB Atlas

Make sure to update environment variables in production dashboard.

📈 Future Improvements
🧠 AI-based food recommendations
📍 Live delivery tracking
💳 Stripe / EasyPaisa payment integration
⭐ Product rating system
📦 Inventory management system

🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first.

📄 License

This project is licensed under the MIT License.

👨‍💻 Developer

Built with ❤️ by Your Name

📧 Contact: yaeeshbabar@gmail.com

<p align="center"> <a href="#top">⬆ Back to Top</a> </p> ```