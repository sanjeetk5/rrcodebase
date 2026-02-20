# Micro Marketplace - Backend API

This is the backend API for the **Micro Marketplace App** built using:

- Node.js
- Express.js
- MongoDB
- JWT Authentication
- bcrypt password hashing

---

## Features

✅ User Registration & Login  
✅ JWT Authentication  
✅ Password Hashing  
✅ Product CRUD  
✅ Search & Pagination  
✅ Add / Remove Favorites  
✅ Protected Routes  
✅ Seed Data (10 products + 2 users)

---

## Tech Stack

- Node.js
- Express
- MongoDB + Mongoose
- JSON Web Token (JWT)
- bcryptjs
- express-validator
- dotenv

---

## Folder Structure

rrbackend/
│
├── src/
│ ├── config/
│ ├── controllers/
│ ├── middleware/
│ ├── models/
│ ├── routes/
│ ├── seed/
│ └── server.js
│
├── .env
└── package.json



---

## Installation

### Clone Repository

```bash
git clone https://github.com/sanjeetk5/rrcodebase.git
cd rrbackend

npm install


## Create .env File
PORT= 7070
MONGO_URI=mongodb://127.0.0.1:27017/micro_marketplace
JWT_SECRET=your_secret_key

## Seed Data
npm run seed



## Run Server
npm run dev


Server will start at:

http://localhost:5000

## Render link
https://rrbackend-bl9p.onrender.com



---

# 🎨 FRONTEND README.md

```markdown
# 🎨 Micro Marketplace - Frontend

This is the frontend of the Micro Marketplace App built using:

- React
- Material UI
- Redux
- Axios
- React Router

---

## ✨ Features

✅ User Registration (separate from login)  
✅ Login with JWT  
✅ Protected Routes  
✅ Public Route Guard  
✅ Product Listing  
✅ Search + Pagination  
✅ Product Detail Page  
✅ Add / Remove Favorites  
✅ Snackbar Notifications  
✅ Global Loader  
✅ Responsive UI  
✅ Heart Animation (Framer Motion)

---

## Tech Stack

- React
- Material UI (MUI)
- Redux + Redux Thunk
- Axios
- React Router DOM
- Framer Motion

---

## Folder Structure
rrfrontend/
│
├── src/
│ ├── api/
│ ├── components/
│ ├── pages/
│ ├── redux/
│ ├── App.js
│ └── index.js
│
└── package.json



---

## Installation

### Clone Repo

```bash
git clone https://github.com/sanjeetk5/rrcodebase.git
cd rrfrontend


## Run Server
npm start


App will run at:

http://localhost:3000
