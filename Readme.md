# VideoTube Backend

A scalable backend API for a video hosting platform inspired by YouTube.

## Features

- User Authentication (JWT)
- Access & Refresh Tokens
- Video Uploads
- User Profiles
- Like / Unlike Videos
- Comments System
- Playlists
- Subscriptions
- Dashboard APIs
- Secure Password Hashing (bcrypt)

## Tech Stack

- Node.js
- Express.js
- MongoDB Atlas
- Mongoose
- JWT Authentication
- Cloudinary
- Multer

## Project Structure

src/
├── controllers/
├── routes/
├── models/
├── middlewares/
├── utils/
├── db/

## Environment Variables

Create a .env file:

PORT=8000

MONGODB_URI=your_mongodb_connection_string

ACCESS_TOKEN_SECRET=your_secret

REFRESH_TOKEN_SECRET=your_secret

CLOUDINARY_CLOUD_NAME=your_cloud_name

CLOUDINARY_API_KEY=your_api_key

CLOUDINARY_API_SECRET=your_api_secret

## Installation

```bash
git clone https://github.com/Shrashti123/4-video-tube.git

cd 4-video-tube

npm install

npm run dev
