# Blog CRUD Application

A full-stack CRUD (Create, Read, Update, Delete) application for a simple blogging platform.  
The project is built with **Node.js**, **Express**, and **MongoDB**, and includes a basic but
visually appealing frontend interface using **HTML, CSS, and JavaScript**.

---

## 📌 Features
- Create a new blog post
- Retrieve all blog posts
- Retrieve a blog post by ID
- Update a blog post
- Delete a blog post
- Data validation and error handling
- Simple frontend UI to interact with the API

---

## 🛠️ Technologies Used
- Node.js
- Express.js
- MongoDB
- Mongoose
- HTML
- CSS
- JavaScript
- Postman (for API testing)

---

## 📂 Project Structure

```text
blog-api/
├── controllers/
│   └── blogController.js
├── models/
│   └── Blog.js
├── routes/
│   └── blogRoutes.js
├── public/
│   ├── index.html
│   └── style.css
├── .env
├── server.js
├── package.json
└── README.md
```

---

## 🚀 API Endpoints

| Method | Endpoint | Description |
|------|----------|------------|
| POST | /api/blogs | Create a new blog |
| GET | /api/blogs | Get all blogs |
| GET | /api/blogs/:id | Get blog by ID |
| PUT | /api/blogs/:id | Update blog by ID |
| DELETE | /api/blogs/:id | Delete blog by ID |

---

## ▶️ How to Run the Project

### 1️⃣ Install dependencies
```bash
npm install
```
### 2️⃣ Create env file
```bash
MONGO_URI=mongodb://127.0.0.1:27017/blogDB
PORT=3000
```
### 3️⃣ Run the server
```bash
npm run dev
```

### 4️⃣ Open in browser
```bash
http://localhost:3000
```

### 🧪 Testing

The API was manually tested using Postman with all CRUD operations:

POST

GET

PUT

DELETE

### 🖥️ Frontend Interface

The project includes a simple frontend interface that allows users to:

Create blog posts

View all blog posts

## 📸 Screenshots

### Frontend Interface
![Frontend Interface](screenshots/frontend.png)

### Postman POST
![Postman POST](screenshots/postman-post.png)

### Postman GET
![Postman GET](screenshots/postman-get.png)


### 🧠 Educational Purpose

This project was developed as an individual assignment to practice:

RESTful API development

Database integration with MongoDB

Full-stack development fundamentals

### 👤 Author
Kuanysh Asaubaev
