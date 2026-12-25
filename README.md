# Go User Auth & CRUD REST API

**Author:** Nurmukhamed Emilbekov

A lightweight REST API built in **Go** (using the standard `net/http` library) that provides user registration, **JWT** authentication, and CRUD operations backed by a **PostgreSQL** database.

---

## Tech Stack
* **Language:** Go (`net/http`, `database/sql`, `encoding/json`)
* **Database:** PostgreSQL ([`https://github.com`](https://github.com))
* **Security & Auth:** Password hashing with [`golang.org/x/crypto/bcrypt`](https://go.dev) and token generation with [`https://github.com`](https://github.com)

---

## Database Setup (PostgreSQL)
Before starting the server, create the `users` table in your PostgreSQL database:

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password TEXT NOT NULL
);
```

---

## How to Run Locally

1. **Clone the repository and download dependencies:**
   ```bash
   git clone https://github.com/en14007-ui/go-user-auth-api.git
   cd go-user-auth-api
   go mod download
   ```

2. **Set environment variables (`DB_CONN` and `JWT_SECRET`) and run the server:**
   * **Windows (PowerShell):**
     ```powershell
     \$env:DB_CONN="postgres://user:password@localhost:5432/dbname?sslmode=disable"
     \$env:JWT_SECRET="your_super_secret_key"
     go run main.go
     ```
   * **Linux / macOS:**
     ```bash
     export DB_CONN="postgres://user:password@localhost:5432/dbname?sslmode=disable"
     export JWT_SECRET="your_super_secret_key"
     go run main.go
     ```

The server will start at `http://localhost:8080`.

---

## API Endpoints

| Method | Endpoint | Description | Request Body (JSON) |
| :--- | :--- | :--- | :--- |
| `POST` | `/register` | Register a new user (hashes password via `bcrypt`) | `{"username": "...", "email": "...", "password": "..."}` |
| `POST` | `/login` | Authenticate user and receive a 24-hour JWT token | `{"email": "...", "password": "..."}` |
| `GET` | `/users` | Retrieve a list of all users | — |
| `GET` | `/users/{id}` | Retrieve a specific user by ID | — |
| `PUT` | `/users/{id}` | Update a user's `username` and `email` | `{"username": "...", "email": "..."}` |
| `DELETE` | `/users/{id}` | Delete a user by ID | — |
