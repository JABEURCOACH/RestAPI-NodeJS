# RestAPI-NodeJS

A RESTful API built with **Node.js**, **Express** and **MongoDB** (Mongoose). It manages users, admins and blog posts, with password hashing and file uploads.

## Features

- CRUD endpoints for users, admins and blogs
- File upload when creating a user (Multer)
- Password hashing with bcrypt
- Configuration through environment variables (dotenv)
- CORS enabled for front-end clients

## Tech stack

Node.js · Express · MongoDB · Mongoose · bcrypt · Multer · dotenv · CORS

## API endpoints

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| POST | `/users/upload` | Create a user with a file upload |
| GET | `/users` | List users |
| GET | `/users/:userId` | Get one user |
| PUT | `/users/:userId` | Update a user |
| DELETE | `/users/:userId` | Delete a user |
| POST | `/admins` | Create an admin |
| GET | `/admins` | List admins |
| GET | `/admins/:adminId` | Get one admin |
| PUT | `/admins/:adminId` | Update an admin |
| DELETE | `/admins/:adminId` | Delete an admin |
| POST | `/blogs` | Create a blog post |
| GET | `/blogs` | List blog posts |
| GET | `/blogs/:blogId` | Get one blog post |
| PUT | `/blogs/:blogId` | Update a blog post |
| DELETE | `/blogs/:blogId` | Delete a blog post |

## Project structure

```
app/
  controllers/   request handlers (users, admins, blogs)
  models/        Mongoose schemas
  routes/        Express routes
config/          database configuration
server.js        app entry point
```

## Getting started

```bash
npm install
# create a .env file with your MongoDB connection settings
node server.js
```

## Author

**Houssem Eddine Jabeur**, Full-Stack JavaScript Developer (Node.js, Angular, TypeScript, MongoDB)
[LinkedIn](https://www.linkedin.com/in/jabeur-houssem)
