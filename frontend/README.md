# Socket-Based Chat App - Frontend

A React-based real-time chat interface built with Vite, Socket.io-client, and Tailwind CSS. This is the client-side application for the socket-based chat system.

## 🎯 Overview

This frontend application provides an interactive chat interface that connects to a Node.js/Express backend using WebSocket (Socket.io) for real-time message delivery.

## 📋 Prerequisites

- Node.js v18 or higher
- npm or yarn

## 🚀 Quick Start

### 1. Install Dependencies

```bash
npm install
```

### 2. Start Development Server

```bash
npm run dev
```

The app will be available at `http://localhost:5173` with Hot Module Replacement (HMR) enabled.

## 📦 Available Scripts

| Script | Description |
|--------|-------------|
| `npm run dev` | Start Vite development server with HMR |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build locally |
| `npm run lint` | Run ESLint checks |

## 🛠️ Tech Stack

- **React 19** - Modern UI library
- **Vite 7** - Next-generation frontend tooling
- **Socket.io-client** - Real-time communication client
- **Tailwind CSS 4** - Utility-first CSS framework
- **ESLint 9** - Code quality and consistency
- **Babel/SWC** - JSX transformation

## 📁 Project Structure

```
src/
├── App.jsx              # Main app component
├── App.css             # App styles
├── main.jsx            # React entry point
├── ws.js               # WebSocket/Socket.io client setup
└── assets/             # Static assets
```

## 🔌 WebSocket Connection

The app connects to the backend via Socket.io. Configure the connection URL in `ws.js`:

```javascript
import io from 'socket.io-client';

const socket = io('http://localhost:3000', {
    reconnection: true,
    reconnectionDelay: 1000,
    reconnectionAttempts: 5,
});
```

## 🎨 Styling

This project uses **Tailwind CSS** for styling. The configuration is handled by the official Tailwind Vite plugin.

### Customizing Tailwind
- Edit `frontend/tailwind.config.js` for theme customization
- Use Tailwind utility classes in your JSX components

## 🔥 Features

- **Real-time Chat**: Instant message delivery via WebSocket
- **User Presence**: See when users join/leave chat rooms
- **Responsive Design**: Works seamlessly on desktop and mobile
- **Hot Module Replacement**: See changes instantly during development
- **Modern JavaScript**: ES6+ with React functional components

## 🧪 Code Quality

ESLint is configured for React and best practices. Run linting with:

```bash
npm run lint
```

### ESLint Plugins
- `@eslint/js` - Core ESLint rules
- `eslint-plugin-react-refresh` - React Fast Refresh rules
- `eslint-plugin-react-hooks` - React Hooks rules

## 🏗️ Building for Production

Create an optimized production build:

```bash
npm run build
```

Output will be in the `dist/` directory ready for deployment.

### Preview Production Build

```bash
npm run preview
```

This serves the production build locally to test before deployment.

## 🔗 Communication with Backend

### WebSocket Events

#### Emitted to Server
- `joinRoom` - Join a chat room
- `sendMessage` - Send a chat message

#### Listening from Server
- `roomNotice` - User join/leave notifications
- `receiveMessage` - New chat messages
- `userList` - List of users in room

Example:

```javascript
import { socket } from './ws.js';

// Join room
socket.emit('joinRoom', userName);

// Send message
socket.emit('sendMessage', { text: 'Hello!', room: 'group' });

// Listen for messages
socket.on('receiveMessage', (message) => {
    console.log('New message:', message);
});
```

## 🚀 Deployment

### Frontend Hosting Options
- **Vercel** - Optimized for Vite apps
- **Netlify** - Great static host with serverless
- **AWS S3 + CloudFront** - Scalable CDN
- **GitHub Pages** - Free static hosting

### Build and Deploy
```bash
# Build
npm run build

# Upload dist/ folder to your hosting service
```

## 🐛 Troubleshooting

### WebSocket Connection Failed
- Verify backend is running on correct port
- Check CORS configuration in backend
- Check browser DevTools Console for errors

### Hot Module Replacement Not Working
- Ensure dev server is running: `npm run dev`
- Check Vite configuration in `vite.config.js`

### Build Fails
- Clear node_modules: `rm -rf node_modules && npm install`
- Check for TypeScript/JSX syntax errors
- Verify all imports are correct

## 📚 Resources

- [React Documentation](https://react.dev)
- [Vite Guide](https://vitejs.dev)
- [Socket.io Documentation](https://socket.io/docs/)
- [Tailwind CSS Documentation](https://tailwindcss.com)

## 🤝 Contributing

1. Create a feature branch
2. Make changes
3. Test with `npm run lint`
4. Build with `npm run build`
5. Submit a pull request

## 📄 License

This project is open source and available under the MIT License.

---

**Happy Coding!** 🎉
