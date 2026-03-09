# Task Manager Full-Stack 📝

> A modern, full-stack task management application built with React, Node.js, Express, and MongoDB. Featuring secure user authentication, real-time task synchronization, and a clean, responsive UI.

## ✨ Features

- **JWT Authentication**: Secure login/signup with bcrypt password hashing
- **CRUD Operations**: Create, read, update, and delete tasks with ease
- **Real-time Updates**: Instant task synchronization across the application
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile
- **Task Categories**: Organize tasks by priority and categories
- **Due Date Tracking**: Set reminders and track task deadlines
- **User Dashboard**: Beautiful dashboard with task analytics

## 🛠 Tech Stack

**Frontend:** React 18, Axios, Tailwind CSS, React Router  
**Backend:** Node.js, Express.js, MongoDB  
**Auth:** JWT, bcrypt  

## 🚀 Quick Start

```bash
# Clone repository
git clone https://github.com/luvxgrg/task-manager-fullstack.git
cd task-manager-fullstack

# Install backend dependencies
cd server && npm install && cd ..

# Install frontend dependencies
cd client && npm install && cd ..

# Setup environment variables
cp server/.env.example server/.env
cp client/.env.example client/.env

# Start backend
cd server && npm run dev

# Start frontend (in another terminal)
cd client && npm start
```

## 📁 Project Structure

```
task-manager-fullstack/
├── client/              # React frontend
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── services/
│   └── package.json
├── server/              # Node.js backend
│   ├── models/
│   ├── routes/
│   ├── controllers/
│   ├── middleware/
│   └── server.js
└── README.md
```

## 🔌 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/signup` | Register new user |
| POST | `/api/auth/login` | User login |
| GET | `/api/tasks` | Fetch all tasks |
| POST | `/api/tasks` | Create new task |
| PUT | `/api/tasks/:id` | Update task |
| DELETE | `/api/tasks/:id` | Delete task |

## 📝 License

MIT License - See LICENSE file for details

## 👤 Author

**Lovish** ([@luvxgrg](https://github.com/luvxgrg))

---

⭐ If you found this helpful, please star it on GitHub!
