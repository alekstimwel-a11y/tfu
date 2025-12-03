# Group Chat Application

## Overview
A real-time group chat application built with React, Express, and WebSockets. Users join with a nickname and group password, then can send messages that are broadcast to all connected users in real-time.

## Features
- Real-time messaging via WebSockets
- Password-protected group access
- Online user list
- Typing indicators
- Join/leave notifications
- Mobile-responsive design
- Message grouping for consecutive messages from same user

## Tech Stack
- **Frontend**: React, TypeScript, Tailwind CSS, Shadcn UI
- **Backend**: Express.js, WebSocket (ws library)
- **Build**: Vite

## Project Structure
```
client/
  src/
    components/
      chat/           # Chat-specific components
        Avatar.tsx
        ChatRoom.tsx
        JoinModal.tsx
        MessageBubble.tsx
        MessageInput.tsx
        MessageList.tsx
        TypingIndicator.tsx
        UserList.tsx
      ui/             # Shadcn UI components
    hooks/
      use-websocket.ts  # WebSocket connection hook
    pages/
    App.tsx           # Main app component
    
server/
  routes.ts           # WebSocket and API routes
  index.ts            # Server entry point
  
shared/
  schema.ts           # Shared TypeScript types
```

## Environment Variables
- `GROUP_PASSWORD`: Password required to join the chat (default: "omega228")

## WebSocket Protocol
Messages are JSON objects with a `type` field:

### Client → Server:
- `{ type: "join", username: string, password: string }` - Join the chat
- `{ type: "msg", text: string }` - Send a message
- `{ type: "typing", username: string, isTyping: boolean }` - Typing indicator

### Server → Client:
- `{ type: "ok", msg: string }` - Successful join
- `{ type: "error", message: string }` - Error message
- `{ type: "msg", from: string, text: string, ts: number }` - Chat message
- `{ type: "notice", text: string }` - System notification (join/leave)
- `{ type: "typing", username: string, isTyping: boolean }` - Typing indicator
- `{ type: "user_list", users: string[] }` - List of online users

## Running the Application
The application runs on port 5000 using `npm run dev`.
