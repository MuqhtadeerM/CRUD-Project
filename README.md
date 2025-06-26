# MERN CRUD Project

A full-stack CRUD (Create, Read, Update, Delete) application built using the **MERN** stack: **MongoDB**, **Express.js**, **React.js**, and **Node.js**.  
API endpoints are tested using **Postman**.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [API Endpoints](#api-endpoints)
- [Testing API with Postman](#testing-api-with-postman)
- [Screenshots](#screenshots)
- [Contributing](#contributing)
- [License](#license)

---

## Features

- User-friendly interface for CRUD operations
- RESTful API for backend services
- Data storage with MongoDB
- Responsive frontend with React
- Tested endpoints using Postman

---

## Tech Stack

- **Frontend:** React.js
- **Backend:** Node.js, Express.js
- **Database:** MongoDB
- **API Testing:** Postman

---

## Getting Started

### Prerequisites

- Node.js & npm
- MongoDB (local or cloud)
- Git

### Installation

1. **Clone the repository:**
    ```sh
    git clone https://github.com/BeingmuqhtadeerM/CRUD-Project.git
    cd CRUD-Project
    ```

2. **Backend Setup:**
    ```sh
    cd backend
    npm install
    # Configure your MongoDB URI in .env (e.g., MONGODB_URI)
    npm start
    ```

3. **Frontend Setup:**
    ```sh
    cd ../frontend
    npm install
    npm start
    ```

4. The app will be running at `http://localhost:3000` (frontend) and `http://localhost:5000` (backend).

---

## API Endpoints

| Method | Endpoint           | Description          |
|--------|--------------------|----------------------|
| GET    | /api/items         | Get all items        |
| GET    | /api/items/:id     | Get single item      |
| POST   | /api/items         | Create new item      |
| PUT    | /api/items/:id     | Update an item       |
| DELETE | /api/items/:id     | Delete an item       |

_Note: Replace `/api/items` with your actual resource path if different._

---

## Testing API with Postman

1. Import the API endpoints into Postman.
2. Use the following sample payload for POST/PUT requests:
    ```json
    {
      "name": "Sample Item",
      "description": "This is a sample item"
    }
    ```
3. Send requests to `http://localhost:5000/api/items` (or your configured backend URL).
4. Verify responses for each CRUD operation.

---

## Screenshots

_Add screenshots here (Postman tests, app screenshots, etc.)_

---

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

---

## License

[MIT](LICENSE)
