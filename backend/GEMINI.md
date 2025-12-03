## Project Overview

This project is the backend for an e-commerce application. It is a Node.js application built with the Express framework. It provides RESTful APIs for user authentication (registration and login).

**Key Technologies:**

*   **Backend:** Node.js, Express.js
*   **Database:** MySQL
*   **Authentication:** JSON Web Tokens (JWT)
*   **Dependencies:**
    *   `express`: Web framework
    *   `mysql2`: MySQL driver
    *   `jsonwebtoken`: For creating and verifying JWTs
    *   `bcrypt`: For password hashing
    *   `cors`: For enabling Cross-Origin Resource Sharing
    *   `dotenv`: For managing environment variables
    *   `nodemon`: For automatically restarting the server during development

**Architecture:**

The project follows a typical Model-View-Controller (MVC) like architecture:

*   **`src/server.js`:** The main entry point of the application. It initializes the Express server, connects to the database, and sets up the middleware and routes.
*   **`src/routes/`:** Contains the route definitions. It maps the API endpoints to the corresponding controller functions.
*   **`src/controllers/`:** Contains the business logic of the application. It handles the requests from the clients and sends responses.
*   **`src/models/`:** Contains the database models. It is responsible for interacting with the database.
*   **`src/config/`:** Contains the configuration files, such as the database connection configuration.

## Building and Running

**Prerequisites:**

*   Node.js and npm installed
*   A running MySQL database server

**Installation:**

1.  Clone the repository.
2.  Install the dependencies:
    ```bash
    npm install
    ```
3.  Create a `.env` file in the root of the project and add the following environment variables:
    ```
    DB_USER=<your_database_user>
    DB_PASS=<your_database_password>
    DB_NAME=<your_database_name>
    JWT_SECRET=<your_jwt_secret>
    ```

**Running the application:**

To run the application in development mode (with automatic server restart on file changes), use the following command:

```bash
npm run dev
```

The server will start on `http://localhost:5000`.

## Development Conventions

*   The project uses ES6 modules (`import`/`export`).
*   The code is not formatted with any linter or formatter.
*   There are no tests.
