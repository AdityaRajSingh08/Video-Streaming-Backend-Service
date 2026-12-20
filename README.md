# Video Streaming Backend Service

A REST API backend for a YouTube-style video platform, built with **Node.js, Express 5 and MongoDB**. It handles user accounts with JWT access and refresh tokens, image uploads to Cloudinary, and the data model for videos, channels and subscriptions.

![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express_5-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?logo=jsonwebtokens&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?logo=cloudinary&logoColor=white)

## Features

- **Auth with access + refresh tokens**: short-lived access tokens and long-lived refresh tokens, sent as HTTP-only cookies, with the refresh token also stored on the user
- **Password hashing** with bcrypt in a Mongoose pre-save hook
- **File uploads**: avatar and cover image taken with Multer, then uploaded to Cloudinary
- **Protected routes** behind a `verifyJWT` middleware
- **Consistent responses**: `ApiResponse` / `ApiError` classes and an `asyncHandler` wrapper, so controllers don't need repeated try/catch blocks
- **Data model** for users, videos (with aggregation pagination) and channel subscriptions

## Data model

![Data model diagram](diagram-export-11-22-2025-12_08_50-AM.png)

[Open the full model on Eraser](https://app.eraser.io/workspace/ww1EjJg1nQQxvsWZJq3E)

| Model | Key fields |
|---|---|
| **User** | `username`, `email`, `fullname`, `avatar`, `coverImage`, `password` (hashed), `refreshToken` |
| **Video** | `videoFile`, `thumbnail`, `title`, `description`, `duration`, `views`, `isPublished`, `owner → User` |
| **Subscription** | `subscriber → User`, `channel → User` |

## API

Base path: `/api/v1/users`

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/register` | – | Create an account (multipart: `avatar`, optional `coverImage`) |
| POST | `/login` | – | Log in; sets access and refresh token cookies |
| POST | `/logout` | ✅ | Clear the auth cookies |
| POST | `/refresh-token` | – | Swap a refresh token for a new access token |

## Run locally

**Prerequisites:** Node.js 18+, a MongoDB instance (local or Atlas) and a Cloudinary account.

```bash
npm install
```

Create a `.env` file in the project root:

```env
PORT=8000
MONGODB_URI=mongodb+srv://<user>:<password>@<cluster>.mongodb.net
CORS_ORIGIN=http://localhost:5173

ACCESS_TOKEN_SECRET=<random-string>
ACCESS_TOKEN_EXPIRY=1d
REFRESH_TOKEN_SECRET=<another-random-string>
REFRESH_TOKEN_EXPIRY=10d

CLOUDINARY_CLOUD_NAME=<cloud-name>
CLOUDINARY_API_KEY=<api-key>
CLOUDINARY_API_SECRET=<api-secret>
```

```bash
npm run dev    # nodemon with dotenv
npm start      # plain node
```

## Project structure

```
src/
├── controllers/   # Request handlers (user.controller.js)
├── db/            # MongoDB connection
├── middlewares/   # JWT auth, Multer upload
├── models/        # User, Video, Subscription
├── routes/        # Express routers
├── utils/         # ApiError, ApiResponse, asyncHandler, Cloudinary helper
├── app.js         # Express app and middleware
├── constants.js
└── index.js       # Entry point: connect DB, start server
```

## Roadmap

- [ ] Video upload, update and delete endpoints
- [ ] Subscribe/unsubscribe and channel profile (aggregation pipelines)
- [ ] Watch history, likes and comments
