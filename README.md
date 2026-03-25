# 🚀 Real-Time Chat Application (MERN + Socket.io + AWS)

A full-stack real-time chat application built using the **MERN stack** with **WebSocket communication** and deployed on **AWS EC2**.

---

## 🌐 Live Demo

👉 http://YOUR_EC2_PUBLIC_IP:5000

---

## 📸 Screenshots

* Chat UI
* Login / Signup
* Real-time messaging
* Emoji reactions
* File/Image sharing

---

## 🧠 Features

* 🔐 **Authentication & Authorization**

  * JWT-based authentication
  * Secure cookie handling

* 💬 **Real-Time Messaging**

  * Instant message delivery using Socket.io
  * Online/offline user status
 
   ### 🎤 Advanced Chat Features (🔥 Highlight Section)

- 🎙️ **Voice Messages**
  - Record and send audio messages in real-time

- 😀 **Emoji Support**
  - Emoji picker integration for messages

- ❤️ **Emoji Reactions**
  - React to individual messages with emojis

- 👁️ **Seen / Delivered Status**
  - Track message delivery and read receipts

- 🟢 **Last Seen Status**
  - Displays user last active timestamp

- 📎 **File & Image Sharing**
  - Send images and files in chat

* 👤 **User Management**

  * Signup / Login
  * Profile avatars

* ⚡ **Modern UI**

  * Built with React + Tailwind CSS + DaisyUI
  * Responsive design

* ☁️ **Cloud Deployment**

  * Deployed on AWS EC2
  * MongoDB Atlas for database

---

## 🏗️ Tech Stack

### Frontend

* React.js
* Tailwind CSS
* DaisyUI

### Backend

* Node.js
* Express.js
* Socket.io

### Database

* MongoDB Atlas

### Deployment

* AWS EC2

---

## ⚙️ Architecture

```text
React (Frontend)
        ↓
Node.js + Express (Backend)
        ↓
Socket.io (Real-time communication)
        ↓
MongoDB Atlas (Database)
```

---

## 🚀 Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/chat-app.git
cd chat-app
```

---

### 2. Setup Backend

```bash
cd backend
npm install
```

Create `.env` file:

```env
PORT=5000
MONGO_DB_URI=your_mongodb_uri
JWT_SECRET=your_secret
```

Run backend:

```bash
npm start
```

---

### 3. Setup Frontend

```bash
cd ../frontend
npm install
npm run build
```

---

### 4. Run Application

```bash
cd ..
node backend/server.js
```

---

## 🔌 API Endpoints

| Method | Endpoint           | Description    |
| ------ | ------------------ | -------------- |
| POST   | /api/auth/signup   | Register user  |
| POST   | /api/auth/login    | Login user     |
| POST   | /api/auth/logout   | Logout         |
| GET    | /api/users         | Get all users  |
| GET    | /api/messages      | Fetch messages |
| POST   | /api/messages/send | Send message   |

---

## 📡 Real-Time Events (Socket.io)

* `connection` → User connected
* `getOnlineUsers` → Broadcast online users
* `disconnect` → User disconnected
* sendMessage → Send message
* receiveMessage → Receive message
* messageSeen → Mark message as seen
* messageDelivered → Delivery update
* reactionAdded → Emoji reaction added
* lastSeenUpdate → Update user last seen

---

## 🔐 Security

* Password hashing using **bcrypt**
* JWT authentication
* Protected routes

---

## 📦 Project Structure

chat-app/
│
├── backend/
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   ├── socket/
│   └── server.js
│
├── frontend/
│   ├── src/
│   └── dist/
│
└── README.md
```

---

## 🚀 Deployment (AWS EC2)

* Configured EC2 instance (t2.micro)
* Installed Node.js & Git
* Cloned repo & built frontend
* Exposed port 5000
* Used PM2 for process management

---

## 🔥 Future Enhancements

* ✅ Group chat support
* ✅ Push notifications
* ✅ Message search
* ✅ End-to-end encryption

---

## 👩‍💻 Author

**Lavanya B**

* GitHub: https://github.com/LavanyaBhairu

---

## ⭐ If you like this project

Give it a ⭐ on GitHub!
