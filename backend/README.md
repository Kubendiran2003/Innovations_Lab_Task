# Innovations Lab Task - Backend API

This is a **Node.js + Express + MongoDB** backend project that provides user authentication and CRUD APIs.  
It supports **JWT authentication, password hashing, and MongoDB integration**.

---

## 🚀 Features

- User Authentication (Signup, Login, JWT Auth)
- Password hashing with **bcrypt**
- Protected routes using **JWT**
- MongoDB integration with **Mongoose**
- API validation with **express-validator**
- CORS enabled for frontend usage
- Organized RESTful APIs

---

## 🛠️ Tech Stack

- **Node.js**
- **Express.js**
- **MongoDB (Mongoose)**
- **JWT (jsonwebtoken)**
- **bcryptjs**
- **dotenv**
- **Nodemon** (for development)

---

## 📂 Folder Structure

```
backend/
│── server.js        # Entry point
│── config/          # DB connection
│── models/          # Mongoose models
│── routes/          # API routes
│── controllers/     # Business logic
│── utils/           # Generate Token
│── middleware/      # JWT/auth middlewares
│── .env             # Environment variables
│── package.json
```

---

## ⚙️ Installation & Setup

1. Clone the repository

   ```bash
   git clone https://github.com/Kubendiran2003/Innovations_Lab_Task.git
   cd innovations-lab-task/backend
   ```

2. Install dependencies

   ```bash
   npm install
   ```

3. Create a `.env` file inside `backend/`

   ```env
   PORT=5000
   MONGO_URI=mongodb+srv://<username>:<password>@cluster0.zjl47a0.mongodb.net/lap
   JWT_SECRET=your_jwt_secret_key
   ```

4. Start the server
   ```bash
   npm run dev
   ```
   Or for production:
   ```bash
   npm start
   ```

---

## 📡 API Documentation

Full API documentation is available here:  
👉 [Postman Public Docs](https://documenter.getpostman.com/view/44150102/2sB3BLkTSx)

---

## 🔑 Example Endpoints

- **Signup:** `POST /api/auth/signup`
- **Login:** `POST /api/auth/login`
- **Get User Profile (Protected):** `GET /api/auth/me`

---

## 👨‍💻 Author

- **Kubendiran Palani**
- GitHub: [Kubendiran](https://github.com/Kubendiran2003/Innovations_Lab_Task.git)

---

## 📜 License

This project is licensed under the MIT License.
