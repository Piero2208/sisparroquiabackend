# Express Prisma Backend

This project is a backend application built using Express, Prisma, bcrypt, and JWT for user authentication and database interaction.

## Table of Contents

- [Installation](#installation)
- [Usage](#usage)
- [API Endpoints](#api-endpoints)
- [License](#license)

## Installation

1. Clone the repository:
   ```
   git clone https://github.com/yourusername/express-prisma-backend.git
   ```

2. Navigate to the project directory:
   ```
   cd express-prisma-backend
   ```

3. Install the dependencies:
   ```
   npm install
   ```

4. Set up the database:
   - Update the `DATABASE_URL` in the `.env` file with your database connection string.
   - Run the Prisma migrations:
   ```
   npx prisma migrate dev --name init
   ```

## Usage

To start the server, run:
```
npm run start
```

The server will run on `http://localhost:3000`.

## API Endpoints

### Authentication

- **POST /api/auth/register**
  - Registers a new user.
  - Request body: `{ "username": "string", "password": "string" }`

- **POST /api/auth/login**
  - Logs in a user and returns a JWT.
  - Request body: `{ "username": "string", "password": "string" }`

## License

This project is licensed under the MIT License.