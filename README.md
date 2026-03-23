# Socket-Based Chat App

A real-time chat application built with React, Vite, Node.js, Express, and Socket.io. This project demonstrates a modern full-stack application with WebSocket communication for instant messaging.

## 📁 Project Structure

```
socket-based-chat-app/
├── backend/          # Node.js + Express + Socket.io server
├── frontend/         # React + Vite + Socket.io-client UI
└── README.md        # This file
```

## 🚀 Features

- **Real-time Messaging**: Instant message delivery using WebSocket protocol
- **Room-based Chat**: Users can join groups and chat with multiple participants
- **User Notifications**: Real-time notifications when users join chat rooms
- **Modern UI**: Built with React and styled with Tailwind CSS
- **Fast Development**: Vite for rapid development with HMR (Hot Module Replacement)
- **Production Ready**: Express server with proper CORS configuration

## 🛠️ Tech Stack

### Backend
- **Node.js** - JavaScript runtime
- **Express** - Web framework
- **Socket.io** - Real-time bidirectional communication

### Frontend
- **React 19** - UI library
- **Vite** - Build tool and dev server
- **Socket.io-client** - WebSocket client
- **Tailwind CSS** - Utility-first CSS framework
- **ESLint** - Code quality and consistency

## 📋 Prerequisites

- Node.js (v18 or higher)
- npm or yarn package manager

## ⚡ Getting Started

### 1. Install Dependencies

Navigate to both backend and frontend directories and install dependencies:

```bash
# Backend
cd backend
npm install

# Frontend
cd frontend
npm install
```

### 2. Start the Backend Server

```bash
cd backend
npm start
```

The server will run on `http://localhost:3000` by default (configure port in server.js if needed).

### 3. Start the Frontend Development Server

In a new terminal:

```bash
cd frontend
npm run dev
```

The app will open at `http://localhost:5173` (or the port shown in your terminal).

## 📚 Available Scripts

### Backend

| Command | Description |
|---------|-------------|
| `npm start` | Start the Express server |
| `npm test` | Run tests (currently not set up) |

### Frontend

| Command | Description |
|---------|-------------|
| `npm run dev` | Start Vite dev server with HMR |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build locally |
| `npm run lint` | Run ESLint checks |

## 🔌 How It Works

### Architecture Flow

1. **Frontend** connects to the backend using Socket.io-client
2. **User** enters their name and joins the chat room
3. **Socket.io** establishes WebSocket connection
4. **Messages** are broadcast to all users in the same room
5. **Real-time updates** are reflected instantly across all clients

### Key WebSocket Events

#### Server Events
- `connection` - User connects to the server
- `joinRoom` - User joins a specific chat room
- `sendMessage` - User sends a message
- `disconnect` - User disconnects

#### Client Events
- `roomNotice` - Notification when someone joins/leaves
- `receiveMessage` - New message received
- `userList` - Updated list of users in room

## 📝 Configuration

### Backend Configuration
Edit `backend/server.js` to modify:
- Server port
- CORS settings
- Room names
- Event handlers

### Frontend Configuration
Edit `frontend/vite.config.js` to modify:
- Build settings
- Dev server configuration
- Plugin options

## 🔒 Security Considerations

- CORS is currently open (`origin: '*'`) - configure appropriately for production
- Input validation should be added for messages
- Authentication/authorization should be implemented for production use
- WebSocket connections should use secure (wss://) in production

## 🐛 Troubleshooting

### Frontend can't connect to backend
- Ensure backend server is running on the correct port
- Check CORS configuration in `server.js`
- Verify firewall settings

### WebSocket connection errors
- Check browser console for detailed error messages
- Ensure Socket.io versions match between client and server
- Verify the server URL in frontend configuration

### Port already in use
- Change the port in `server.js` (backend)
- Change the port in `vite.config.js` (frontend)

## 📦 Dependencies

For detailed version information, see:
- [backend/package.json](backend/package.json)
- [frontend/package.json](frontend/package.json)

## 🤝 Contributing

1. Create a feature branch
2. Make your changes
3. Test thoroughly
4. Commit with clear messages
5. Submit a pull request

## 📄 License

This project is open source and available under the MIT License.

## 🎯 Future Enhancements

- User authentication and authorization
- Private messaging between users
- Message persistence (database)
- Typing indicators
- User presence status
- File/image sharing
- Message reactions and replies
- Dark mode support
- User profile management

## 📧 Support

For issues or questions, please open an issue in the repository.

---

**Happy Coding!** 🎉
