# ⚙️ Backend

The backend of MyEmailApp is built with **Node.js**, **Express**, and **MongoDB**, and provides all APIs for authentication, email management, and labels.

## Features
- User authentication (JWT-based)
- Email storage and retrieval
- Spam and blacklist handling
- Labels and folder management

## API Structure
- `/auth` – Login, register, refresh token
- `/emails` – Send, receive, delete emails
- `/labels` – Manage custom labels
- `/spam` – Spam detection and blacklisting

## Deployment
- Containerized with **Docker**
- Configured with **Docker Compose** for database + server
