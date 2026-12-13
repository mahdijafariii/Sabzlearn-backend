<p align="center">
  <img src="./assets/banner.svg" width="100%" alt="SabzLearn Backend" />
</p>

<div align="center">

[![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=flat&logo=node.js&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB_(Mongoose)-47A248?style=flat&logo=mongodb&logoColor=white)](https://mongoosejs.com/)
[![JWT](https://img.shields.io/badge/Auth-JWT_%2B_bcrypt-000000?style=flat&logo=jsonwebtokens&logoColor=white)](https://jwt.io/)
[![License: ISC](https://img.shields.io/badge/license-ISC-blue.svg)](LICENSE)

</div>

A RESTful **Node.js + Express + MongoDB** backend API built to power an online learning management platform (inspired by SabzLearn), covering authentication, courses, articles, orders, discounts, support tickets, and notifications.

---

## Key Features

- **Authentication & RBAC:** User registration/login with `bcrypt` password hashing and JWT access control.
- **Course & Category Management:** Full CRUD for courses, sessions, menus, and hierarchical categories with file upload support (`multer`).
- **Content & Engagement:** Blog articles, nested course/article comments, and contact form endpoints.
- **E-Commerce & Notifications:** Order processing, discount code management (`/api/off`), support tickets, and email notifications (`nodemailer`).
- **Input Validation:** Request payload validation using `fastest-validator`.

---

## API Routes

| Resource | Base Path |
| :--- | :--- |
| Authentication | `/api/auth` |
| Users | `/api/user` |
| Categories | `/api/category` |
| Courses | `/api/course` |
| Comments | `/api/comment` |
| Contacts | `/api/contact` |
| Notifications | `/api/notification` |
| Discounts | `/api/off` |
| Articles | `/api/article` |
| Orders | `/api/order` |
| Tickets | `/api/ticket` |
| Menu | `/api/menu` |

---

## Getting Started

```bash
git clone https://github.com/mahdijafariii/Sabzlearn-backend.git
cd Sabzlearn-backend
npm install
```

Create a `.env` file in the root directory with:

```env
PORT=4000
MONGO_URL=mongodb://localhost:27017/sabzlearn
JWT_SECRET=your_jwt_secret
```

Run the server:

```bash
node server.js
```
