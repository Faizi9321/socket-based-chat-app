# Socket-Based Chat App - Backend

A Node.js/Express server with Socket.io for real-time chat functionality. This is the server-side application that handles WebSocket connections and message broadcasting.

## 🎯 Overview

This backend provides a WebSocket server that manages user connections, room management, and real-time message broadcasting for the socket-based chat application.

## 📋 Prerequisites

- Node.js v18 or higher
- npm or yarn

## 🚀 Quick Start

### 1. Install Dependencies

```bash
npm install
```

### 2. Start the Server

```bash
npm start
```

The server will start on `http://localhost:3000` by default.

## 📦 Available Scripts

| Script | Description |
|--------|-------------|
| `npm start` | Start the Express server |
| `npm test` | Run tests (not configured yet) |

## 🛠️ Tech Stack

- **Node.js** - JavaScript runtime
- **Express 5** - Web framework
- **Socket.io 4** - Real-time bidirectional communication
- **ES Modules** - Modern JavaScript modules

## 📁 Project Structure

```
backend/
├── server.js          # Main server file
├── package.json       # Dependencies
└── README.md         # This file
```

## 🔌 Server Architecture

### Entry Point: `server.js`

The server implements:
- **HTTP Server** - Created with Node's `http` module for WebSocket support
- **Express App** - Handles HTTP routes and serves static files
- **Socket.io** - Manages WebSocket connections and real-time events

### Key Components

```javascript
// Create HTTP server
const server = createServer(app);

// Attach Socket.io
const io = new Server(server, {
    cors: {
        origin: '*', // Configure for production
    },
});

// Define chat room
const ROOM = 'group';
```

## 📡 WebSocket Events

### Server Events

#### `connection`
Triggered when a client connects to the server.

```javascript
io.on('connection', (socket) => {
    console.log('User connected:', socket.id);
});
```

#### `joinRoom`
Triggered when a user joins a chat room.

```javascript
socket.on('joinRoom', async (userName) => {
    await socket.join(ROOM);
    socket.to(ROOM).emit('roomNotice', userName);
});
```

#### `sendMessage`
Handle incoming messages and broadcast to room.

```javascript
socket.on('sendMessage', (data) => {
    io.to(ROOM).emit('receiveMessage', {
        user: data.userName,
        message: data.message,
        timestamp: new Date(),
    });
});
```

#### `disconnect`
Triggered when a user disconnects.

```javascript
socket.on('disconnect', () => {
    console.log('User disconnected:', socket.id);
});
```

### Emission Types

- **`io.to(ROOM).emit()`** - Send to all users in a room (including sender)
- **`socket.to(ROOM).emit()`** - Broadcast to all users in a room (excluding sender)
- **`socket.emit()`** - Send to individual user

## 🔒 Configuration

### CORS Configuration

Currently open for development. **Must be restricted for production:**

```javascript
const io = new Server(server, {
    cors: {
        origin: process.env.FRONTEND_URL || 'http://localhost:5173',
        credentials: true,
        methods: ['GET', 'POST'],
    },
});
```

### Server Port

Set port via environment variable or default:

```javascript
const PORT = process.env.PORT || 3000;
server.listen(PORT, () => {
    console.log(`Server running on http://localhost:${PORT}`);
});
```

### Room Configuration

Define rooms and manage them:

```javascript
const ROOM = 'group'; // Currently using a single group room
// Can extend to support multiple rooms
```

## 🚀 Deployment

### Environment Variables

Create a `.env` file for production:

```env
PORT=3000
NODE_ENV=production
FRONTEND_URL=https://your-frontend-url.com
```

### Hosting Options

- **Heroku** - Easy deployment with Node.js support
- **Railway** - Modern Node.js hosting
- **Render** - Free tier with auto-deploy
- **AWS EC2** - Full control and scalability
- **Azure App Service** - Microsoft cloud hosting

### Build for Production

```bash
# Install only production dependencies
npm install --production

# Start server
npm start
```

## 🔐 Security Best Practices

### 1. CORS Restriction
Always specify allowed origins in production:
```javascript
cors: {
    origin: 'https://yourdomain.com',
}
```

### 2. Input Validation
Validate all incoming messages:
```javascript
socket.on('sendMessage', (data) => {
    if (!data.message || typeof data.message !== 'string') {
        return; // Ignore invalid messages
    }
    // Process message
});
```

### 3. Message Sanitization
Sanitize messages to prevent XSS attacks:
```javascript
const sanitize = (text) => {
    return text.replace(/[<>]/g, '');
};
```

### 4. Rate Limiting
Implement rate limiting to prevent spam:
```javascript
const rateLimit = {};
socket.on('sendMessage', (data) => {
    const userId = socket.id;
    const now = Date.now();
    
    if (rateLimit[userId] && now - rateLimit[userId] < 1000) {
        return; // Prevent spam
    }
    rateLimit[userId] = now;
});
```

### 5. Authentication
Implement user authentication:
```javascript
socket.on('joinRoom', async (token, userName) => {
    const user = await verifyToken(token);
    if (!user) return;
    // Process join
});
```

## 🧪 Testing

### Manual Testing with curl/Postman

Test HTTP endpoints:
```bash
curl http://localhost:3000
```

### WebSocket Testing

Use Socket.io client libraries or dedicated testing tools:
- Socket.io Dev Tools
- Postman (WebSocket support)
- Custom Node.js test scripts

## 📊 Monitoring

### Logs

Monitor server activity:
```javascript
io.on('connection', (socket) => {
    console.log(`[${new Date().toISOString()}] User connected: ${socket.id}`);
});

socket.on('joinRoom', (userName) => {
    console.log(`[${new Date().toISOString()}] ${userName} joined`);
});
```

### Performance

Monitor connections:
```javascript
setInterval(() => {
    console.log(`Active connections: ${io.engine.clientsCount}`);
}, 10000);
```

## 🐛 Troubleshooting

### Port Already in Use
```bash
# Change port in server.js or use environment variable
PORT=4000 npm start
```

### CORS Errors
- Check allowed origins in Socket.io config
- Verify frontend URL matches CORS settings
- Ensure credentials are properly configured

### Connection Timeout
- Check firewall settings
- Verify server is listening on correct port
- Check network connectivity

### High Memory Usage
- Limit number of connections
- Implement message cleanup
- Monitor socket event listeners for leaks

## 📚 Resources

- [Node.js Documentation](https://nodejs.org/docs/)
- [Express Guide](https://expressjs.com/)
- [Socket.io Documentation](https://socket.io/docs/)
- [HTTP Module](https://nodejs.org/api/http.html)

## 🤝 Contributing

1. Follow Node.js best practices
2. Use ES modules consistently
3. Add error handling for all events
4. Include logging for debugging
5. Test with multiple clients

## 📄 License

This project is open source and available under the MIT License.

---

**Happy Codding!** 🎉
