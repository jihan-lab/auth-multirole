# Auth Multirole: Session Auth with Role-Based Access Control

![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-Redux_Toolkit-61DAFB?logo=react&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-Sequelize-4479A1?logo=mysql&logoColor=white)

A full-stack app that implements **session-based authentication** and **role-based access control** (`admin` / `user`). It uses an Express + Sequelize API and a React + Redux Toolkit dashboard.

## What it demonstrates

- **Server-side sessions** with `express-session`, persisted in MySQL through `connect-session-sequelize`. The session cookie only carries an opaque session id
- **Password hashing with Argon2**
- **Authorization middleware**:
  - `verifyUser` loads the user from the session, and returns `401` if no one is logged in
  - `adminOnly` returns `403` unless `role === "admin"`
- **Row-level access**: admins see and manage every product, while regular users only see and edit **their own** products
- **Admin-only user management** (CRUD on users and roles)
- Responses never include password hashes: explicit `attributes` on every query
- React dashboard with protected pages: the `getMe` thunk restores the session on load and redirects to login when it's missing. Login, logout and the current user live in a Redux Toolkit slice

## API

| Method | Path              | Access         | Description                         |
| ------ | ----------------- | -------------- | ----------------------------------- |
| POST   | `/login`          | public         | Start a session                     |
| GET    | `/me`             | logged in      | Current user                        |
| DELETE | `/logout`         | logged in      | Destroy the session                 |
| GET    | `/products`       | logged in      | All products (admin) / own (user)   |
| GET    | `/products/:id`   | logged in      | One product (ownership checked)     |
| POST   | `/products`       | logged in      | Create a product owned by the caller |
| PATCH  | `/products/:id`   | logged in      | Update (admin, or owner)            |
| DELETE | `/products/:id`   | logged in      | Delete (admin, or owner)            |
| *      | `/users[/:id]`    | **admin only** | User management                     |

## Run locally

Requires Node.js and MySQL.

```bash
# backend
cd backend
cp .env.example .env       # set APP_PORT and SESS_SECRET; DB settings are in config/Database.js
npm install
node index.js              # API on :5000

# frontend
cd frontend
npm install
npm start                  # http://localhost:3000
```

`request.rest` contains ready-made requests for the REST Client VS Code extension.

## What I'd improve today

- Validate request bodies (e.g. with zod) and centralise error handling
- Move the DB config and CORS origin to environment variables
- Add tests for the authorization rules (admin vs owner vs other user)
