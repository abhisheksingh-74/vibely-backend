# Vibely Backend

## Overview

This project is a backend service for a Slack-inspired collaboration application. It provides secure user authentication, session management, and token handling using modern Node.js backend patterns.

The codebase is built with:
- Node.js
- Express
- MongoDB with Mongoose
- JWT-based authentication
- bcrypt password hashing
- dotenv environment configuration

## Key Features

- User registration with unique email and username validation
- Secure password hashing with bcrypt
- User login using email or username
- JWT access token and refresh token generation
- Protected logout with token invalidation
- Token refresh endpoint for seamless session renewal
- MongoDB connection and schema-based models

## Architecture

The repository follows a modular structure with clear separation of concerns:

- `server.js` - Express application entrypoint and database connection setup
- `routes/` - API routing definitions
- `controllers/` - Request handlers and business logic
- `middlewares/` - Authentication middleware and request validation
- `models/` - Mongoose schemas for application entities
- `database/` - Database connection logic
- `utils/` - Helper functions and async error wrapper

### Current available routes

The active user authentication routes are exposed under `/api/users`:

- `POST /api/users/register` - Register a new user
- `POST /api/users/login` - Authenticate a user and issue JWT cookies
- `POST /api/users/logout` - Revoke refresh token and clear auth cookies (protected)
- `POST /api/users/refresh-token` - Refresh access and refresh tokens

## Models

### `User`

The `User` model supports:
- `username` (unique)
- `email` (unique)
- `fullName`
- `password`

It also includes methods for:
- hashing passwords before save
- validating credentials
- generating JWT access tokens
- generating JWT refresh tokens

### Additional schema files

Although not currently exposed through controller routes, the repository includes:
- `Channel` model (`models/channel.model.js`)
- `Members` model (`models/member.model.js`)

These models are prepared for future Vibely-style functionality such as channel management and membership tracking.

## Environment Variables

Create a `.env` file in the project root with the following values:

```env
MONGODB_URI=mongodb://localhost:27017
DB_NAME=vibely
ACCESS_TOKEN_SECRET=your_access_token_secret
REFRESH_TOKEN_SECRET=your_refresh_token_secret
ACCESS_TOKEN_EXPIRY=15m
REFRESH_TOKEN_EXPIRY=7d
PORT=5001
```

> Notes:
> - `MONGODB_URI` should point to your MongoDB instance.
> - `ACCESS_TOKEN_SECRET` and `REFRESH_TOKEN_SECRET` must be strong, random strings.
> - `ACCESS_TOKEN_EXPIRY` and `REFRESH_TOKEN_EXPIRY` control token lifetimes.

## Installation

```bash
git clone <repository-url>
cd Vibely
npm install
```

## Running Locally

```bash
npm run dev
```

This starts the server with `nodemon` and listens on `http://localhost:5001` by default.

## Local Development Flow

1. Clone the repository.
2. Install dependencies with `npm install`.
3. Create a `.env` file with the required environment variables.
4. Start the backend with `npm run dev`.
5. Use an API client like Postman or Insomnia to call the auth endpoints.

## Example API Usage

### Register user

```http
POST /api/users/register
Content-Type: application/json

{
  "fullName": "Jane Doe",
  "email": "jane@example.com",
  "username": "janedoe",
  "password": "Password123"
}
```

### Login user

```http
POST /api/users/login
Content-Type: application/json

{
  "username": "janedoe",
  "password": "Password123"
}
```

### Refresh token

```http
POST /api/users/refresh-token
```

### Logout

```http
POST /api/users/logout
```

## Impact

This backend establishes a secure authentication foundation for a Vibely-like communication platform. It enables:

- rapid onboarding of users with strong credential protection
- secure session handling using JWTs and refresh tokens
- easy extension into team channels, direct messaging, and workspace membership

By implementing centralized authentication and token refresh, the system reduces friction for users and creates a robust starting point for adding collaboration features.

## Notes

- The current cookie configuration sets `secure: true`, which requires HTTPS in production. For local development, you may need to set `secure: false` depending on your environment.
- Tests are not included in the current codebase.

## Future Enhancements

- Add channel and member management APIs
- Add message persistence and realtime updates
- Add proper error middleware and validation
- Add automated tests for auth flows
- Harden cookie handling for production deployments

---
